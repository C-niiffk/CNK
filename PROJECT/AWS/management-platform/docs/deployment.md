## 1. Preparation Before Deployment

### 1.1 Import the Project

Import `management-platform.zip` in AWS CloudShell

Unzip the project

```bash
unzip management-platform.zip
```

Check the project

```bash
ls management-platform
```

Expected result
```text
README.md               docs          global-lb     management-plane        platform-common    
application-plane       gateway       grdc          terraform               pom.xml
```
### 1.2 Tool Requirements

Check the version of tools

```bash
aws --version
terraform version
docker version
docker info
docker buildx version
kubectl version --client
helm version
jq --version
python3 --version
session-manager-plugin --version
```

Expected result: every command succeeds; `docker version` includes both Client and Server.

| Tool                   | Requirement                                          | Purpose                                      |
|------------------------|------------------------------------------------------|----------------------------------------------|
| AWS CLI                | v2                                                   | AWS APIs, EKS access, SSM                    |
| Terraform              | >=1.10.0 and <2.0.0                                  | Matches the supplied `terraform/versions.tf` |
| Docker + buildx        | Working daemon; linux/amd64 build support            | Build six images and extract App2 JAR        |
| kubectl                | Match the configured EKS minor version; example 1.35 | Apply and verify Kubernetes resources        |
| Helm                   | v3                                                   | Install AWS Load Balancer Controller         |
| jq                     | 1.6 or later                                         | Read Terraform outputs                       |
| Python                 | 3.9 or later                                         | Deployment helper scripts                    |
| Session Manager plugin | Installed                                            | SSH/SCP over SSM to private App2 hosts       |

### 1.3 Configure AWS Identity and Region

Create a user named `management-admin` in AWS IAM Identity Center. Assign
the user access to the target AWS account with the `AdministratorAccess`
permission set for this lab, then configure the AWS CLI SSO profile

```bash
aws configure sso --profile management-admin 
export AWS_PROFILE=management-admin
```

Check AWS identity

```bash
aws sts get-caller-identity
```
Expected result

```json
{
  "UserId": "...",
  "Account": "...",
  "Arn": "arn:aws:iam::..."
}
```

Set the region:

```bash
export AWS_REGION=us-east-1
export AWS_DEFAULT_REGION="$AWS_REGION"
export AWS_PAGER=""
```


### 1.4 Prepare the Python Environment

Run

```bash
python3 -m venv .venv
source .venv/bin/activate
python3 -m pip install PyYAML==6.0.2 bcrypt==4.3.0
umask 077
mkdir -p .ha-work
chmod 700 .ha-work
```

Expected result

```text
Successfully built PyYAML
Installing collected packages: PyYAML, bcrypt
Successfully installed PyYAML-6.0.2 bcrypt-4.3.0
```

### 1.5 Check Oracle RDS Engine Version and Instance Class

List available Oracle 19c versions

```bash
aws rds describe-db-engine-versions \
--engine oracle-se2 \
--region us-east-1 \
--query 'DBEngineVersions[?starts_with(EngineVersion, `19.`)].EngineVersion' \
--output text \
| tr '\t' '\n' \
| sort -Vr
```

Expected result

```text
19.0.0.0.ru-2026-07.spb-1.r1
19.0.0.0.ru-2026-07.mrp-2026-07.r1
19.0.0.0.ru-2026-04.spb-1.r1
19.0.0.0.ru-2026-04.rur-2026-04.r1
```

Choose one available version
```bash
export MP_ORACLE_VERSION="19.0.0.0.ru-2026-07.mrp-2026-07.r1"
```

Check whether `db.t3.small` is orderable

```bash
aws rds describe-orderable-db-instance-options \
  --engine oracle-se2 \
  --engine-version "$MP_ORACLE_VERSION" \
  --license-model license-included \
  --vpc \
  --query "OrderableDBInstanceOptions[?DBInstanceClass=='db.t3.small'].[EngineVersion,DBInstanceClass,MultiAZCapable,StorageType]" \
  --output table
```

Expected result

```text
----------------------------------------------------------------------
|                 DescribeOrderableDBInstanceOptions                 |
+-------------------------------------+--------------+-------+-------+
|  19.0.0.0.ru-2026-07.mrp-2026-07.r1 |  db.t3.small |  True |  gp2  |
|  19.0.0.0.ru-2026-07.mrp-2026-07.r1 |  db.t3.small |  True |  gp3  |
|  19.0.0.0.ru-2026-07.mrp-2026-07.r1 |  db.t3.small |  True |  io1  |
|  19.0.0.0.ru-2026-07.mrp-2026-07.r1 |  db.t3.small |  True |  io2  |
+-------------------------------------+--------------+-------+-------+
```

### 1.6 Select RHEL AMIs

Run

```bash
aws ec2 describe-images --owners 309956199498 \
  --filters 'Name=name,Values=RHEL-9*_HVM-*x86_64*' 'Name=state,Values=available' \
  --query 'sort_by(Images,&CreationDate)[-10:].[ImageId,Name,CreationDate]' \
  --output table
```

Expected result

```text
-------------------------------------------------------------------------------------------------------
|                                           DescribeImages                                            |
+-----------------------+------------------------------------------------+----------------------------+
|  ami-07006ea0a33e11e4e|  RHEL-9.6.0_HVM-20260811-x86_64-0-Hourly2-GP3  |  2026-08-11T18:54:46.000Z  |
|  ami-0fec1400d2a5313ec|  RHEL-9.8.0_HVM-20260908-x86_64-0-Hourly2-GP3  |  2026-09-10T10:13:47.000Z  |
|  ami-0b07d2bc8152a1d84|  RHEL-9.6.0_HVM-20260922-x86_64-0-Hourly2-GP3  |  2026-09-22T18:54:54.000Z  |
+-----------------------+------------------------------------------------+----------------------------+
```

Select RHEL 9.4 or later

```bash
export MP_RHEL_AMI='ami-0fec1400d2a5313ec'
aws ec2 describe-images --image-ids "$MP_RHEL_AMI" \
  --query 'Images[0].{Name:Name,Owner:OwnerId,Architecture:Architecture,Root:RootDeviceName,Disks:BlockDeviceMappings}'
```

Expected result

```text
{
    "Name": "RHEL-9.8.0_HVM-20260908-x86_64-0-Hourly2-GP3",
    "Owner": "309956199498",
    "Architecture": "x86_64",
    "Root": "/dev/sda1",
    "Disks": [
        {
            "Ebs": {
                "DeleteOnTermination": true,
                "SnapshotId": "snap-0f022374bf3c76da0",
                "VolumeSize": 10,
                "VolumeType": "gp3",
                "Encrypted": false
            },
            "DeviceName": "/dev/sda1"
        }
    ]
}
```

### 1.7 Create an EC2 Key Pair

For a new environment

```bash
export MP_KEY_NAME=management-platform-lab
aws ec2 create-key-pair --key-name "$MP_KEY_NAME" --key-type rsa \
  --query KeyMaterial --output text > .ha-work/app2-new.pem
chmod 600 .ha-work/app2-new.pem
```

Expected result: no output and exit code `0`

## 2. Create the Terraform State S3 Bucket

### 2.1 Create S3

Create a unique bucket name

```bash
export MANAGEMENT_ACCOUNT_ID="$(aws sts get-caller-identity --query Account --output text)"
export MANAGEMENT_STATE_BUCKET="management-tfstate-${MANAGEMENT_ACCOUNT_ID}-${AWS_REGION}"
echo "$MANAGEMENT_STATE_BUCKET"
```

Expected result
```text
management-tfstate-123456789012-us-east-1
```

Create the bucket (for us-east-1)

```bash
aws s3api create-bucket \
  --bucket "$MANAGEMENT_STATE_BUCKET" \
  --region "$AWS_REGION"
```

Expected result

```json
{
    "Location": "/management-tfstate-123456789012-us-east-1",
    "BucketArn": "arn:aws:s3:::management-tfstate-123456789012-us-east-1"
}
```

### 2.2 Configure S3 Settings

Enable versioning

```bash
aws s3api put-bucket-versioning \
  --bucket "$MANAGEMENT_STATE_BUCKET" \
  --versioning-configuration Status=Enabled
```

Expected result: no output and exit code `0`

Block public access

```bash
aws s3api put-public-access-block \
  --bucket "$MANAGEMENT_STATE_BUCKET" \
  --public-access-block-configuration \
  'BlockPublicAcls=true,IgnorePublicAcls=true,BlockPublicPolicy=true,RestrictPublicBuckets=true'
```

Expected result: no output and exit code `0`

Enable encryption

```bash
aws s3api put-bucket-encryption \
  --bucket "$MANAGEMENT_STATE_BUCKET" \
  --server-side-encryption-configuration \
  '{"Rules":[{"ApplyServerSideEncryptionByDefault":{"SSEAlgorithm":"AES256"}}]}'
```

Expected result: no output and exit code `0`

Verify

```bash
aws s3api get-bucket-versioning --bucket "$MANAGEMENT_STATE_BUCKET"
aws s3api get-public-access-block --bucket "$MANAGEMENT_STATE_BUCKET"
aws s3api get-bucket-encryption --bucket "$MANAGEMENT_STATE_BUCKET"
```

Expected result

- Versioning shows `Status: Enabled`
- Public access block values are `true`
- Encryption shows `SSEAlgorithm: AES256`

## 3. Initialize Terraform

### 3.1 Create `terraform/backend.hcl`

(Refer to `terraform/backend.hcl.example`)

```bash
cat > terraform/backend.hcl <<EOF
bucket = "$MANAGEMENT_STATE_BUCKET"
key = "management-platform/lab/terraform.tfstate"
region = "$AWS_REGION"
encrypt = true
use_lockfile = true
EOF
```

Verify

```bash
cat terraform/backend.hcl
```

Expected result

```hcl
bucket = "management-tfstate-123456789012-us-east-1"
key = "management-platform/lab/terraform.tfstate"
region = "us-east-1"
encrypt = true
use_lockfile = true
```

### 3.2 Create `terraform/terraform.tfvars`

Get public IP for the ALB allowlist

```bash
export MP_CLIENT_IP="$(curl -fsS https://checkip.amazonaws.com | tr -d '\n')"
echo "$MP_CLIENT_IP"
```

Expected result

```text
203.0.113.10
```

Set the actual IAM operator ARN

```bash
aws iam list-roles \
  --query "Roles[?starts_with(RoleName, 'AWSReservedSSO_AdministratorAccess_')].[RoleName,Arn]" \
  --output table
export MP_OPERATOR_ARN='arn:aws:iam::...'
```

Create `terraform/terraform.tfvars`
(Refer to `terraform/terraform.tfvars.example`)

```bash
cat > terraform/terraform.tfvars <<EOF
region = "$AWS_REGION"
project = "management-platform"
environment = "lab"
allowed_cidrs = ["${MP_CLIENT_IP}/32"]
operator_arn = "$MP_OPERATOR_ARN"
oracle_engine_version = "$MP_ORACLE_VERSION"
db_instance_class = "db.t3.small"
eks_version = "1.35"
single_nat_gateway = false
protect_data = true
deploy_ec2_apps = true
image_tag = "v1"
# Optional HTTPS certificate in this region; blank enables restricted HTTP lab access.
certificate_arn = ""
public_hostname = ""

# App2: RHEL 9 x86_64, native Java application.
app2_ami_id = "$MP_RHEL_AMI"
app2_ami_owner = "309956199498"
app2_key_name = "$MP_KEY_NAME"
app2_data_gib = 20

# Elasticsearch: RHEL 9 x86_64, native RPM/systemd.
es_ami_id = "$MP_RHEL_AMI"
es_ami_owner = "309956199498"
es_instance_type = "t3.medium"
EOF
```

Verify

```bash
cat terraform/terraform.tfvars
```

Expected result

```hcl
region                = "us-east-1"
project               = "management-platform"
environment           = "lab"
allowed_cidrs         = ["203.0.113.10/32"]
operator_arn          = "arn:aws:iam::123456789012:user/.../management-admin"
oracle_engine_version = "19.0.0.0.ru-2026-07.mrp-2026-07.r1"
db_instance_class     = "db.t3.small"
eks_version           = "1.35"
single_nat_gateway    = false
protect_data          = true
deploy_ec2_apps       = true
image_tag             = "v1"
# Optional HTTPS certificate in this region; blank enables restricted HTTP lab access.
certificate_arn = ""
public_hostname = ""

# App2: RHEL 9 x86_64, native Java application.
app2_ami_id    = "ami-0fec1400d2a5313ec"
app2_ami_owner = "309956199498"
app2_key_name  = "management-platform-lab"
app2_data_gib  = 20

# Elasticsearch: RHEL 9 x86_64, native RPM/systemd.
es_ami_id         = "ami-0fec1400d2a5313ec"
es_ami_owner      = "309956199498"
es_instance_type  = "t3.medium"
```

### 3.3 Initialize Terraform

Run

```bash
terraform -chdir=terraform init -backend-config=backend.hcl
```

Expected result

```bash
Terraform has been successfully initialized!
```

### 3.4 Format and Validate Terraform

Format

```bash
terraform -chdir=terraform fmt
```

Expected result: no output or file name

Validate

```bash
terraform -chdir=terraform validate
```

Expected result

```text
Success! The configuration is valid.
```

## 4. Create AWS Infrastructure

### 4.1 Terraform Plan

Run

```bash
terraform -chdir=terraform plan -out=initial.tfplan
```

Expected result

```text
Plan: ... to add, 0 to change, 0 to destroy.
```

Expected resources include

- VPC，Subnets and Routes
- Two NAT Gateways
- EKS and node groups in two AZs
- Four RHEL EC2 instances (App2 A/B and Elasticsearch A/B)
- App2 data EBS volumes
- One RDS Oracle Multi-AZ instance
- Redis Multi-AZ
- Six ECR repositories
- Two ALBs
- Three NLBs
- IAM and Secrets Manager
- DynamoDB routing lock table

### 4.2 Terraform Apply

Run

```bash
terraform -chdir=terraform apply initial.tfplan
```

Expected result (This step can take 20-60 mins because RDS Oracle may take time)

```text
Apply complete! Resources: ... added, 0 changed, 0 destroyed.
```

### 4.3 Save Deployment Outputs

Run

```bash
terraform -chdir=terraform output -json deployment > .ha-work/deployment.json
chmod 600 .ha-work/deployment.json
jq 'keys' .ha-work/deployment.json
export MP_NAME=$(jq -r .name .ha-work/deployment.json)
export MP_CLUSTER=$(jq -r .cluster_name .ha-work/deployment.json)
```

Expected keys include:

```text
agents_nlb app2  asgs azs  cluster_name  db  discovery_nlbs  discovery_targets
ecr  environment es_hosts  es_instances  http_targets  internal_alb name
pod_roles  project public_url  redis_host redis_secret_arn region routing_lock_table
rules runtime_secret_arn  tcp_targets  vpc_id
```

### 4.4 Check Oracle RDS

Run

```bash
aws rds describe-db-instances --db-instance-identifier "$MP_NAME-management" \
  --query 'DBInstances[0].{Status:DBInstanceStatus,MultiAZ:MultiAZ,Public:PubliclyAccessible,Encrypted:StorageEncrypted,Port:Endpoint.Port}' \
  --output table
```

Expected result

```text
---------------------------------------------------------
|                  DescribeDBInstances                  |
+-----------+----------+-------+----------+-------------+
| Encrypted | MultiAZ  | Port  | Public   |   Status    |
+-----------+----------+-------+----------+-------------+
|  True     |  True    |  1521 |  False   |  available  |
+-----------+----------+-------+----------+-------------+
```

### 4.5 Connect to EKS

Run

```bash
aws eks update-kubeconfig --name "$MP_CLUSTER"
kubectl get nodes -L site,topology.kubernetes.io/zone
kubectl -n kube-system get pods
```

Expected result

```text
NAME             STATUS   ROLES    AGE   VERSION               SITE   ZONE
worker-a-01      Ready    <none>   33m   v1.35.8-eks-xxxxxxx   a      AZ-A
worker-a-02      Ready    <none>   33m   v1.35.8-eks-xxxxxxx   a      AZ-A
worker-b-01      Ready    <none>   33m   v1.35.8-eks-xxxxxxx   b      AZ-B
worker-b-02      Ready    <none>   33m   v1.35.8-eks-xxxxxxx   b      AZ-B

NAME                                 READY   STATUS    RESTARTS   AGE
aws-node-example01                   2/2     Running   0          33m
aws-node-example02                   2/2     Running   0          33m
aws-node-example03                   2/2     Running   0          33m
aws-node-example04                   2/2     Running   0          33m
coredns-example01                    1/1     Running   0          36m
coredns-example02                    1/1     Running   0          36m
ebs-csi-controller-example01         6/6     Running   0          32m
ebs-csi-controller-example02         6/6     Running   0          32m
ebs-csi-node-example01               3/3     Running   0          32m
ebs-csi-node-example02               3/3     Running   0          32m
ebs-csi-node-example03               3/3     Running   0          32m
ebs-csi-node-example04               3/3     Running   0          32m
kube-proxy-example01                 1/1     Running   0          33m
kube-proxy-example02                 1/1     Running   0          33m
kube-proxy-example03                 1/1     Running   0          33m
kube-proxy-example04                 1/1     Running   0          33m
```

### 4.6 Check SSM Hosts

Run

```bash
aws ssm describe-instance-information \
  --query 'InstanceInformationList[].[InstanceId,PingStatus,PlatformName]' --output table
jq '{app2: .app2, es: .es_instances}' .ha-work/deployment.json
```

Expected result

```text
---------------------------------------------------------------
|                 DescribeInstanceInformation                 |
+----------------------+---------+----------------------------+
|  i-EXAMPLE01         |  Online |  Red Hat Enterprise Linux  |
|  i-EXAMPLE02         |  Online |  Red Hat Enterprise Linux  |
|  i-EXAMPLE03         |  Online |  Amazon Linux              |
|  i-EXAMPLE04         |  Online |  Amazon Linux              |
|  i-EXAMPLE05         |  Online |  Red Hat Enterprise Linux  |
|  i-EXAMPLE06         |  Online |  Amazon Linux              |
|  i-EXAMPLE07         |  Online |  Red Hat Enterprise Linux  |
|  i-EXAMPLE08         |  Online |  Amazon Linux              |
+----------------------+---------+----------------------------+

{
  "app2": {
    "a": {
      "az": "AZ-A",
      "instance_id": "i-EXAMPLEAPP2A",
      "private_ip": "<PRIVATE_IP_A>",
      "site": "a",
      "ssh_user": "ec2-user",
      "volume_id": "vol-EXAMPLEAPP2A"
    },
    "b": {
      "az": "AZ-B",
      "instance_id": "i-EXAMPLEAPP2B",
      "private_ip": "<PRIVATE_IP_B>",
      "site": "b",
      "ssh_user": "ec2-user",
      "volume_id": "vol-EXAMPLEAPP2B"
    }
  },
  "es": {
    "a": "i-EXAMPLEESA",
    "b": "i-EXAMPLEESB"
  }
}
```

## 5. Prepare Platform Runtime

### 5.1 Install AWS Load Balancer Controller

Run

```bash
python3 docs/scripts/deploy.py lbc
kubectl -n kube-system rollout status deployment/aws-load-balancer-controller --timeout=600s
kubectl get crd targetgroupbindings.elbv2.k8s.aws
```

Expected result

```text
NAMESPACE: kube-system
STATUS: deployed
REVISION: 1
DESCRIPTION: Install complete
TEST SUITE: None
NOTES:
AWS Load Balancer controller installed!
deployment.apps/coredns patched

deployment "aws-load-balancer-controller" successfully rolled out

NAME                                CREATED AT
targetgroupbindings.elbv2.k8s.aws   2026-mm-ddT01:00:00Z
```

### 5.2 Initialize Runtime Secrets

Run

```bash
python3 docs/scripts/deploy.py secrets
```

Expected result

```text
Runtime credentials saved; existing values preserved. Local file: .ha-work/runtime.json (0600)
```

Verify key names without displaying values:

```bash
aws secretsmanager get-secret-value \
  --secret-id "$(jq -r .runtime_secret_arn .ha-work/deployment.json)" \
  --query SecretString --output text \
  | python3 -c 'import json,sys; print("\n".join(sorted(json.load(sys.stdin))))'
```

Expected result:

```text
ADMIN_PASSWORD
APP2_DB_PASSWORD
GRDC_A_DB_PASSWORD
GRDC_B_DB_PASSWORD
JWT_SECRET
MGMT_DB_PASSWORD
NACOS_AUTH_TOKEN
NACOS_IDENTITY_VALUE
NACOS_PASSWORD
REDIS_PASSWORD
```

## 6. DB Initialization

Run

```bash
python3 docs/scripts/init-db.py --key .ha-work/app2-new.pem
```

Expected result

```text
SQL_INITIALIZATION_OK
SQL initialized; management tables will be created by Flyway at management-server startup.
```

## 7. Build and Push Images

### 7.1 Check ECR Repository URLs

Run

```bash
jq '.ecr' .ha-work/deployment.json
```

Expected result: six keys:

```text
management-server
gateway
application-service
global-lb
grdc
rule-sync
```

### 7.2 Build Images

Run

```bash
export MP_IMAGE_TAG=v1
python3 docs/scripts/build-images.py --tag "$MP_IMAGE_TAG"
```

Expected result: six images `Building  FINISHED`


### 7.3 Render YAML

Run

```bash
python3 docs/scripts/deploy.py render --tag "$MP_IMAGE_TAG"
```

Expected result

```text
Rendered YAML in .ha-work/rendered; no credentials embedded.
```

Verify no placeholders remain:

```bash
python3 - <<'PY'
from pathlib import Path
files = list(Path('.ha-work/rendered').rglob('*.yaml'))
assert files, 'No rendered files'
assert all('@@' not in p.read_text() for p in files), 'Unresolved placeholder'
print('All YAML placeholders resolved.')
PY
```

Expected result

```text
All YAML placeholders resolved.
```

## 8. Deploy Services

### 8.1 Check Elasticsearch on RHEL

#### 8.1.1 Connect to ES A

```bash
aws ssm start-session --target "$(jq -r .es_instances.a .ha-work/deployment.json)"
```

Expected result

```text
Starting session with SessionId: management-admin-...
```

Run inside the RHEL session:

```bash
sudo cloud-init status --wait
sudo systemctl is-active elasticsearch
curl -fsS 'http://127.0.0.1:9200/_cluster/health?pretty'
exit
```

Expected result: cloud-init finishes, service is `active`, cluster status is `green`
with `number_of_nodes: 1`

#### 8.1.2 Connect to ES B

```bash
aws ssm start-session --target "$(jq -r .es_instances.b .ha-work/deployment.json)"
```

Expected result

```text
Starting session with SessionId: management-admin-...
```

Run inside the RHEL session:

```bash
sudo cloud-init status --wait
sudo systemctl is-active elasticsearch
curl -fsS 'http://127.0.0.1:9200/_cluster/health?pretty'
exit
```

Expected result: cloud-init finishes, service is `active`, cluster status is `green`
with `number_of_nodes: 1`


### 8.2 Deploy GRDC

```bash
python3 docs/scripts/deploy.py apply --only grdc
kubectl -n grdc get deploy,pods,svc
```

Expected result

```text
Ready: grdc

NAME                      READY   UP-TO-DATE   AVAILABLE
deployment.apps/nacos-a   1/1     1            1
deployment.apps/nacos-b   1/1     1            1

NAME          READY   STATUS    RESTARTS
pod/nacos-a   1/1     Running   0
pod/nacos-b   1/1     Running   0

NAME              TYPE        CLUSTER-IP    EXTERNAL-IP   PORT(S)
service/nacos-a   ClusterIP   <internal>    <none>        8848/TCP,9848/TCP,8080/TCP
service/nacos-b   ClusterIP   <internal>    <none>        8848/TCP,9848/TCP,8080/TCP
```

### 8.3 Deploy Observability

```bash
python3 docs/scripts/deploy.py apply --only observability
kubectl -n observability get deploy,pvc
```

Expected result

```text
Ready: observability

NAME                             READY   UP-TO-DATE   AVAILABLE
deployment.apps/alertmanager-a   1/1     1            1
deployment.apps/alertmanager-b   1/1     1            1
deployment.apps/grafana-a        1/1     1            1
deployment.apps/grafana-b        1/1     1            1
deployment.apps/logstash-a       1/1     1            1
deployment.apps/logstash-b       1/1     1            1
deployment.apps/oap-a            1/1     1            1
deployment.apps/oap-b            1/1     1            1
deployment.apps/prometheus-a     1/1     1            1
deployment.apps/prometheus-b     1/1     1            1

NAME                                STATUS   VOLUME       CAPACITY   ACCESS MODES   STORAGECLASS   VOLUMEATTRIBUTESCLASS
persistentvolumeclaim/prom-data-a   Bound    <redacted>   10Gi       RWO            platform-gp3   <unset>
persistentvolumeclaim/prom-data-b   Bound    <redacted>   10Gi       RWO            platform-gp3   <unset>
```

### 8.4 Deploy EKS Filebeat

```bash
python3 docs/scripts/deploy.py apply --only agents
kubectl -n observability get daemonset filebeat-a filebeat-b
```

Expected result

```text
Ready: agents

NAME         DESIRED   CURRENT   READY   UP-TO-DATE   AVAILABLE   NODE SELECTOR   AGE
filebeat-a   4         4         4       4            4           <none>          32s
filebeat-b   4         4         4       4            4           <none>          29s
```

### 8.5 Deploy Management Server

```bash
python3 docs/scripts/deploy.py apply --only management
kubectl -n platform get deployment management-a management-b
kubectl -n platform logs deployment/management-a --tail=80
```

Expected result

```text
Ready: management

NAME           READY   UP-TO-DATE   AVAILABLE   AGE
management-a   1/1     1            1           48s
management-b   1/1     1            1           53s
```

### 8.6 Deploy Gateway

```bash
python3 docs/scripts/deploy.py apply --only gateway
kubectl -n gateway get deploy,svc
```

Expected result

```text
Ready: gateway  

NAME                        READY   UP-TO-DATE   AVAILABLE
deployment.apps/gateway-a   1/1     1            1
deployment.apps/gateway-b   1/1     1            1

NAME                TYPE        CLUSTER-IP    EXTERNAL-IP   PORT(S)
service/gateway     ClusterIP   <internal>    <none>        8080/TCP
service/gateway-a   ClusterIP   <internal>    <none>        8080/TCP
service/gateway-b   ClusterIP   <internal>    <none>        8080/TCP
```

### 8.7 Deploy App1

```bash
python3 docs/scripts/deploy.py apply --only app1
kubectl -n applications get deploy,svc
```

Expected result

```text
Ready: app1 

NAME                     READY   UP-TO-DATE   AVAILABLE
deployment.apps/app1-a   1/1     1            1
deployment.apps/app1-b   1/1     1            1

NAME             TYPE        CLUSTER-IP   EXTERNAL-IP   PORT(S)
service/app1     ClusterIP   <internal>   <none>        8080/TCP
service/app1-a   ClusterIP   <internal>   <none>        8080/TCP
service/app1-b   ClusterIP   <internal>   <none>        8080/TCP
```

### 8.8 Deploy Routing Controllers

```bash
python3 docs/scripts/deploy.py apply --only routing
kubectl -n platform get deployment routing-a routing-b
```

Expected result

```text
Ready: routing  

NAME        READY   UP-TO-DATE   AVAILABLE   AGE
routing-a   1/1     1            1           25s
routing-b   1/1     1            1           29s
```

### 8.9 Create App2 Native Deployment Bundle

```bash
python3 docs/scripts/bundle-app2.py --version "$MP_IMAGE_TAG"
ls -lh ".ha-work/app2-$MP_IMAGE_TAG.tgz"
```

Expected result

```text
<PROJECT_ROOT>/.ha-work/app2-v1.tgz
-rw-------@ 1 user  staff    94M Oct 12 00:03 .ha-work/app2-v1.tgz
```

### 8.10 Install App2 on Both RHEL Hosts

For first installation on empty data volumes:

```bash
python3 docs/scripts/deploy-rhel.py \
  --bundle ".ha-work/app2-$MP_IMAGE_TAG.tgz" \
  --key .ha-work/app2-new.pem --site both --initialize-empty
```

Expected result

```text
App2 site a ready; temporary bundle removed
App2 site b ready; temporary bundle removed
```

## 9. Post-Deployment Check

### 9.1 Check Kubernetes Resources

```bash
kubectl get deploy,ds -A
kubectl get targetgroupbindings -A
kubectl -n observability get pvc
```

Expected result

```text
NAMESPACE       NAME                                           READY   UP-TO-DATE   AVAILABLE   AGE
applications    deployment.apps/app1-a                         1/1     1            1           10h
applications    deployment.apps/app1-b                         1/1     1            1           10h
gateway         deployment.apps/gateway-a                      1/1     1            1           10h
gateway         deployment.apps/gateway-b                      1/1     1            1           10h
grdc            deployment.apps/nacos-a                        1/1     1            1           10h
grdc            deployment.apps/nacos-b                        1/1     1            1           10h
kube-system     deployment.apps/aws-load-balancer-controller   2/2     2            2           16h
kube-system     deployment.apps/coredns                        2/2     2            2           17h
kube-system     deployment.apps/ebs-csi-controller             2/2     2            2           17h
observability   deployment.apps/alertmanager-a                 1/1     1            1           10h
observability   deployment.apps/alertmanager-b                 1/1     1            1           10h
observability   deployment.apps/grafana-a                      1/1     1            1           10h
observability   deployment.apps/grafana-b                      1/1     1            1           10h
observability   deployment.apps/logstash-a                     1/1     1            1           10h
observability   deployment.apps/logstash-b                     1/1     1            1           10h
observability   deployment.apps/oap-a                          1/1     1            1           10h
observability   deployment.apps/oap-b                          1/1     1            1           10h
observability   deployment.apps/prometheus-a                   1/1     1            1           10h
observability   deployment.apps/prometheus-b                   1/1     1            1           10h
platform        deployment.apps/management-a                   1/1     1            1           10h
platform        deployment.apps/management-b                   1/1     1            1           10h
platform        deployment.apps/routing-a                      1/1     1            1           10h
platform        deployment.apps/routing-b                      1/1     1            1           10h

NAMESPACE       NAME                                  DESIRED   CURRENT   READY   UP-TO-DATE   AVAILABLE   NODE SELECTOR              AGE
kube-system     daemonset.apps/aws-node               4         4         4       4            4           <none>                     17h
kube-system     daemonset.apps/ebs-csi-node           4         4         4       4            4           kubernetes.io/os=linux     17h
kube-system     daemonset.apps/ebs-csi-node-windows   0         0         0       0            0           kubernetes.io/os=windows   17h
kube-system     daemonset.apps/kube-proxy             4         4         4       4            4           <none>                     17h
observability   daemonset.apps/filebeat-a             4         4         4       4            4           <none>                     10h
observability   daemonset.apps/filebeat-b             4         4         4       4            4           <none>                     10h

NAMESPACE       NAME           SERVICE-NAME   SERVICE-PORT   TARGET-TYPE   AGE
gateway         gateway-a      gateway-a      8080           ip            10h
gateway         gateway-b      gateway-b      8080           ip            10h
gateway         internal-a     gateway-a      8080           ip            10h
gateway         internal-b     gateway-b      8080           ip            10h
grdc            nacos-grpc-a   nacos-a        9848           ip            10h
grdc            nacos-grpc-b   nacos-b        9848           ip            10h
grdc            nacos-http-a   nacos-a        8848           ip            10h
grdc            nacos-http-b   nacos-b        8848           ip            10h
observability   logs           logstash       5044           ip            10h
observability   logs-a         logstash-a     5044           ip            10h
observability   logs-b         logstash-b     5044           ip            10h
observability   oap            oap            11800          ip            10h
platform        management-a   management-a   8080           ip            10h
platform        management-b   management-b   8080           ip            10h

NAME                                STATUS   VOLUME       CAPACITY   ACCESS MODES   STORAGECLASS   VOLUMEATTRIBUTESCLASS
prom-data-a   Bound    <redacted>   10Gi       RWO            platform-gp3   <unset>
prom-data-b   Bound    <redacted>   10Gi       RWO            platform-gp3   <unset>
```

### 9.2 Check ALB and NLB Target Health

```bash
jq -r '[.http_targets,.tcp_targets,.discovery_targets] | .[] | .[]' .ha-work/deployment.json \
  | while read -r TG_ARN; do
      echo "Target group: $TG_ARN"
      aws elbv2 describe-target-health --target-group-arn "$TG_ARN" \
        --query 'TargetHealthDescriptions[].{Target:Target.Id,Port:Target.Port,State:TargetHealth.State,Reason:TargetHealth.Reason}' \
        --output table
    done
```

Expected result

Every target group has targets and all targets are `healthy`.
An empty result is not a successful health check.

```text
Target group: <target-group-arn>
------------------------------------------------------
|                DescribeTargetHealth                |
+------+---------+----------+------------------------+
| Port | Reason  |  State   |        Target          |
+------+---------+----------+------------------------+
| 8080 |  None   | healthy  | <instance-a>           |
| 8080 |  None   | healthy  | <instance-b>           |
+------+---------+----------+------------------------+
```

### 9.3 Check RHEL App2

```bash
aws ssm start-session --target "$(jq -r .app2.a.instance_id .ha-work/deployment.json)"
```

Inside RHEL:

```bash
sudo systemctl is-active app2 filebeat-a filebeat-b node-exporter
sudo podman ps
curl -fsS http://127.0.0.1:8080/actuator/health/readiness
curl -fsS http://127.0.0.1:9100/metrics | sed -n '1,10p'
findmnt /var/lib/management/app2
exit
```

Expected result

Four `active` services

```text
CONTAINER ID   IMAGE                                    COMMAND               CREATED       STATUS       PORTS      NAMES
<internal>     quay.io/prometheus/node-exporter:v1.9.1  --path.rootfs=/ho...  11 hours ago  Up 11 hours  9100/tcp   app2-node-exporter
<internal>     docker.elastic.co/beats/filebeat:8.19.4  -e -c /usr/share/...  11 hours ago  Up 11 hours             app2-filebeat-a
<internal>     docker.elastic.co/beats/filebeat:8.19.4  -e -c /usr/share/...  11 hours ago  Up 11 hours             app2-filebeat-b

{"status":"UP"}

# HELP go_gc_duration_seconds A summary of the wall-time pause (stop-the-world) duration in garbage collection cycles.
# TYPE go_gc_duration_seconds summary
go_gc_duration_seconds{quantile="0"} ...
go_gc_duration_seconds{quantile="0.25"} ...
go_gc_duration_seconds{quantile="0.5"} ...
go_gc_duration_seconds{quantile="0.75"} ...
go_gc_duration_seconds{quantile="1"} ...
go_gc_duration_seconds_sum ...
go_gc_duration_seconds_count ...

TARGET                   SOURCE       FSTYPE OPTIONS
/var/lib/management/app2 /dev/nvme1n1 xfs    rw,relatime,seclabel,attr2,inode64,logbufs=8,logbsize=32k,sunit=8,swidth=8,noquota
```

## 10. Smoke Test

### 10.1 Log in to the Management Web

Get the URL:

```bash
jq -r .public_url .ha-work/deployment.json
```

Expected result

```text
http://management-platform-lab-public-xxx.us-east-1.elb.amazonaws.com
```

Retrieve the admin password locally

```bash
python3 -c 'import json; print(json.load(open(".ha-work/runtime.json"))["ADMIN_PASSWORD"])'

export MP_BASE_URL="$(jq -r '.public_url' .ha-work/deployment.json)"

export MP_TOKEN="$(
  jq -c '{username:"admin", password:.ADMIN_PASSWORD}' .ha-work/runtime.json |
  curl -fsS \
    -X POST "${MP_BASE_URL}/api/auth/token" \
    -H 'Content-Type: application/json' \
    --data-binary @- |
  jq -er '.access_token // empty'
)"
```

Expected result: the generated password

Open the URL and login

```text
Username: admin
Password: ADMIN_PASSWORD from the runtime secret
```

Expected result: log in successfully

### 10.2 Add a read-only user

#### 10.2.1 Create a read-only user

After logging in via the `admin` account interface, click
`User Manager`, input `username`, `password`, `roles-VIEWER`, `enabled-true`,
Save User

Expected result: You can see the user that was just created at `List users`

#### 10.2.2 Login using the new user

Log in to the web interface using the new user account

Expected result: You can log in to the web interface with the new user account,
but only with read-only access.

### 10.3 API Call

#### 10.3.1 Call API of App1

```bash
curl -sS \
  -H "Authorization: Bearer $MP_TOKEN" \
  -w '\nHTTP status: %{http_code}\n' \
  "${MP_BASE_URL}/api/app1/hello"
```

Expected result

```text
{"message":"hello from management-platform","service":"app1","instance":"app1-a-xxx,"site":"a"}
HTTP status: 200
```

### 10.3.2 Call API of App2

```bash
curl -sS \
  -H "Authorization: Bearer $MP_TOKEN" \
  -w '\nHTTP status: %{http_code}\n' \
  "${MP_BASE_URL}/api/app2/hello"
```

```text
{"service":"app2","instance":"i-xxx","site":"a","message":"hello from management-platform"}
HTTP status: 200
```

#### 10.3.3 App1 call App2

```bash
curl -sS \
  -H "Authorization: Bearer $MP_TOKEN" \
  -w '\nHTTP status: %{http_code}\n' \
  "${MP_BASE_URL}/api/app1/call/app2"
```

Expected result

```text
{"target":"app2","caller":"app1","body":"{\"service\":\"app2\",\"instance\":\"i-xxx\",\"site\":\"a\",\"message\":\"hello from management-platform\"}","selectedSite":"b","callerSite":"b"}
HTTP status: 200
```

### 10.4 Monitoring, Logging, and Tracing

#### 10.4.1 Monitoring-Observability

Click `Observability` in web interface, then click `Run query`

Expected result

```text
metric	value	timestamp
{"__name__":"up","instance":<internalIP>,"job":"rhel-nodes","site":"b"}	1	1791814085.567
{"__name__":"up","instance":<internalIP>,"job":"app2","site":"a"}	1	1791814085.567
```

Then run the following query

```bash
node_memory_MemAvailable_bytes
```

Expected result

```text
metric	value	timestamp
{"__name__":"node_memory_MemAvailable_bytes","instance":<InternalIP>,"job":"rhel-nodes","site":"a"}	737681412	1791814206.833
{"__name__":"node_memory_MemAvailable_bytes","instance":<InternalIP>,"job":"rhel-nodes","site":"b"} 741752812	1791814206.833
```

#### 10.4.2 Logging

Click `Log Manager` in Web, then click `Search last 24 hours`

Expected result

```text
2026-10-12T14:11:24.181Z			2026-10-12 14:11:24,181 org.apache.skywalking.oap.server.core.storage.ttl.DataTTLKeeperTimer 91 [pool-8-thread-1] INFO [] - Beginning to remove expired metrics from the storage.
```

#### 10.4.3 Tracing

Click `Traffic Manager`, then input

```bash
{
  "query": "query { version }",
  "variables": {}
}
```

Expected result

```text
{
  "data": {
    "version": "10.2.0-a0a00b9"
  }
}
```

### 10.5 Failover

Verify the deployment status of app1

```bash
kubectl get deploy,ds -A | grep app1
```

Expected result

```text
applications    deployment.apps/app1-a                         1/1     1            1           22h
applications    deployment.apps/app1-b                         1/1     1            1           22h
```

Simulate a failure of Site A for App1

```bash
kubectl scale deployment app1-a --replicas=0 -n applications
```

Verify app1-a has stopped

```bash
kubectl get deploy,ds -A | grep app1
```

Expected result

```text
applications    deployment.apps/app1-a                         0/0     0            0           22h
applications    deployment.apps/app1-b                         1/1     1            1           22h
```

Call App1 API again

```bash
curl -sS \
  -H "Authorization: Bearer $MP_TOKEN" \
  -w '\nHTTP status: %{http_code}\n' \
  "${MP_BASE_URL}/api/app1/hello"
```

Expected result

```text
{"message":"hello from management-platform","site":"b","instance":"app1-b-xxx","service":"app1"}
HTTP status: 200
```

App1 call App2

```bash
curl -sS \
  -H "Authorization: Bearer $MP_TOKEN" \
  -w '\nHTTP status: %{http_code}\n' \
  "${MP_BASE_URL}/api/app1/call/app2"
```

Expected result

```text
{"target":"app2","caller":"app1","body":"{\"message\":\"hello from management-platform\",\"site\":\"b\",\"instance\":\"i-xxx\",\"service\":\"app2\"}","selectedSite":"b","callerSite":"b"}
HTTP status: 200
```

## 11. Useful Logs

### 11.1 Kubernetes Logs

```bash
kubectl -n platform logs deployment/management-a --tail=100
kubectl -n gateway logs deployment/gateway-a --tail=100
kubectl -n applications logs deployment/app1-a --tail=100
kubectl -n grdc logs deployment/nacos-a --tail=100
kubectl -n observability logs deployment/oap-a -c oap --tail=100
kubectl -n observability logs deployment/logstash-a -c logstash --tail=100
kubectl -n observability logs deployment/prometheus-a -c rule-sync --tail=50
```

Expected result: no repeated startup, authentication, Oracle or Elasticsearch connection failures.

### 11.2 RHEL and Elasticsearch Logs

```bash
# App2 hosts
aws ssm start-session --target "$(jq -r .app2.a.instance_id .ha-work/deployment.json)"
sudo journalctl -u app2 -n 100 --no-pager
sudo journalctl -u filebeat-a -u filebeat-b -u node-exporter -n 100 --no-pager
# ES hosts
aws ssm start-session --target "$(jq -r .es_instances.a .ha-work/deployment.json)"
sudo journalctl -u elasticsearch -n 100 --no-pager
sudo tail -100 /var/log/cloud-init-output.log
curl -fsS 'http://127.0.0.1:9200/_cat/indices?v'
```

Expected result: services remain healthy; ES contains platform log and SkyWalking indices after test traffic.
Filebeat sends logs to both sites; OAP traffic is load-balanced and traces are not guaranteed to exist in both independent ES stores.

## 12. Cleanup

Only run cleanup when the project is no longer needed

### 12.1 Prepare and inventory

Check AWS account

```bash
source .venv/bin/activate
export AWS_PROFILE=management-admin
export AWS_REGION=us-east-1
export AWS_DEFAULT_REGION="$AWS_REGION"
export AWS_PAGER=""
aws sts get-caller-identity

export MP_EXPECTED_ACCOUNT_ID="$(aws sts get-caller-identity --query Account --output text)"
export MP_NAME="$(jq -r .name .ha-work/deployment.json)"
aws eks update-kubeconfig --name "$(jq -r .cluster_name .ha-work/deployment.json)" --region "$AWS_REGION"
python3 docs/scripts/cleanup.py prepare
```

Expected result

```text
PREPARED. No AWS resources have been changed. Review cleanup-inventory.json.
```

### 12.2 Stop workloads and delete Kubernetes resources

This stops App2 on both EC2 hosts, removes TargetGroupBindings before
uninstalling AWS Load Balancer Controller, deletes the five project namespaces
and Prometheus PVCs, and deletes dedicated cluster-scoped resources.

```bash
python3 docs/scripts/cleanup.py stop --confirm-project "$MP_NAME"
```

Expected result

```text
ECR EMPTIED. Repositories will be deleted by Terraform.
```

## 12.4 Disable RDS deletion protection

```bash
python3 docs/scripts/cleanup.py database --confirm-project "$MP_NAME"
```

Type `APPLY UNPROTECT` during process

Expected result

```text
DATABASE READY: deletion protection update applied.
```

## 12.5 Destroy Terraform-managed infrastructure

```bash
python3 docs/scripts/cleanup.py destroy --confirm-project "$MP_NAME"
```

Type `APPLY DESTROY` during process

Expected result

```text
DESTROYED: Terraform apply completed.
```

## 12.6 Delete retained data and manually created project artifacts

```bash
python3 docs/scripts/cleanup.py extras --confirm-project "$MP_NAME"
```

Expected result

```text
EXTRAS REQUESTED: retained EBS, project RDS manual snapshots, logs, key and dedicated secrets.
Wait for asynchronous AWS deletion before running verify.
```

## 12.7 Verify the environment is gone

```bash
python3 docs/scripts/cleanup.py verify
```

Expected result

```text
PASS: tracked infrastructure, volumes, snapshots, log groups, repositories and state checks passed.
```

# 12.8 Delete the dedicated versioned Terraform state bucket — LAST

Only after 12.7 passed

```bash
export MP_STATE_BUCKET="$(jq -r .bucket .ha-work/cleanup-context.json)"
echo "$MP_STATE_BUCKET"
python3 docs/scripts/cleanup.py state-bucket \
  --confirm-project "$MP_NAME" \
  --confirm-bucket "$MP_STATE_BUCKET"
```

Expected:

```text
STATE BUCKET DELETED: management-tfstate-<account>-us-east-1
FINISHED. Do not run Terraform against this removed backend.
```

## 12.9 Final check and local cleanup

```bash
aws s3api head-bucket --bucket "$MP_STATE_BUCKET"
```

Expected: **404 Not Found** (403 Access Denied is not proof of deletion)

Cleanup is finished.

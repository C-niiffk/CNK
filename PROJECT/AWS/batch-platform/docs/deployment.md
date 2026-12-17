## 1. Preparation Before Deployment

### 1.1 Import the Project

Import `batch-platform.zip` in AWS CloudShell

Unzip the project

```bash
unzip batch-platform.zip
```

Check the project

```bash
cd batch-platform
ls
```


Expected result
```text
frontend-service backend-service agent-service application-service
terraform        docs            pom.xml       README.md
```
### 1.2 Tool Requirements

Check the version of tools

```bash
aws --version
terraform version
docker version
docker info 
jq --version
python3 --version
```

| Tool      | Requirement                 | Instruction                                |
|-----------|-----------------------------|--------------------------------------------|
| AWS CLI   | v2.x                        | Calls AWS APIs from CloudShell or terminal |
| Terraform | `>=1.11.0` and `<2.0.0`     | Must match `terraform/version.tf`          |
| Docker    | Client and daemon must work | Builds four service images                 |
| jq        | 1.6 or later preferred      | Parses Terraform JSON outputs              |
| Python    | 3.9 or later preferred      | Runs helper scripts                        |

### 1.3 Configure AWS Identity and Region

Set the region

```bash
export AWS_REGION=us-east-1
export AWS_DEFAULT_REGION="$AWS_REGION"
export AWS_PAGER=""
```
Check AWS identity

```bash
aws sts get-caller-identity
```
Expected result

```json
{
  "UserID": "...",
  "Account": "...",
  "Arn": "arn:aws:iam::..."
}
```

### 1.4 Check Oracle RDS Engine Version and Instance Class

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
export BATCH_ORACLE_VERSION="19.0.0.0.ru-2026-07.mrp-2026-07.r1"
```

Check whether `db.t3.small` is orderable

```bash
aws rds describe-orderable-db-instance-options \
  --engine oracle-se2 \
  --engine-version "$BATCH_ORACLE_VERSION" \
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

## 2. Create the Terraform State S3 Bucket

### 2.1 Create S3

Create a unique bucket name

```bash
export BATCH_ACCOUNT_ID="$(aws sts get-caller-identity --query Account --output text)"
export BATCH_STATE_BUCKET="batch-tfstate-${BATCH_ACCOUNT_ID}-${AWS_REGION}"
echo "$BATCH_STATE_BUCKET"
```

Expected result
```text
batch-tfstate-123456789012-us-east-1
```

Create the bucket (for us-east-1)

```bash
aws s3api create-bucket \
  --bucket "$BATCH_STATE_BUCKET"
```

Expected result

```json
{
    "Location": "/batch-tfstate-123456789012-us-east-1",
    "BucketArn": "arn:aws:s3:::batch-tfstate-123456789012-us-east-1"
}
```

### 2.2 Configure S3 Settings

Enable versioning

```bash
aws s3api put-bucket-versioning \
  --bucket "$BATCH_STATE_BUCKET" \
  --versioning-configuration Status=Enabled
```

Expected result: no output and exit code `0`

Block public access

```bash
aws s3api put-public-access-block \
  --bucket "$BATCH_STATE_BUCKET" \
  --public-access-block-configuration \
  'BlockPublicAcls=true,IgnorePublicAcls=true,BlockPublicPolicy=true,RestrictPublicBuckets=true'
```

Expected result: no output and exit code `0`

Enable encryption

```bash
aws s3api put-bucket-encryption \
  --bucket "$BATCH_STATE_BUCKET" \
  --server-side-encryption-configuration \
  '{"Rules":[{"ApplyServerSideEncryptionByDefault":{"SSEAlgorithm":"AES256"}}]}'
```

Expected result: no output and exit code `0`

Verify

```bash
aws s3api get-bucket-versioning --bucket "$BATCH_STATE_BUCKET"
aws s3api get-public-access-block --bucket "$BATCH_STATE_BUCKET"
aws s3api get-bucket-encryption --bucket "$BATCH_STATE_BUCKET"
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
bucket = "$BATCH_STATE_BUCKET"
key = "batch-platform/lab/terraform.tfstate"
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
bucket = "batch-tfstate-123456789012-us-east-1"
key = "batch-platform/lab/terraform.tfstate"
region = "us-east-1"
encrypt = true
use_lockfile = true
```

### 3.2 Create `terraform/terraform.tfvars`

Get public IP for the ALB allowlist

```bash
export BATCH_CLIENT_IP="$(curl -fsS https://checkip.amazonaws.com | tr -d '\n')"
echo "$BATCH_CLIENT_IP"
```

Expected result

```text
203.0.113.10
```

Create `terraform/terraform.tfvars`
(Refer to `terraform/terraform.tfvars.example`)

```bash
cat > terraform/terraform.tfvars <<EOF
region = "$AWS_REGION"
project = "batch-platform"
environment = "lab"
use_custom_domain = false
domain_name = ""
hosted_zone_id = ""
allowed_cidrs = ["${BATCH_CLIENT_IP}/32"]
oracle_engine_version = "$BATCH_ORACLE_VERSION"
db_instance_class = "db.t3.small"
image_tag = "jdk21-v1"
deploy_services = false
protect_data = true
final_snapshot_identifier = "batch-platform-lab-final"
alarm_email = ""
EOF
```

Verify

```bash
cat terraform/terraform.tfvars
```

Expected result

```hcl
region = "us-east-1"
project = "batch-platform"
environment = "lab"
use_custom_domain = false
domain_name = ""
hosted_zone_id = ""
allowed_cidrs = ["203.0.113.10/32"]
oracle_engine_version = "19..."
db_instance_class = "db.t3.small"
image_tag = "jdk21-v1"
deploy_services = false
protect_data = true
final_snapshot_identifier = "batch-platform-lab-final"
alarm_email = ""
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

## 4. First Terraform Plan and Apply (Infrastructure)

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

- VPC and Subnets
- NAT Gateways and Route Tables
- Security Groups
- RDS Oracle
- ECR Repositories
- ECS cluster and task definitions
- Public and Internal ALBs
- Public ALB HTTP listener on port 80
- CloudWatch log groups and alarms
- Secrets Manager secret

Expected resources should not include active ECS services because

```hcl
deploy_services = false
```

### 4.2 Terraform Apply

Run

```bash
terraform -chdir=terraform apply initial.tfplan
```

Expected result (This step can take 20-60 mins because RDS Oracle may take time)

```text
Apply complete! Resources: ... added, 0 changed, 0 destroyed.
```

Check outputs

```bash
terraform -chdir=terraform output
```

Expected output names

```text
url
cluster_name
db_identifier
ecr_repositories
runtime_secret_arn
init_task_definition
init_network_configuration
target_group_arns
log_group_prefix
alb_log_bucket
rds_master_secret_arn
```

Check RDS status

```bash
aws rds describe-db-instances \
  --db-instance-identifier "$(terraform -chdir=terraform output -raw db_identifier)" \
  --query 'DBInstances[0].{Status:DBInstanceStatus,Public:PubliclyAccessible,Encrypted:StorageEncrypted,Endpoint:Endpoint.Address}' \
  --output table
```

Expected result

```text
Status     available
Public     False
Encrypted  True
Endpoint   batch-platform-lab...
```

## 5. Prepare Application Runtime

### 5.1 Verify ECR Repositories

Run

```bash
terraform -chdir=terraform output -json ecr_repositories | jq
```

Expected result

```json
{
  "agent-service": "123456789012.dkr.ecr.us-east-1.amazonaws.com/batch-platform-lab/agent-service",
  "application-service": "123456789012.dkr.ecr.us-east-1.amazonaws.com/batch-platform-lab/application-service",
  "backend-service": "123456789012.dkr.ecr.us-east-1.amazonaws.com/batch-platform-lab/backend-service",
  "frontend-service": "123456789012.dkr.ecr.us-east-1.amazonaws.com/batch-platform-lab/frontend-service"
}
```

### 5.2 Build and Push Docker Images

Build and push images

```bash
export IMAGE_TAG="jdk21-v1"
bash docs/scripts/build-push.sh
```

Expected result near the end

```text
Pushed four images with release tag jdk21-v1
```

The script builds and pushes

- frontend-service
- backend-service
- agent-service
- application-service

Verify all image tags exist

```bash
terraform -chdir=terraform output -json ecr_repositories | jq -r 'to_entries[] | "\(.key) \(.value)"' | while read -r SERVICE REPO_URL; do
  REPO_NAME="$(echo "$REPO_URL" | cut -d/ -f2-)"
  echo "Checking $SERVICE -> $REPO_NAME"
  aws ecr describe-images \
    --repository-name "$REPO_NAME" \
    --image-ids imageTag="$IMAGE_TAG" \
    --query 'imageDetails[0].{Digest:imageDigest,Tags:imageTags,PushedAt:imagePushedAt}' \
    --output table
done
```

Expected result

```text
Checking frontend-service -> batch-platform-lab/frontend-service
Digest   sha256:...
Tags     jdk21-v1
```

### 5.3 Initialize Runtime Secrets

Run (Only once for a new environment, do not rerun it
after DB users have been created unless rotate Oracle users)

```bash
python3 docs/scripts/init-secrets.py
```

Expected result

```text
Runtime secret initialized. Retrieve only ui_password for login.
```

Verify required keys without printing values

```bash
export BATCH_RUNTIME_SECRET="$(terraform -chdir=terraform output -raw runtime_secret_arn)"

aws secretsmanager get-secret-value \
  --secret-id "$BATCH_RUNTIME_SECRET" \
  --query SecretString \
  --output text | python3 -c 'import json,sys; print(sorted(json.load(sys.stdin).keys()))'
```

Expected result

```text
['internal_token', 'owner_password', 'reader_password', 'ui_password']
```

## 6. DB Initialization

Run

```bash
python3 docs/scripts/run-init.py
```

Expected result

```text
Initialization task: arn:aws:ecs:...
{
  "stoppedReason": "...",
  "containers": [
    {
      "name": "init",
      "exitCode": 0,
      "reason": null
    }
  ]
}
Schema task passed. Check SCHEMA_INITIALIZED version=1 in logs, then enable services.
```

Check the init log

```bash
aws logs tail "$(terraform -chdir=terraform output -raw log_group_prefix)/init" --since 30m
```

Expected log line

```text
SCHEMA_INITIALIZED version=1
```

## 7. Deploy ECS Services

### 7.1 Enable ECS Services

Change `deploy_services` to `true` in `terraform.tfvars`

```bash
python3 - <<'PY'
from pathlib import Path
import re

p = Path("terraform/terraform.tfvars")
text = p.read_text()
text, count = re.subn(r'(?m)^deploy_services\s*=\s*false\s*$', 'deploy_services = true', text)
if count != 1:
    raise SystemExit("Expected exactly one deploy_services=false entry.")
p.write_text(text)
PY
```

Verify

```bash
grep '^deploy_services' terraform/terraform.tfvars
```

Expected result

```text
deploy_services = true
```

Terraform Plan

```bash
terraform -chdir=terraform plan -out=services.tfplan
```

Expected result

```text
Plan: ... to add, 0 to change, 0 to destroy.
```

Expected new resources

- `aws_ecs_service.app["app1"]`
- `aws_ecs_service.app["app2"]`
- `aws_ecs_service.core["frontend"]`
- `aws_ecs_service.core["backend"]`

Terraform Apply

```bash
terraform -chdir=terraform apply services.tfplan
```

Expected result

```text
Apply complete!
```

### 7.2 Wait for Services Deployment to Complete

Get cluster and service names

```bash
export BATCH_CLUSTER="$(terraform -chdir=terraform output -raw cluster_name)"
terraform -chdir=terraform output -json service_names | jq
```

Expected result

```json
[
  "batch-platform-lab-frontend",
  "batch-platform-lab-backend",
  "batch-platform-lab-app1",
  "batch-platform-lab-app2"
]
```

Wait

```bash
terraform -chdir=terraform output -json service_names > /tmp/batch-services.json

python3 - <<'PY'
import json
import os
import subprocess

services = json.load(open("/tmp/batch-services.json"))
subprocess.run(
    ["aws", "ecs", "wait", "services-stable", "--cluster", os.environ["BATCH_CLUSTER"], "--services", *services],
    check=True
)
print("ECS services are stable.")
PY
```

Expected result

```text
ECS services are stable.
```

Deploy is finished.

## 8. Post-Deployment Check

### 8.1 Check ECS Service Status

Run

```bash
aws ecs describe-services \
  --cluster "$BATCH_CLUSTER" \
  --services $(terraform -chdir=terraform output -json service_names | jq -r '.[]') \
  --query 'services[].{Name:serviceName,Desired:desiredCount,Running:runningCount,Pending:pendingCount,Status:status}' \
  --output table
```

Expected result

```text
Name                         Desired  Running  Pending  Status
batch-platform-lab-frontend  1        1        0        ACTIVE
batch-platform-lab-backend   1        1        0        ACTIVE
batch-platform-lab-app1      1        1        0        ACTIVE
batch-platform-lab-app2      1        1        0        ACTIVE
```

### 8.2 Check ALB Target Health

Run

```bash
terraform -chdir=terraform output -json target_group_arns | jq -r '.[]' | while read -r TG_ARN; do
  echo "Target group: $TG_ARN"
  aws elbv2 describe-target-health \
    --target-group-arn "$TG_ARN" \
    --query 'TargetHealthDescriptions[].{Target:Target.Id,Port:Target.Port,State:TargetHealth.State,Reason:TargetHealth.Reason}' \
    --output table
done
```

Expected result

```text
State
healthy
```

### 8.3 Check RDS Status

Run

```bash
aws rds describe-db-instances \
  --db-instance-identifier "$(terraform -chdir=terraform output -raw db_identifier)" \
  --query 'DBInstances[0].{Status:DBInstanceStatus,MultiAZ:MultiAZ,Public:PubliclyAccessible,Encrypted:StorageEncrypted,Endpoint:Endpoint.Address}' \
  --output table
```

Expected result if `multi_az = false`

```text
Status     available
MultiAZ    False
Public     False
Encrypted  True
Endpoint   ...
```

## 9. Smoke Test

### 9.1 Get the Frontend URL and UI Password

Get URL

```bash
terraform -chdir=terraform output -raw url
```

Expected result

```text
http://batch-platform-lab-pub-xxxx.us-east-1.elb.amazonaws.com
```

Get UI password

```bash
export BATCH_RUNTIME_SECRET="$(terraform -chdir=terraform output -raw runtime_secret_arn)"

aws secretsmanager get-secret-value \
  --secret-id "$BATCH_RUNTIME_SECRET" \
  --query SecretString \
  --output text | python3 -c 'import json,sys; print(json.load(sys.stdin)["ui_password"])'
```

Expected result

```text
<generated password>
```

Login

```text
Username: operator
Password: value from ui_password
```

### 9.2 Test Batch Job

#### 9.2.1 Test a `SH` job from the frontend UI

1. Select `app1`
2. Select job type `SH Script`
3. Enter a business date, for example `2026-09-14`
4. Click `Submit`
5. Wait a few seconds
6. Check the job table on the page

Expected result

```text
A new job record appears in the job table.
The job status changes from SUBMITTED/RUNNING to SUCCEEDED.
The result shows that the shell batch job was executed by app1.
```

#### 9.2.2 Test an `API` job from the frontend UI

1. Select `app2`
2. Select job type `API Call`
3. Enter a business date, for example `2026-09-14`
4. Click `Submit`
5. Wait a few seconds
6. Check the job table on the page

Expected result

```text
A new app2 API job appears.
The final status becomes SUCCEEDED.
The result shows that the API batch job was executed by app2.
```

## 10. Useful Logs

Frontend logs

```bash
aws logs tail "$(terraform -chdir=terraform output -raw log_group_prefix)/frontend" --since 30m
```

Backend logs

```bash
aws logs tail "$(terraform -chdir=terraform output -raw log_group_prefix)/backend" --since 30m
```

App logs

```bash
aws logs tail "$(terraform -chdir=terraform output -raw log_group_prefix)/app1" --since 30m
aws logs tail "$(terraform -chdir=terraform output -raw log_group_prefix)/app2" --since 30m
```

Expected result

- Frontend should show successful requests.
- Backend should show accepted and completed jobs.
- Agent/Application logs should show job execution.
- There should be no repeated crash or health check failure.

## 11. Cleanup

Only run cleanup when the project is no longer needed

### 11.1 Remove ECS Services, Tasks and ALBs

Check AWS account

```bash
export AWS_REGION=us-east-1
export AWS_DEFAULT_REGION="$AWS_REGION"
export AWS_PAGER=""
export BATCH_EXPECTED_ACCOUNT_ID="$(aws sts get-caller-identity --query Account --output text)"
export BATCH_NAME=batch-platform-lab
aws sts get-caller-identity
```

Save cleanup context and local state backup

```bash
python3 docs/scripts/cleanup.py prepare
```

Expected result

```text
PREPARED. No AWS resources have been changed.
```

Stop application tasks, delete ECS services and remove both ALBs

```bash
python3 docs/scripts/cleanup.py stop
```

Expected result

```text
STOPPED: ECS services/tasks and both ALBs are removed.
```

### 11.2 Delete RDS, Snapshots, Backups and Option Groups

Run

```bash
python3 docs/scripts/cleanup.py database
```

Expected result

```text
DATABASE REMOVED: instance, snapshots, automated backups and option groups.
```

### 11.3 Delete ECR Repositories and Images

Run

```bash
python3 docs/scripts/cleanup.py ecr
```

Expected result

```text
ECR REMOVED: all four project repositories are absent.
```

### 11.4 Empty the ALB Log Bucket

Run

```bash
python3 docs/scripts/cleanup.py logs-bucket
```

Expected result

```text
Plan: 0 to add, 0 to change, <N> to destroy.
```

### 11.5 Destroy Remaining Terraform Resources

Run

```bash
terraform -chdir=terraform plan -destroy -out=destroy-final.tfplan
terraform -chdir=terraform show -no-color destroy-final.tfplan
```

Expected result

```text
Changes to Outputs:[...]
```

Run

```bash
terraform -chdir=terraform apply destroy-final.tfplan
```

Expected result

```text
Apply complete! Resources: 0 added, 0 changed, <N> destroyed.
```

### 11.6 Remove Remaining Secrets, Logs, and Task Definitions

Run

```bash
python3 docs/scripts/cleanup.py extras
```

Expected result

```text
EXTRAS CLEANUP REQUESTED.
Task definition revisions awaiting asynchronous AWS deletion: <N>
```

### 11.7 Verify Cleanup

Run

```bash
python3 docs/scripts/cleanup.py verify
```

Expected result

```text
PASS: Terraform has no managed resources; project checks passed.
```

### 11.8 Delete Project State and the State Bucket

Run only after Step 11.7 passes

```bash
python3 docs/scripts/cleanup.py state-bucket
```

Expected result

```text
STATE BUCKET DELETED: batch-tfstate-123456789012-us-east-1
FINISHED. Do not run Terraform using this removed project state.
```

Cleanup is finished.


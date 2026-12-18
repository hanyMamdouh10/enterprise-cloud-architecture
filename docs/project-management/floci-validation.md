# TASK 00.04 — Floci Local Installation & Validation

## Objective
Validate Floci as a local AWS emulator environment, harden its Docker Compose setup, document verified service support, and capture real runtime constraints before Terraform provisioning.

## Environment & Setup
- **Compose File:** `/home/hany/floci_local/docker-compose.yml` (backup: `docker-compose.yml.bak`)
- **Container:** `floci_emulator` (`floci/floci:latest`)
- **Version:** `floci 2.7.0 native` (`Quarkus 4.0.1`, startup ~`1.330s`)
- **Port Binding:** `127.0.0.1:4566:4566` (restricted from `0.0.0.0` to localhost)
- **Network:** `floci_local_default` (`bridge`, `172.21.0.0/16`, embedded DNS `172.21.0.2:53`)
- **Volume:** Named volume `floci_local_floci_data` mounted at `/app/data` (`floci:root`)
- **AWS CLI:** `aws-cli/2.34.12` using isolated profile `floci` (`endpoint_url=http://localhost:4566`, `region=us-east-1`, `cli_pager=""`); `default` profile untouched
- **Resource Footprint (idle snapshot):** `95.42MiB / 14.97GiB` RAM (`0.62%`), `0.16%` CPU

## Tests Performed

### 1. Container Health & Endpoint
- Status: **Passed** (`Up (healthy)`, `HTTP 200 OK` on `http://localhost:4566/`)

### 2. S3 End-to-End CRUD Smoke Test
- Status: **Passed** (`mb` -> stdin `cp` -> download verify `floci ok` -> `rm` -> `rb`)

### 3. AWS Service API Checks (20 Services)
- **Full CRUD Tested (1):** `S3`
- **Control Plane (`list`/`describe`/`get`/`sts`) Passed (19):** `STS` (`Account: 000000000000`), `IAM`, `DynamoDB`, `SQS`, `Secrets Manager`, `SSM`, `EC2` (default VPC `vpc-fb39587624bc3ffaa`, `172.31.0.0/16`), `Lambda`, `SNS`, `CloudWatch Logs`, `EventBridge`, `KMS`, `RDS`, `ELBv2`, `Route 53`, `CloudFormation`, `ECR`, `ECS`, `API Gateway`

### 4. Persistence Test (S3 across `docker compose restart`)
- Status: **Confirmed In-Memory by Default**
- Startup log: `Storage: memory  Path: /app/data` (`resourceexplorer2=hybrid` writes to `/app/data`, explaining the `resourceexplorer2-*.json` files).
- After restart, `s3 ls` returned empty and `HeadObject` on the test object returned `404 Not Found`.

## Known Limitations & Configuration Flags Discovered
1. **IAM Policy Enforcement Disabled by Default:** Startup log shows `IAM: policy enforcement disabled`. Enable `FLOCI_SERVICES_IAM_ENFORCEMENT_ENABLED=true` when validating least-privilege IAM policies.
2. **Docker Socket Unmounted (Intentional for Host Isolation):**
   - Control plane only (no containers): `rds`, `elasticache`, `memorydb`, `opensearch`, `neptune`, `docdb`, `msk`, `eks`, `timestreaminfluxdb`, `ec2`.
   - Will fail when asked to launch containers: `lambda`, `ecs`, `codebuild`, `batch`, `sagemaker`, `appsync`, `pipes (Kafka sources)`, `mwaa`, `amazonmq`, `kinesisanalytics`, `redshift`, `redshift-serverless`, `rds-data`, `athena`, `ecr`, `codeartifact`, `verifiedpermissions`.
   - All other services work without Docker.
3. **Ephemeral S3 State:** Treat local cloud resources as reproducible via Terraform (`terraform apply`) rather than relying on manual state persistence.
4. **TLS Disabled:** `HTTP only` on `127.0.0.1:4566` (acceptable for localhost-only dev).

## Final Result
Passed (with documented constraints) — Ready for Terraform installation and AWS provider setup.

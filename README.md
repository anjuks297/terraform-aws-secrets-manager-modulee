# Terraform AWS Secrets Manager Module

Reusable Terraform module for securely managing AWS Secrets Manager secrets on a shared AWS platform.

## Architecture

```
┌─────────────────────────────────────────────────────────┐
│  Terraform Module (this repo)                           │
├─────────────────────────────────────────────────────────┤
│ ┌───────────────────────────────────────────────────┐   │
│ │ AWS Secrets Manager Secret                        │   │
│ │ - KMS-encrypted secret storage                    │   │
│ │ - JSON key/value pairs                            │   │
│ │ - Optional replica regions (DR)                   │   │
│ └───────────────────────────────────────────────────┘   │
│                         │                                │
│     ┌───────────────────┼───────────────────┐            │
│     │                   │                   │            │
│ ┌──────────┐  ┌─────────────────┐  ┌──────────────┐     │
│ │ Resource │  │ Rotation Config │  │ Replica     │     │
│ │ Policy   │  │ (Lambda + IAM)  │  │ Regions     │     │
│ └──────────┘  └─────────────────┘  └──────────────┘     │
│                                                          │
│ ✓ Secure defaults    ✓ Optional rotation               │
│ ✓ Runtime injection  ✓ Cross-account capable           │
│ ✓ KMS encryption     ✓ Full Terraform validation       │
└─────────────────────────────────────────────────────────┘

Applications fetch secrets at runtime
↓
No secrets in Git | No secrets in Terraform state
```

## Features

- **Secure defaults** - KMS encryption, 7-day recovery window
- **Runtime secret injection** - No hardcoded secrets in code or state
- **KMS encryption support** - Customer-managed or AWS-managed keys
- **Optional rotation support** - External Lambda-based rotation protocol
- **Replica region support** - Multi-region disaster recovery
- **Resource policy support** - Cross-account and fine-grained access control
- **CI-ready structure** - Secrets injected from GitHub Actions, CI/CD
- **Terraform validation** - Input validation and error messages

## Usage

```hcl
module "app_secret" {
  source = "github.com/anjusugathan5/terraform-aws-secrets-manager-module"

  name = "shared/platform/app/db"

  secret_values = {
    username = var.db_username
    password = var.db_password
  }

  replica_regions = [
    "eu-central-1"
  ]

  tags = {
    Environment = "prod"
    Team        = "platform"
  }
}
```

## Secure Secret Injection

**Secrets should NEVER be committed to Git.**

### Environment Variables

```bash
export TF_VAR_secret_values='{
  "username": "admin",
  "password": "your-secure-password"
}'
terraform apply
```

### GitHub Actions Secrets

```yaml
- name: Deploy secrets
  env:
    TF_VAR_secret_values: ${{ secrets.DB_CREDENTIALS }}
  run: terraform apply
```

### CI/CD Injection Best Practices

Recommended approaches:
- **GitHub Actions Secrets** - Built-in secret masking
- **GitLab CI Variables** - Protected and masked
- **HashiCorp Vault** - Dynamic secret generation
- **AWS SSM Parameter Store** - Centralized secret management
- **AWS Secrets Manager** - Rotate before Terraform applies

## Security Considerations

### Terraform State Risk

Although secrets are stored in **AWS Secrets Manager**, Terraform state may still contain secret **values** during plan/apply.

**Critical mitigations:**
- ✅ **Encrypted remote state backend** (S3 + KMS)
- ✅ **Restricted IAM access** to state backend
- ✅ **State locking** (DynamoDB for S3 backend)
- ✅ **Dedicated Terraform execution roles** (no shared credentials)
- ✅ **SSE-KMS encrypted S3 backend** (never `sse-s3`)
- ✅ **Enable S3 versioning & MFA Delete** for recovery
- ✅ **Audit CloudTrail logs** for state access

### Never Commit

- Git repositories
- `.tfvars` files (use environment variables instead)
- CI/CD logs (secret masking in GitHub Actions)
- Local `.terraform/` directories

### Production Checklist

```hcl
# ✓ Use encrypted backend
terraform {
  backend "s3" {
    bucket             = "my-terraform-state"
    key                = "secrets-manager/terraform.tfstate"
    region             = "eu-west-1"
    encrypt            = true
    dynamodb_table     = "terraform-locks"
    skip_credentials_validation = false
  }
}

# ✓ Inject secrets at runtime, never in tfvars
# ✗ WRONG: secret_values = { password = "hardcoded" }
# ✓ RIGHT: secret_values = var.secret_values (from env)
```

## Outputs

| Output | Description |
|--------|-------------|
| `secret_arn` | ARN of the secret (for IAM policies, Lambda access) |
| `secret_name` | Name of the secret (for application lookups) |
| `secret_version_id` | Current version ID (for debugging) |

## Rotation Support

The module supports **optional** AWS Secrets Manager rotation.

### Typical Production Setup

- External **Lambda rotation function** (see `examples/rotation_lambda/`)
- **IAM permissions** (least-privilege Secrets Manager access)
- **Rotation schedules** (e.g., every 30 days)
- **Application credential refresh** workflow

### Rotation Protocol (4 Steps)

1. **CREATE** — Generate new credential (e.g., password)
2. **SET** — Update target system (e.g., database user)
3. **TEST** — Validate new credential works
4. **FINISH** — Promote new credential to active

See `examples/rotation_lambda/lambda_handler.py` for PostgreSQL implementation.

### Usage

```hcl
module "db_secret" {
  source = "..."

  name        = "shared/platform/postgres/credentials"
  secret_values = var.secret_values

  # Enable rotation
  enable_rotation      = true
  rotation_lambda_arn  = aws_lambda_function.rotation.arn
  rotation_days        = 30  # Rotate every 30 days

  depends_on = [aws_lambda_function.rotation]
}
```

## Design Decisions

### Why `ignore_changes = [secret_string]`?

Once a secret is created, Terraform should **not** manage its value. This prevents:
- Accidental overwrites of secrets updated by rotation Lambdas
- State drift when applications fetch new values from Secrets Manager
- Version conflicts in multi-step rotation workflows

The secret **value** is managed by:
- ✓ Initial creation (this module)
- ✓ Automatic rotation (Lambda function)
- ✗ Terraform updates (prevented intentionally)

### Why Optional Rotation?

Rotation is **not opinionated by default** because:
- Different teams have different rotation policies (30, 60, 90 days)
- Some secrets don't rotate (API keys, static credentials)
- Lambda dependencies add complexity best managed separately
- Teams should implement their own rotation strategy

### Why `map(string)` for Secret Values?

Generic `map(string)` interface provides flexibility:
- Store JSON with `jsonencode(var.secret_values)`
- Applications parse JSON at runtime
- Supports any secret format (username/password, API keys, certificates)
- Team-agnostic design

### Why Replica Regions?

Multi-region replication enables:
- Disaster recovery across regions
- Low-latency access to secrets (read from nearest region)
- Compliance requirements (data residency)

## Inputs

| Variable | Type | Default | Required | Description |
|----------|------|---------|----------|-------------|
| `name` | string | - | Yes | Secret name (3+ chars, lowercase, hyphens/slashes allowed) |
| `secret_values` | map(string) | - | Yes | Key/value pairs for the secret |
| `description` | string | `""` | No | Human-readable description |
| `kms_key_id` | string | `null` | No | KMS key for encryption (default: AWS-managed) |
| `recovery_window_in_days` | number | `7` | No | Recovery window (7-30 days) |
| `enable_rotation` | bool | `false` | No | Enable automatic rotation |
| `rotation_lambda_arn` | string | `null` | No | Lambda ARN for rotation |
| `rotation_days` | number | `30` | No | Rotation interval in days |
| `replica_regions` | list(string) | `[]` | No | Regions to replicate secret to |
| `resource_policy` | string | `null` | No | JSON resource policy for cross-account access |
| `tags` | map(string) | `{}` | No | Tags for all resources |

## Testing

### Validate Configuration

```bash
# Check Terraform syntax
terraform validate

# Format check
terraform fmt -check

# Static analysis (optional)
tflint
checkov -f main.tf
```

### Example Deployment

```bash
# 1. Set up secret values
export TF_VAR_secret_values='{
  "username": "admin",
  "password": "secure-password"
}'

# 2. Plan and apply
terraform plan -out=plan.tfplan
terraform apply plan.tfplan

# 3. Verify secret exists
aws secretsmanager describe-secret \
  --secret-id shared/platform/app/db

# 4. Retrieve secret value
aws secretsmanager get-secret-value \
  --secret-id shared/platform/app/db
```

## Limitations & Future Work

### Known Limitations

- **No automatic password generation** — Secrets must be provided by caller
- **Rotation requires external Lambda** — Not bundled in module to keep it simple
- **Cross-account access requires manual policy** — No built-in cross-account templates
- **No certificate rotation** — Only supports key/value pairs (e.g., passwords, API keys)

### TODO

- [ ] Add automatic password generation submodule
- [ ] Add Terratest integration tests
- [ ] Add cross-account access templates
- [ ] Add tfsec/checkov enforcement rules
- [ ] Add certificate rotation support
- [ ] Add CloudWatch alarms for rotation failures
- [ ] Add SNS notifications on rotation events

## Contributing

1. **Test locally** — `terraform validate && terraform plan`
2. **Use `terraform fmt`** for formatting
3. **Add tests** to `examples/` for new features
4. **Update README** for user-facing changes
5. **Run `terraform validate`** before committing

## License

MIT

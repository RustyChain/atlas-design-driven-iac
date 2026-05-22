# Atlas Terragrunt Output

## Purpose

This folder contains generated Terraform-with-Terragrunt MVP renderer output from Atlas default demo cloud data.

## Relationship To Terraform-Family Render Plan

The Terragrunt output is aligned with the Terraform-family render plan used by direct Terraform output. Domain module behavior should remain equivalent where practical, while Terragrunt owns environment orchestration, inputs, and local-state-safe wrapper configuration.

## Folder Structure

```text
IAC/Terragrunt/
├── root.hcl
├── common.hcl
├── modules/
└── environments/
    └── dev-local/
        ├── terragrunt.hcl
        ├── env.hcl
        ├── inputs.hcl
        └── generated/
```

Environment path: `IAC/Terragrunt/environments/dev-local/`

Module path: `IAC/Terragrunt/modules/`

## Validation Strategy And Commands

The Terragrunt output was validated with non-destructive commands from the environment folder:

```powershell
terragrunt hclfmt --terragrunt-check
terragrunt init -backend=false
terragrunt validate
```

`terragrunt init -backend=false` may create local cache artifacts such as `.terragrunt-cache/` and `.terraform.lock.hcl`.

## Remote State And Backend Caution

This MVP uses local-state-safe validation. It does not create S3 buckets, DynamoDB tables, remote state, or cloud backend resources.

## Assumptions And Unsupported Payload Notes

Assumptions are emitted as HCL comments and generated metadata. Unsupported or preserve-only payloads are recorded in:

```text
IAC/Terragrunt/environments/dev-local/generated/
```

Known preserved cases include local VPC routes, routes with `targetSubnetId`, and blank embedded RDS config IDs.

## Secrets Handling

No real secrets are generated. RDS password and AMI ID are expected through environment-backed inputs such as:

```hcl
rds_master_password = get_env("ATLAS_RDS_MASTER_PASSWORD", "")
ec2_ami_id          = get_env("ATLAS_EC2_AMI_ID", "")
```

## Limitations

- MVP renderer output.
- Demo topology focused.
- Not production hardened.
- No deployment has been performed.
- Remote state and production secret management are deferred.

## Forbidden Commands

Do not run:

```powershell
terragrunt apply
terragrunt plan
terragrunt destroy
terragrunt import
terragrunt run-all apply
terragrunt run-all destroy
```

## Safe Review Steps

1. Review `common.hcl`, `root.hcl`, and `environments/dev-local/inputs.hcl`.
2. Review generated assumptions, unsupported payloads, and provenance metadata.
3. Run only non-destructive validation commands.
4. Remove `.terragrunt-cache/` before publishing if desired.

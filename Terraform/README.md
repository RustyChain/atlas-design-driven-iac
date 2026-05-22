# Atlas Terraform Output

## Purpose

This folder contains generated Terraform MVP renderer output from Atlas default demo cloud data.

## Folder Structure

```text
IAC/Terraform/
├── modules/
│   ├── networking/
│   ├── security/
│   ├── compute/
│   ├── database/
│   └── loadbalancing/
└── environments/
    └── dev-local/
        ├── main.tf
        ├── providers.tf
        ├── variables.tf
        ├── locals.tf
        ├── outputs.tf
        ├── versions.tf
        ├── terraform.tfvars
        └── generated/
```

Environment path: `IAC/Terraform/environments/dev-local/`

Module path: `IAC/Terraform/modules/`

Generated metadata files:

- `IAC/Terraform/environments/dev-local/generated/assumptions.auto.tf`
- `IAC/Terraform/environments/dev-local/generated/unsupported_payloads.auto.tf`
- `IAC/Terraform/environments/dev-local/generated/provenance.auto.tf`

## Validation Strategy And Commands

The Terraform output was validated with non-destructive commands from the environment folder:

```powershell
terraform fmt -check
terraform init -backend=false
terraform validate
```

`terraform init -backend=false` may download providers and create local validation artifacts such as `.terraform/` and `.terraform.lock.hcl`. It must not configure or mutate remote state.

## Assumptions And Unsupported Payload Notes

Assumptions are emitted as HCL comments and metadata. Unsupported or preserve-only payloads are recorded in generated metadata rather than silently dropped.

Known preserved cases include local VPC routes, routes with `targetSubnetId`, and blank embedded RDS config IDs.

## Secrets Handling

No real secrets are generated. RDS password values use sensitive variables/placeholders. AMI selection uses a parameterized AMI ID rather than the Atlas human label.

## Limitations

- MVP renderer output.
- Demo topology focused.
- Not production hardened.
- No deployment has been performed.
- Real environment values must be supplied and reviewed before deployment.

## Forbidden Commands For This Demo Context

Do not run:

```powershell
terraform apply
terraform plan
terraform destroy
terraform import
```

## Safe Review Steps

1. Review generated metadata under `environments/dev-local/generated/`.
2. Review `terraform.tfvars` for placeholder values.
3. Run only non-destructive validation commands.
4. Remove local validation caches before publishing if desired.

# Atlas Generated IaC Demo Output

## What This Folder Is

This folder contains generated infrastructure-as-code output from Atlas. It is a generated IaC demonstration and validation artifact built from the Atlas default demo cloud data.

## What This Folder Is Not

This folder is not the Atlas application source code. It does not contain the Unity application, XR interaction systems, editor tooling, prefabs, scenes, materials, or internal Atlas process source.

## Generated-Only Publishing Boundary

For a public generated-IaC repository, publish only this `IAC/` folder after cleanup. Do not include Atlas source folders or internal process folders.

## Supported IaC Outputs

| Output family | Path | Status summary |
| --- | --- | --- |
| Terraform | `IAC/Terraform/` | Generated and validated non-destructively with backend-disabled init and validate. |
| Terragrunt | `IAC/Terragrunt/` | Generated and validated non-destructively with local-state-safe backend-disabled init and validate. |
| Pulumi TypeScript | `IAC/Pulumi/` | Generated, npm install/build passed, local backend configured; preview requires user-provided AWS credentials. |
| CloudFormation | `IAC/CloudFormation/` | Generated CloudFormation YAML; `cfn-lint template.yaml` passed. |

## Folder Structure

```text
IAC/
├── Terraform/
├── Terragrunt/
├── Pulumi/
└── CloudFormation/
```

## Source/Generation Summary

The generated output was created from Atlas default demo cloud data using a parser-to-CIRG-to-renderer flow. The source data represents an experimental demo topology and may omit values required for production deployment.

## CIRG Summary

CIRG is the Cloud Infrastructure Resource Graph used as the intermediate model between Atlas JSON and renderer output. It carries normalized resources, relationships, assumptions, unsupported payload records, provenance metadata, deterministic ordering, and target environment metadata.

## Validation Summary

Validation performed for this generated demo output was non-destructive:

- Terraform: `terraform fmt -check`, `terraform init -backend=false`, `terraform validate`.
- Terragrunt: `terragrunt hclfmt --terragrunt-check`, `terragrunt init -backend=false`, `terragrunt validate`.
- Pulumi: local filesystem backend, `npm install`, `npm run build`; preview blocked until AWS credentials are supplied by the user environment.
- CloudFormation: `cfn-lint template.yaml` passed.

No deployment validation was performed.

## Assumptions

Generated outputs document assumptions where Atlas demo data lacked deployable values or objects. Examples include AMI ID parameterization, RDS password placeholders, NAT Gateway public subnet placement, NAT EIP creation, security rule splitting, and the CloudFormation second public subnet required for Application Load Balancer validity.

## Unsupported And Preserved Payloads

Unsupported or preserve-only data is not silently dropped. Metadata files preserve records such as local VPC routes, routes with `targetSubnetId`, and blank embedded RDS configuration IDs.

## Secrets And Credentials Policy

No AWS credentials or real secrets should be stored here. Secret-like values use placeholders, parameters, or secret config references. Generated examples require review before real deployment.

## Limitations

- MVP renderer output.
- Demo topology focused.
- Not production hardened.
- No deployment has been performed.
- No live cloud validation has been performed.
- Some records are preserved as metadata rather than rendered.
- Environment-specific values must be reviewed before deployment.

## Safe Usage

Review the output as generated demo IaC. Use validation commands only in a non-destructive way. Supply real secrets and credentials only through secure local or CI mechanisms, never by editing generated demo files with plaintext secrets.

## What Was Not Run

No commands that create, update, delete, import, deploy, or mutate cloud infrastructure were run.

Forbidden in this demo context:

- `terraform apply`, `terraform plan`, `terraform destroy`, `terraform import`
- `terragrunt apply`, `terragrunt plan`, `terragrunt destroy`, `terragrunt import`
- `pulumi up`, `pulumi preview` without intentional credential setup, `pulumi destroy`, `pulumi refresh`, `pulumi import`
- AWS CloudFormation deploy, package, validate-template, stack, and change-set commands

## Cleanup Before GitHub Upload

Review and remove local validation artifacts before publishing if they are present:

- `.terraform/`
- `.terraform.lock.hcl` if lock files are not wanted in the public example.
- `.terragrunt-cache/`
- `node_modules/`
- `.pulumi-local/`
- `bin/`
- `obj/`
- Temporary validation folders.

Keep README files and generated assumptions, unsupported payload, and provenance metadata unless there is a deliberate publishing reason to omit them.

## Suggested Review Order

1. Read this root README.
2. Review generated assumptions and unsupported payload metadata.
3. Review Terraform and Terragrunt together because they share Terraform-family rendering semantics.
4. Review Pulumi TypeScript project structure and config placeholders.
5. Review CloudFormation template, parameters, and `cfn-lint` status.
6. Decide whether a separate cleanup action should remove local validation caches before publishing.

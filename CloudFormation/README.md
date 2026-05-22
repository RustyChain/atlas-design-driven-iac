# Atlas CloudFormation Output

## Purpose

This folder contains generated CloudFormation YAML MVP renderer output from Atlas default demo cloud data.

## Folder Structure

```text
IAC/CloudFormation/
└── environments/
    └── dev-local/
        ├── template.yaml
        ├── parameters.dev-local.json
        ├── README.md
        └── generated/
            ├── assumptions.yaml
            ├── unsupported-payloads.yaml
            └── provenance.yaml
```

Template path: `IAC/CloudFormation/environments/dev-local/template.yaml`

Parameters path: `IAC/CloudFormation/environments/dev-local/parameters.dev-local.json`

## cfn-lint Validation Status And Strategy

CloudFormation validation uses local structural linting only:

```powershell
cfn-lint template.yaml
```

After the lint fix action, `cfn-lint template.yaml` passed with exit code `0`.

AWS CLI deployment validation is intentionally out of scope.

## CloudFormation Assumptions

Assumptions are emitted as YAML comments where practical and as metadata under:

```text
IAC/CloudFormation/environments/dev-local/generated/assumptions.yaml
```

Covered assumptions include AMI parameterization, RDS password placeholder, NAT Gateway public subnet placement, NAT EIP assumption, local route preservation, subnet-target route preservation, security rule splitting, and blank embedded RDS config IDs.

## ALB Second Public Subnet Assumption

The Atlas demo data contains one public subnet, while an Application Load Balancer requires at least two subnet references. The generated CloudFormation template includes a deterministic assumed second public subnet for template validity and records that assumption in metadata.

## NoEcho Password Placeholder Strategy

`RdsMasterPassword` uses a CloudFormation `NoEcho` parameter. The generated parameter file uses a placeholder only. Do not place a real password in the generated demo file.

## Unsupported And Preserved Payload Notes

Unsupported or preserve-only items are recorded under:

```text
IAC/CloudFormation/environments/dev-local/generated/unsupported-payloads.yaml
```

Known preserved cases include local VPC routes, routes with `targetSubnetId`, and blank embedded RDS config IDs.

## Limitations

- MVP renderer output.
- Demo topology focused.
- Not production hardened.
- No deployment has been performed.
- No live AWS validation has been performed.
- Secrets Manager or SSM dynamic reference integration is deferred.

## Forbidden AWS Commands

Do not run:

```powershell
aws cloudformation deploy
aws cloudformation package
aws cloudformation validate-template
aws cloudformation create-stack
aws cloudformation update-stack
aws cloudformation delete-stack
aws cloudformation create-change-set
aws cloudformation execute-change-set
```

## Safe Review Steps

1. Review `template.yaml`.
2. Review `parameters.dev-local.json` for placeholders only.
3. Review generated assumptions, unsupported payloads, and provenance metadata.
4. Run only `cfn-lint template.yaml` for MVP validation.
5. Do not deploy without a separate approved deployment review.

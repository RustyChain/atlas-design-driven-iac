# Atlas CloudFormation MVP

Generated CloudFormation YAML for the Atlas default demo cloud data.

This folder is generated output. Do not place real secrets in generated parameter files.

Validation for this phase is structural only through `cfn-lint template.yaml`. AWS deployment validation, stack creation, stack updates, stack deletion, and change set execution are intentionally out of scope.

`RdsMasterPassword` is intentionally modeled as a `NoEcho` parameter for the MVP. The generated parameter file contains only a placeholder value and no real secret. Production secret integration through Secrets Manager or SSM dynamic references is deferred to a later hardening action.

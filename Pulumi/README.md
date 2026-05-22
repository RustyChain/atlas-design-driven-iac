# Atlas Pulumi TypeScript Output

## Purpose

This folder contains generated Pulumi TypeScript MVP renderer output from Atlas default demo cloud data.

## Folder Structure

```text
IAC/Pulumi/
└── environments/
    └── dev-local/
        ├── Pulumi.yaml
        ├── Pulumi.dev-local.yaml
        ├── package.json
        ├── tsconfig.json
        ├── index.ts
        ├── config.ts
        ├── naming.ts
        ├── tags.ts
        ├── assumptions.ts
        ├── unsupportedPayloads.ts
        ├── provenance.ts
        └── resources/
```

## Local Backend Expectation

Generated demo validation uses a local filesystem Pulumi backend:

```powershell
pulumi login file://./.pulumi-local
```

Do not use Pulumi Cloud or `PULUMI_ACCESS_TOKEN` for this generated demo validation flow unless a future task explicitly changes the validation approach.

## Stack And Config Notes

The intended stack is `dev-local`. The local backend may create `.pulumi-local/` and stack metadata. The RDS password is configured as a Pulumi secret placeholder for validation, not as a real password.

## npm And Build Notes

The generated project uses TypeScript. Validation includes:

```powershell
npm install
npm run build
```

`node_modules/` is a local dependency install artifact and should normally be removed before publishing generated examples.

## Validation Strategy And Commands

Safe validation command family:

```powershell
pulumi version
npm install
npm run build
pulumi login file://./.pulumi-local
pulumi stack select dev-local --create
pulumi preview --diff
```

`pulumi preview --diff` remains non-deployment, but it may require AWS credentials to evaluate provider resources. Do not write credentials into generated files.

## Secret And Config Policy

No real secrets are generated. Use Pulumi secret config for secret-like values:

```powershell
pulumi config set --secret rdsMasterPassword PLACEHOLDER
```

Use only placeholders for demo validation. Real secrets must be supplied by secure local or CI mechanisms.

## Limitations

- MVP renderer output.
- Demo topology focused.
- Not production hardened.
- Preview is blocked unless AWS credentials are available through the user's normal secure environment.
- npm dependency audit hardening is outside this generated output action.

## Forbidden Commands

Do not run:

```powershell
pulumi up
pulumi destroy
pulumi refresh
pulumi import
pulumi stack rm
```

## Safe Review Steps

1. Review `index.ts`, `resources/`, and metadata files.
2. Review `Pulumi.dev-local.yaml` for placeholder-only config.
3. Build TypeScript before preview.
4. Use local backend for demo validation.
5. Remove `node_modules/` and `.pulumi-local/` before public upload unless intentionally retained.

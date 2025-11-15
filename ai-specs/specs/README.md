# Specs folder

This folder contains the core specifications used by the AI standards repository.

Key files:
- `api-spec.yml` — OpenAPI 3.0 description for the recruitment API. Use an OpenAPI linter to validate changes.
- `base-standards.mdc`, `backend-standards.mdc`, `frontend-standards.mdc`, `documentation-standards.mdc` — core development rules.

How to validate the OpenAPI spec locally:

1. Install the Redocly OpenAPI CLI (requires Node.js):

```powershell
npm install -g @redocly/openapi-cli
openapi lint api-spec.yml
```

2. If you prefer the `swagger-cli` validator:

```powershell
npm install -g @apidevtools/swagger-cli
swagger-cli validate api-spec.yml
```

If you change the API, update the version field in the `info` section and add a short note in `CHANGES` or `ai-specs/changes/`.

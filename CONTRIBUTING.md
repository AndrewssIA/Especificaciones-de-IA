# Contributing

Thanks for your interest in contributing to this repository. This document explains the basic steps and checks to follow before opening a pull request.

1. Fork the repository and create a feature branch from `main`.
2. Make small, focused changes with clear commit messages.
3. Validate the OpenAPI spec and lint markdown locally (see below).
4. Push your branch and open a PR. Describe the change and link any related issues.

Local checks (recommended):

- Validate OpenAPI (requires Node.js):
  - npm install -g @redocly/openapi-cli
  - openapi lint ai-specs/specs/api-spec.yml

- Lint markdown files:
  - npm install -g markdownlint-cli
  - markdownlint "**/*.md"

If your change affects `ai-specs/specs/api-spec.yml`, please ensure the spec passes `openapi lint` and add tests or examples where appropriate.

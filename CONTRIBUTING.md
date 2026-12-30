# Contributing — OSLC PROMCODE Server

Contributions are welcome. Modelling, development, generation, and testing use the
tagged Lyo release channel: this repository sets a tagged Lyo version via `version.lyo`
in `promcode-lyo-server/pom.xml` and `lyoVersion` in
`promcode-lyo-server-model/toolchainModel.xml`. Keep both in sync when the Lyo
version changes.

For testing against unreleased Lyo changes, the manual "Acceptance test (Lyo HEAD)"
workflow (`.github/workflows/maven-acceptance-manual.yml`) is the optional fallback.
It runs on `workflow_dispatch`, builds the selected Lyo branch from source, and
overrides `version.lyo` with the detected Lyo version (for example a SNAPSHOT) for
the project build. It is not the default development channel.

## Modelling changes

This server is generated from a Lyo Designer model (`promcode-lyo-server-model`).
Prefer making model changes in Lyo Designer to preserve traceability between the
model and the generated code.

## Before you submit

- `mvn test` should build the module (it has no automated tests yet).
- Keep `DEVELOPMENT.md` and `AGENTS.md` in sync when the build/test setup changes.
- Keep CI configuration and `DEVELOPMENT.md` in sync for any significant changes.

## Updating docs

- User-facing docs should go to the README.md
- Dev-facing docs (useful for both devs and agents) should go to the DEVELOPMENT.md
- Universal contribution docs go here (CONTRIBUTING.md)
- Agent-specific docs go to AGENTS.md

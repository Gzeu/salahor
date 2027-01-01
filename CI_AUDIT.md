# CI audit — salahor

Last detected failure: Lint: pnpm cache is not found · Auto-fix lint errors: pnpm cache is not found

## Verification checklist
- `permissions: contents: read` in workflow
- `cache:` only when a lockfile is committed (npm / pnpm / yarn / pip / Cargo.lock)
- Build and test commands match the detected stack (HTML)
- No secrets in env; no dependency upgrade before CI is green

## Local reproduction
```
# TODO: scrie aici comenzile reale de rulare pentru acest proiect
```

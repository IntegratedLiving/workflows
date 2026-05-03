# IntegratedLiving — Reusable GitHub Actions Workflows

Reusable GitHub Actions workflows used across AWA / IntegratedLiving repos.

Public so private consumer repos on free GitHub plans can call them.

## Available Workflows

### `semgrep-l3-nextjs.yml` — Semgrep SAST L3 Gate (Next.js / TypeScript)

Static analysis gate that blocks on CRITICAL/HIGH findings. Posts PR comments on failure. Uploads SARIF to the GitHub Security tab when GHAS is available (otherwise non-blocking).

**Caller repo workflow** (`.github/workflows/semgrep.yml`):

```yaml
name: Semgrep SAST (L3 Gate)

on:
  push:
    branches: [main, master]
  pull_request:
    branches: [main, master]
  schedule:
    - cron: '0 6 * * 1'

permissions:
  contents: read
  security-events: write
  pull-requests: write

jobs:
  semgrep:
    uses: IntegratedLiving/workflows/.github/workflows/semgrep-l3-nextjs.yml@v1
```

Optional inputs:
- `semgrep-timeout` (default `"300"`)
- `sarif-category` (default `"semgrep-typescript"`)

Optional secret:
- `SEMGREP_APP_TOKEN` — set if the caller has a Semgrep Cloud account.

## Versioning

Tagged releases: pin consumers to a major-version tag (e.g. `@v1`) so this repo can release minor / patch updates without breaking callers.

| Tag | Notes |
|-----|-------|
| `v1` | Initial reusable Semgrep L3 gate. SARIF upload is non-blocking (works on private repos without GHAS). |

While iterating, callers may pin to `@main` — switch to a tag once the workflow stabilises.

## Adding a New Workflow

1. Drop the workflow into `.github/workflows/<name>.yml` with `on: workflow_call:`.
2. Document inputs/secrets in the README.
3. Tag a version.
4. Add a usage snippet to `P:\projects\infrastructure\claude-code-framework\rollouts\` for AWA-internal references.

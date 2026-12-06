# workflows

Shared reusable GitHub Actions workflows for the tyutyutyu repositories.

## The `verify` shared workflow

`.github/workflows/verify.yml` detects the toolchain of the calling repository
from its files and runs the repository's `task dev:verify`. There are no
switches and no per-repository settings (convention over configuration).

### What the shared workflow provides

- Trigger: `workflow_call` only. One job, `verify` (the check is named
  `verify / verify` in the caller).
- One optional input, `working-directory` (string, default `.`). Only this
  repository's self-test uses it; callers do not set it. Toolchain files are
  looked up in that directory and `task dev:verify` runs there.
- Runner by visibility of the calling repository: `self-hosted` for private
  repositories, `ubuntu-latest` for public ones (a public repository never runs
  on a self-hosted runner).
- The job is skipped on pull requests opened from a `docs/` branch; a skipped
  job satisfies the required check.
- `timeout-minutes: 30`, and a job-level `concurrency` group
  `verify-<pull request number or run id>` that cancels superseded pull request
  runs only.
- `permissions: contents: read`; no secrets are used.
- Checkout with `persist-credentials: false` and `fetch-depth: 0`, so
  `dev:verify` may run checks that read the history (for example gitleaks).
- On failure, `reports/` (if it exists) is uploaded as an artifact kept for 14
  days.
- Every action is pinned to a full commit SHA with the release tag in a comment.

### Toolchain detection

Several rows can match at once (mixed repository); every matching toolchain is
installed.

| File | Installed |
| --- | --- |
| `.python-version` or `uv.lock` | uv (`astral-sh/setup-uv`, cached); uv installs Python |
| `.nvmrc` | Node.js from `.nvmrc` (`actions/setup-node`) |
| `.nvmrc` and `pnpm-lock.yaml` | pnpm first (`pnpm/action-setup`, version from `packageManager` in `package.json`), Node.js with the pnpm cache |
| `.java-version` | JDK, Temurin, from `.java-version` (`actions/setup-java`) |
| `.java-version` and `gradlew` | then Gradle (`gradle/actions/setup-gradle`, read-only cache on pull requests) |
| `go.mod` | Go from `go.mod` (`actions/setup-go`, cached) |
| `AndroidManifest.xml` anywhere | Android SDK command-line tools and accepted licences (`android-actions/setup-android`), before Gradle |
| always | go-task (`go-task/setup-task`), then `task dev:verify` |

### What a repository must provide (the contract)

- A `Taskfile.yml` with a `dev:verify` target that installs its own
  dependencies, does not modify files, and stops at the first failure.
- The version files of its toolchain from the table above.
- Everything repository-specific belongs in `dev:verify`, including the
  installation of any tool the workflow does not install.
- Tools expected on the runner image (Docker, system packages) are not the
  workflow's job.

### The caller file

Every repository carries this file as `.github/workflows/verify.yml`
(delivered by github-manager):

```yaml
---
name: verify

on:
  pull_request:

jobs:
  verify:
    uses: tyutyutyu/workflows/.github/workflows/verify.yml@v1
```

## Self-test

`.github/workflows/self-test.yml` calls the shared workflow from the same
checkout (`uses: ./.github/workflows/verify.yml`), so a pull request tries its
own version. Its `verify` job fails unless that call succeeded and is the
required check of this repository.

## Development

```bash
task                # list business tasks
task dev:verify     # run every quality gate
```

Tasks are tracked with [Backlog.md](https://github.com/MrLesk/Backlog.md) in `.backlog/`.

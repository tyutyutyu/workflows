# workflows

Shared reusable GitHub Actions workflows for the tyutyutyu repositories.

## The `verify` shared workflow

`.github/workflows/verify.yml` detects the toolchain of the calling repository
from its files and runs the repository's `task dev:verify`. There are no
switches and no per-repository settings (convention over configuration).

### What the shared workflow provides

- Trigger: `workflow_call` only. One job, `verify` (the check is named
  `verify / verify` in the caller).
- Two optional inputs, used only by this repository's self-test; callers do not
  set them. `working-directory` (string, default `.`): toolchain files are
  looked up in that directory and `task dev:verify` runs there.
  `expect-failure` (boolean, default `false`): when `true`, the job succeeds
  only if `task dev:verify` fails, and fails if it passes.
- Runner by visibility of the calling repository: `self-hosted` for private
  repositories, `ubuntu-latest` for public ones (a public repository never runs
  on a self-hosted runner).
- The job is skipped on pull requests opened from a `docs/` branch; a skipped
  job satisfies the required check.
- `timeout-minutes: 30`, and a job-level `concurrency` group
  `verify-<working directory>-<pull request number or run id>` that cancels
  superseded pull request runs only. The working directory keeps the several
  calls of the self-test apart.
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
own version. It runs on pull requests and on pushes to `main`. Besides the
repository itself (`call`), it calls the shared workflow once per sample
project under `fixtures/` with `working-directory: fixtures/<name>`. Each
sample project is as small as possible: the version files, a `Taskfile.yml`
whose `dev:verify` checks that the expected tool is available in the version
read from the version file, and just enough project files to try the toolchain.
Lock files are generated with the real tool. Because detection looks for
`AndroidManifest.xml` anywhere, the repository's own call (`call`) also sets up
the Android SDK, due to the manifest of `fixtures/gradle-android/`; this only
costs run time.

| Sample project | Files | Detection rows exercised |
| --- | --- | --- |
| `fixtures/node-pnpm/` | `.nvmrc`, `package.json` (`packageManager`), `pnpm-lock.yaml` | pnpm, Node.js with the pnpm cache |
| `fixtures/gradle-android/` | `.java-version`, Gradle wrapper, `settings.gradle.kts`, `AndroidManifest.xml` | JDK, Gradle, Android SDK |
| `fixtures/go/` | `go.mod`, `main.go` | Go |
| `fixtures/mixed/` | `.python-version`, `pyproject.toml`, `uv.lock`, `.nvmrc` | uv and Node.js together (no pnpm) |
| `fixtures/failing/` | `Taskfile.yml` only | `dev:verify` stops with `exit 1` on purpose; called with `expect-failure: true` |

The `verify` job of the self-test is the required check of this repository. It
succeeds only if every call succeeded. The `failing` call passes
`expect-failure: true`, so it succeeds only when its `dev:verify` fails (and
fails if it unexpectedly passes). This proves that a failing `dev:verify` fails
the gate, without a red check on the pull request.

A new detection row needs a new sample project, and a change to a detection row
needs the matching sample project change. Python-only repositories need no
sample project: the repository's own call covers uv.

## Versioning and rollback

Callers use the moving `v1` tag, so a change to the shared workflow reaches
every repository without a new commit there. The `release` job of the self-test
moves `v1` to the commit of a push to `main` once the `verify` job of the
self-test is green. If that commit is no longer the tip of `main` (a newer push
landed while the run was going), the job ends successfully without touching the
tag and says so in its log.

To roll back a faulty change:

- Revert the change with a pull request. After the self-test is green on
  `main`, `v1` moves to the fixed tip by itself.
- In an emergency, move the tag back by hand:
  `git push --force origin <good-commit>:refs/tags/v1`. The next green run on
  `main` moves `v1` forward again, so the faulty change must be reverted as well.

A change that is not compatible with the callers needs a new major tag (`v2`).
Introducing it, and switching the callers to it, is a manual decision.

## Development

```bash
task                # list business tasks
task dev:verify     # run every quality gate
```

Tasks are tracked with [Backlog.md](https://github.com/MrLesk/Backlog.md) in `.backlog/`.

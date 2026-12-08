# AGENTS.md

## Project

`workflows`: Shared reusable GitHub Actions workflows for the tyutyutyu repositories.

## Toolchain

Python with uv (`pyproject.toml`, `uv.lock`, `.python-version`; not a packaged project). Dev dependencies: `actionlint-py` (workflow linter) and `yamllint`, configured in `.yamllint.yml`. Run everything through `task`.

## Commands

```bash
task                # list business tasks
task --list-all     # also list the dev:* development tasks
task workflows:lint # lint the workflows (actionlint and yamllint)
task dev:install    # uv sync --locked
task dev:verify     # run every quality gate; must exit 0
```

## Verification gate

`task dev:verify` is the single verification entry point. Run it before declaring any change done, and report its real exit status.

Whenever a change introduces a new check, test suite or test type, linter, formatter, static or code analysis, dependency or security scan, or build step, extend `dev:verify` in the same change:

1. Add a `dev:<check>` task to `.tasks/development.yml`, without `desc`.
2. Call it from the `verify` task in that file.
3. Run `task dev:verify` and confirm that the new check runs and passes.

Never leave a check that runs only manually or only in CI. `dev:verify` must not modify files and must stop at the first failing step.

## Taskfile layout

- `Taskfile.yml` is an index: includes and the silent `default` task only.
- `.tasks/development.yml` holds the `dev:*` tasks. They have no `desc`, so `task --list` hides them.
- `.tasks/business/<group>.yml` holds user-facing workflows, one file per business process group, each task with a `desc`. Name groups in the project's domain language.

## Conventions

- Project terms are defined in [GLOSSARY.md](GLOSSARY.md); use them with that meaning.
- Language: code, comments, README and agent files in English; Backlog tasks and decisions in Hungarian.
- Use Conventional Commit messages (`feat: ...`, `fix: ...`, `chore: ...`).
- Do not commit generated files, caches, local environment files, or secrets.
- Changing a detection row of `.github/workflows/verify.yml` requires changing the matching sample project under `fixtures/` in the same change; a new row needs a new sample project (see the README "Self-test" section).
- Move the `v1` tag by hand only with the rollback step in the README "Versioning and rollback" section; the `release` job of `self-test.yml` moves it otherwise.
- Do not weaken a quality gate (thresholds, broad ignores, disabled rules) to make `dev:verify` pass; fix the cause or ask.

<!-- BACKLOG.MD GUIDELINES START -->
<!-- backlog.md-instructions-version: 1.57.4 -->
<CRITICAL_INSTRUCTION>

## Backlog.md Workflow

This project uses Backlog.md for task and project management.

**At the beginning of each conversation in this project, run `backlog instructions overview` before answering or taking action. Re-read it only if you have not read it yet in the current conversation.**

Use the overview to decide whether to search, read, create, or update Backlog tasks.

Before task lifecycle actions, read the matching detailed guide:
- `backlog instructions task-creation` before creating or splitting tasks
- `backlog instructions task-execution` before planning, changing status or assignee, adding a plan or implementation notes, or implementing task work
- `backlog instructions task-finalization` before checking acceptance criteria, writing final summaries, or moving tasks to terminal statuses

Use `backlog <command> --help` before running unfamiliar commands. Help shows options, fields, and examples.

Do not edit Backlog task, draft, document, decision, or milestone markdown files directly. Use the `backlog` CLI so metadata, relationships, and history stay consistent.

</CRITICAL_INSTRUCTION>
<!-- BACKLOG.MD GUIDELINES END -->

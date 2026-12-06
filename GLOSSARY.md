# Glossary

Project terms, one meaning each. Backlog tasks and decisions are written in Hungarian; the Hungarian term used there is given with every entry.

**Shared workflow**:
A reusable workflow in this repository that other repositories call instead of keeping their own copy. It detects the toolchain from the calling repository's files and runs that repository's `task dev:verify`.
_Hungarian_: közös workflow
_Avoid_: template, central workflow, common workflow

**Caller**:
The workflow file every repository carries (`.github/workflows/verify.yml`), identical everywhere, whose only job calls the shared workflow at the moving `v1` tag. github-manager delivers it and keeps it identical.
_Hungarian_: hívó
_Avoid_: wrapper, stub, proxy workflow

**Contract**:
What a repository must provide so that the shared workflow can verify it: the version files that identify its toolchain and a `task dev:verify` target that runs every check of the repository. Everything specific to one repository lives behind that target.
_Hungarian_: szerződés
_Avoid_: interface, requirements, API

**Exception repository**:
A repository that keeps its own verify workflow and does not receive the caller. The exceptions are listed in one place: the `exclude` list of the `verify-workflow` rule in github-manager.
_Hungarian_: kivétel-repó
_Avoid_: opt-out, special case, excluded repository

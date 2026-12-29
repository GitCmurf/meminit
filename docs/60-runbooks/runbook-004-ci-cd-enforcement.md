---
document_id: MEMINIT-RUNBOOK-004
type: RUNBOOK
docops_version: 2.0
last_updated: 2026-12-29
status: Draft
title: CI/CD Enforcement for Meminit Compliance
owner: GitCmurf
version: 0.5
---

# Runbook: CI/CD Enforcement for Meminit Compliance

## Goal

Block merges when governed documentation is non-compliant, using `meminit check` as a CI gate.

## Non-goals

- Running `meminit fix` in CI (CI should not mutate repositories).
- Enforcing compliance for explicitly excluded WIP docs (e.g., `WIP-*`).

## Preconditions

- Repository has `docops.config.yaml` (or accepts defaults) and a valid metadata schema file at `schema_path`.
- The CI environment can install Python dependencies (network access typical for hosted CI).

## Recommended GitHub Actions workflow (enforcement gate)

In `.github/workflows/ci.yml`, set up Python 3.12 and choose the installation for your checkout.

- **Adopting repositories**, including docs-only projects, can install the CLI with `pipx install git+https://github.com/GitCmurf/meminit.git@main`. To pin only the CLI source revision, replace `main` with a reviewed commit SHA. Pipx still resolves runtime dependencies at install time. Ensure the pipx bin directory is on PATH. No project lockfile is needed.
- **Meminit's own repository** uses `uv venv` followed by `uv sync --locked --extra dev` with the checked-in `pyproject.toml` and `uv.lock`. Its Python job runs `uv run --locked --extra dev pre-commit run --all-files`. The lock pins pre-commit, virtualenv and filelock. Isolated hook versions come from `.pre-commit-config.yaml`. Use `uv run --locked --extra dev` before the CLI commands below in this checkout.

For both setups:

- Run:
  - `meminit doctor --root .` (preflight; fails on repo-level errors)
  - `meminit check --root .` (enforcement; fails on any violations; scans all configured namespaces if `namespaces` is set)
- Set explicit minimal permissions:
  - `permissions: read-all` at workflow level

## Pre-commit enforcement (local)

Use `meminit install-precommit` to add a local pre-commit hook that runs `meminit check`.

What it does:

- Creates or updates `.pre-commit-config.yaml`.
- Adds a **local** hook that runs `meminit check --root .`.
- Limits hook triggering to files under the configured docs root.

Command:

```bash
meminit install-precommit --root .
```

Notes:

- If you already have a `.pre-commit-config.yaml`, the installer appends a local hook.
- If the file is invalid YAML, the installer will refuse to modify it.

## Index + resolution helpers (local)

These commands build and use the DocOps index artifact to resolve IDs and paths.

Commands:

```bash
meminit index --root . --format md
meminit resolve MEMINIT-ADR-001 --root .
meminit identify docs/45-adr/adr-001-example.md --root .
meminit link MEMINIT-ADR-001 --root .
```

Notes:

- `meminit index` writes the index to `index_path` (default: `docs/01-indices/meminit.index.json`).
- `resolve` and `identify` require the index to exist; run `meminit index` first.
  - For orchestration, `meminit index --format json` includes `output_schema_version`.

### Trigger policy (recommended)

- Default to PR-only enforcement (avoid duplicate runs and unexpected compute cost).
- Add a `push` trigger for `main` only if your workflow includes direct pushes or automation that bypasses PRs.

## Release workflow setup

The `.github/workflows/release.yml` workflow is triggered on version tags (`v*`) and supports manual dispatch.
Manual dispatch requires an explicit `tag_name` input so GitHub Releases are created against the intended release tag.
The build job also checks out that requested tag during manual dispatch, so the artifacts are built from the same revision that will be released.

### GitHub environment setup

Before the release workflow can publish to PyPI:

1. **Configure TestPyPI environment** (for dry-run testing):

   - Go to repository Settings > Environments > New environment
   - Name: `testpypi`
   - No protection rules needed (dry-run only)

2. **Configure production PyPI environment** (for actual releases):

   - Go to repository Settings > Environments > New environment
   - Name: `release`
   - Add required reviewers (at least one)
   - Environment URL: `https://pypi.org/project/meminit/`

3. **Enable OIDC trusted publishing in PyPI**:

   - Log in to PyPI (https://pypi.org)
   - Go to Account settings > Publishing
   - Add a new publisher:
     - PyPI Project Name: `meminit`
     - Owner: `GitCmurf` (or your PyPI username)
     - Repository: `GitCmurf/meminit`
     - Workflow name: `release.yml`
     - Environment: `release`
   - The workflow uses `id-token: write` permission for OIDC auth
   - The TestPyPI rehearsal uses `uv publish --publish-url https://test.pypi.org/legacy/ --check-url https://test.pypi.org/simple/ dist/*` so the upload path matches TestPyPI's legacy endpoint while still checking for duplicate artifacts.

4. **Optional: Gitleaks license** (for enhanced secret detection):
   - Get a license from https://github.com/gitleaks/gitleaks
   - Add to repository Settings > Secrets and variables > Actions > New repository secret
   - Name: `GITLEAKS_LICENSE`
   - Value: your license key

### Release process

1. Update CHANGELOG.md and create release notes in `docs/70-devex/devex-001-release-notes.md`
2. Update version in `pyproject.toml`
3. Commit changes: `git commit -m "chore: bump version to vX.Y.Z"`
4. Tag release: `git tag vX.Y.Z`
5. Push tag: `git push origin vX.Y.Z`
6. Monitor the release workflow:
   - Build-and-verify: Runs gitleaks scan, verifies release notes, builds and tests the installed wheel from a clean temporary directory so the checkout's `src/` tree cannot shadow the released artifact
   - Dry-run-publish: Publishes to TestPyPI (testpypi environment)
   - GitHub-release: Creates a draft GitHub release with artifacts and marks alpha/beta/rc-style tags as prereleases automatically
   - Production-publish: Requires environment approval, publishes to PyPI

For manual workflow runs, pass the same tag in the `tag_name` input before starting the workflow.

### Testing a release without publishing

For testing the release workflow without actual PyPI publishing:

1. Create a test tag: `git tag v0.0.0-test`
2. Push tag: `git push origin v0.0.0-test`
3. The workflow will run through TestPyPI publishing
4. Delete test tag after: `git tag -d v0.0.0-test && git push origin :refs/tags/v0.0.0-test`

## Existing AGENTS.md merge guidance (brownfield)

If your repo already has an `AGENTS.md`, avoid replacing it. Merge by **adding** a Meminit section:

1. Keep existing repo-specific guidance intact.
2. Add a "Meminit DocOps" subsection that links to:
   - `docops.config.yaml` (config)
   - `docs/00-governance/metadata.schema.json` (schema)
   - Local commands: `meminit doctor`, `meminit check`, `meminit fix --dry-run`
3. If there are conflicts between local rules and Meminit rules, document the precedence and update `docops.config.yaml` so Meminit matches reality.

Minimal merge snippet (example):

```md
## Meminit DocOps

- Follow `docops.config.yaml` for docs layout and schema.
- Before PR: run `meminit doctor --root .` and `meminit check --root .`.
- Use `meminit fix --root . --dry-run` to preview safe auto-fixes.
```

## Branch protection (GitHub)

Configure branch protection rules for `main`:

- Require status checks to pass before merging.
- Select the CI job(s) that run enforcement.

### Step-by-step (GitHub UI)

1. Repo → **Settings** → **Branches**.
2. Under **Branch protection rules**, click **Add rule**.
3. **Branch name pattern**: `main`.
4. Enable **Require a pull request before merging**.
5. Enable **Require status checks to pass before merging**.
6. In the checklist of status checks, select:
   - `docops` (runs `meminit doctor` and `meminit check`)
   - `python` (lint + tests)
7. Save.

Notes:

- The selectable check names come from the workflow job `name:` fields (in `.github/workflows/ci.yml`).
- If the check names don't show up yet, trigger a PR/push once so GitHub learns the available checks.

## Fork PR policy (security-first)

- Use the `pull_request` event (not `pull_request_target`) for enforcement jobs.
- Do not expose secrets to forked PRs.
- Keep token permissions minimal (read-only is enough for `meminit` and tests).
- If a privileged job is ever needed (e.g., release publish), run it only on trusted branches or manual approval.

## Local developer workflow

When CI fails:

1. Run `meminit doctor --root .` to confirm the repo is configured correctly.
2. Run `meminit check --root .` to list violations.
3. Optionally run `meminit fix --root . --dry-run` to preview safe auto-fixes.

## Brownfield adoption checklist (existing repo)

1. Add `meminit` to the toolchain (package install and/or CI install step).
2. Add/adjust `docops.config.yaml` to match existing `docs/` layout (especially `docs_root`, `schema_path`, and any type directory mappings).
3. Run `meminit scan --root .` to get a migration plan and suggested `type_directories` overrides.
4. Decide how to handle temporary documents:
   - Default behavior excludes `WIP-` prefixed docs under `docs/` via `excluded_filename_prefixes`.
   - Add additional prefixes via `excluded_filename_prefixes` if needed.
5. Introduce CI enforcement only after a baseline clean-up (or after intentionally excluding legacy docs until they're migrated).

## Operator Workflow: State Management and Validation

This section explains how `project-state.yaml`, `meminit state`, `meminit doctor`, and generated indices work together.

### What is project-state.yaml?

`project-state.yaml` is a centralized, mutable file (default location: `docs/01-indices/project-state.yaml`) that tracks implementation state for governed documents. It is distinct from governed documents themselves because:

- It is **mutable** (can change without creating new commits per document)
- It is **excluded from governance checks** (`meminit check` ignores it)
- It supports project management workflows (tracking progress across the doc lifecycle)

### Key Relationships

#### 1. meminit new and meminit fix can regenerate project-state.yaml

When creating new documents or fixing existing ones, meminit can automatically add entries to `project-state.yaml`:

```bash
meminit new ADR "Decision title" --root . --init-state "In Progress"
meminit fix --root . --no-dry-run
```

If `project-state.yaml` doesn't exist, `meminit new` with `--init-state` will create it. The file is sorted alphabetically by document ID after each mutation.

#### 2. meminit doctor validates project-state.yaml

The `doctor` command performs preflight validation including:

- Checking if `project-state.yaml` is valid YAML
- Validating the schema of `project-state.yaml` entries
- Warning if entries reference documents that don't exist
- Warning if entries have stale timestamps (>30 days old by default)

```bash
meminit doctor --root .
```

#### 3. meminit check excludes project-state.yaml

By design, `project-state.yaml` is excluded from governance validation:

- It is not validated as a governed document
- It does not need frontmatter
- Its format is validated by `doctor`, not `check`

```bash
meminit check --root .  # Does NOT check project-state.yaml
```

#### 4. Generated indices depend on project-state.yaml

The `meminit index` command merges governed document metadata with `project-state.yaml` to produce a complete view:

```bash
meminit index --root . --format md   # Markdown table with impl_state columns
meminit index --root . --format json # JSON with impl_state merged
```

Index output includes:

- From governed docs: `document_id`, `title`, `type`, `status`, `owner`
- From `project-state.yaml`: `impl_state`, `notes`, `updated`, `updated_by`

If `project-state.yaml` is missing, the index still works but omits implementation columns.

### State Management Commands

```bash
# Set or update implementation state for a document
meminit state set MEMINIT-ADR-001 --impl-state "In Progress" --notes "Waiting on team"

# Get current state for a document
meminit state get MEMINIT-ADR-001

# List all tracked documents and their states
meminit state list

# Remove a document from tracking (keeps the doc, removes from state file)
meminit state remove MEMINIT-ADR-001
```

### Recommended Workflow

1. **Initial setup**: Run `meminit doctor` to validate the repo is ready
2. **Track progress**: Use `meminit state set` as documents move through implementation
3. **Validate**: Run `meminit doctor` before commits to catch state file issues
4. **Generate indices**: Run `meminit index` to produce project status dashboards
5. **CI enforcement**: `meminit check` runs without touching the mutable state file

## Version History

| Version | Date       | Author | Change                                                                                               |
| ------- | ---------- | ------ | ---------------------------------------------------------------------------------------------------- |
| 0.5     | 2026-12-29 | Codex  | Distinguished standalone CLI setup from Meminit's locked development environment and isolated hooks. |

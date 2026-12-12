# Git Workflow & Branching Strategy

This repository (`https://github.com/vimal2512/interior-design-platform.git`) follows the **Gitflow** branching model combined with **Conventional Commits** and Pull Request quality gates.

---

## 1. Branch Structure

| Branch | Purpose | Branched From | Merged Into | Lifetime |
| :--- | :--- | :--- | :--- | :--- |
| `main` | Production-ready, tagged releases | — | — | Permanent |
| `develop` | Integration branch for upcoming release | `main` | `main` (via `release/*`) | Permanent |
| `feature/*` | New features, phase deliverables, refactors | `develop` | `develop` | Temporary |
| `release/*` | Release prep, version bumps, final bugfixes | `develop` | `main` and `develop` | Temporary |
| `hotfix/*` | Urgent fixes for production issues | `main` | `main` and `develop` | Temporary |

### Naming Conventions

- **Features / Phases**: `feature/<short-kebab-description>` (e.g., `feature/phase-0-nestjs-init`, `feature/material-catalog-api`)
- **Bugfix on develop**: `fix/<short-kebab-description>` or `feature/<issue-id>-<description>`
- **Releases**: `release/v<major>.<minor>.<patch>` (e.g., `release/v0.1.0`)
- **Hotfixes**: `hotfix/<short-kebab-description>` (e.g., `hotfix/estimation-rounding-error`)

---

## 2. Standard Development Lifecycle

1. **Start from an up-to-date `develop` branch:**
   ```bash
   git checkout develop
   git pull origin develop
   git checkout -b feature/my-feature
   ```
2. **Commit changes using Conventional Commits** (see Section 3).
3. **Push and open a Pull Request** targeting `develop` using `.github/pull_request_template.md`.
4. **Code review & CI checks** must pass before merging (prefer **Squash and Merge** or **Rebase and Merge** on feature PRs to keep `develop` history clean).
5. **Delete the feature branch** after merge.

### Release & Hotfix Flows

- **Release:** Branch `release/vX.Y.Z` from `develop`, validate/test, merge into `main` (create annotated tag `vX.Y.Z`), and back-merge into `develop`.
- **Hotfix:** Branch `hotfix/<name>` from `main`, apply fix, merge into `main` (tag patch version), and back-merge into `develop`.

---

## 3. Conventional Commits Standard

All commit messages should follow the [Conventional Commits](https://www.conventionalcommits.org/) specification:

```text
<type>(<optional scope>): <short imperative summary>

[optional body]

[optional footer(s)]
```

### Allowed Types

- `feat`: A new feature or capability
- `fix`: A bug fix
- `docs`: Documentation-only changes
- `style`: Formatting, whitespace, or lint style changes (no logic change)
- `refactor`: Code restructuring without behavior change
- `perf`: Performance improvement
- `test`: Adding or updating unit/integration/e2e tests
- `build`: Build system or external dependency changes
- `ci`: CI/CD workflow or template changes
- `chore`: Maintenance tasks (e.g., repo setup, config, tooling)

### Examples

- `chore: initialize monorepo structure and gitflow docs`
- `feat(backend): initialize NestJS Phase 0 baseline`
- `fix(estimation): handle zero-area surface calculation`
- `docs(git): document branch protection rules`

---

## 4. Pull Request Rules

Before opening or approving a PR:

1. **Scope:** Keep PRs focused on a single feature, bugfix, or phase milestone.
2. **Checks:** Build, lint, unit tests, and e2e tests must pass locally (and in CI once configured).
3. **No Secrets:** Never commit `.env` files, API keys, credentials, or local database dumps.
4. **Template:** Complete all sections of the PR template, including testing evidence.
5. **Review:** At least 1 approving review is required before merging into `develop` or `main`.

---

## 5. Recommended GitHub Branch Protection Settings

Once pushed to GitHub, configure Branch Protection Rules (or Rulesets) under **Settings → Branches** for both `main` and `develop`:

### Protect `main`
- **Require a pull request before merging:** Enabled
  - **Require approvals:** `1` (or `2` for larger teams)
  - **Dismiss stale pull request approvals when new commits are pushed:** Enabled
- **Require status checks to pass before merging:** Enabled (require build, lint, test checks once CI is active)
- **Require branches to be up to date before merging:** Enabled
- **Require conversation resolution before merging:** Enabled
- **Require linear history:** Recommended (if using squash/rebase merges) or standard merge commits for `release/*` → `main`
- **Do not allow bypassing the above settings:** Enabled
- **Restrict force pushes & deletions:** Enabled (block force push and branch deletion)

### Protect `develop`
- **Require a pull request before merging:** Enabled
  - **Require approvals:** `1`
  - **Dismiss stale pull request approvals when new commits are pushed:** Enabled
- **Require status checks to pass before merging:** Enabled
- **Require conversation resolution before merging:** Enabled
- **Restrict force pushes & deletions:** Enabled

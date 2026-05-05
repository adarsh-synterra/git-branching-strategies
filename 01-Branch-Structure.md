---
title: Branch Structure
tags: [git, branching, protection-rules]
created: 2026-05-03
---

# Branch Structure

Related: [[00-Overview]] | [[02-Feature-Workflow]] | [[05-Naming-Conventions]]

---

## 1. Permanent Branches

There are exactly **four permanent branches**. They are never deleted. All other branches are short-lived and must be deleted after merge.

| Branch | Maps To | Description |
|--------|---------|-------------|
| `main` | Production | The single source of truth. Always reflects what is live in production. Protected with the strictest rules. |
| `uat` | UAT | Reflects the state currently under stakeholder review. Code here has passed QA on Beta. |
| `beta` | Beta | Reflects the state currently under QA testing. Code here is feature-complete from the team's perspective. |
| `alpha` | Alpha | The shared developer integration environment. Backend deploys here first so frontend can consume APIs immediately. |

> **Ownership model.** Each permanent branch is "owned" by the role responsible for approving merges into it.

| Branch | Owner / Required Reviewer Role |
|--------|---------------------------------|
| `main` | Engineering Lead + Product Owner |
| `uat` | Engineering Lead |
| `beta` | QA Lead (or senior developer acting as QA gate) |
| `alpha` | Any other developer on the team (peer review) |

---

## 2. Short-Lived Branch Types

| Prefix | Example | Purpose | Cut From | Merges Into |
|--------|---------|---------|----------|-------------|
| `feature/` | `feature/PROJ-42-user-auth` | New feature or story | `main` | `alpha` first, then promoted |
| `fix/` | `fix/PROJ-99-login-null-ptr` | Non-urgent bug fix | `main` | Same path as feature |
| `hotfix/` | `hotfix/PROJ-101-payment-crash` | Urgent production bug | `main` | `main` directly (then back-merged) |
| `release/` | `release/1.4.0` | Release stabilisation branch | `main` | `main` and back-merged to all envs |
| `chore/` | `chore/update-dependencies` | Dependencies, CI, non-functional changes | `main` | `alpha` first, then promoted |
| `refactor/` | `refactor/PROJ-55-extract-auth` | Code refactoring, no functional change | `main` | `alpha` first, then promoted |
| `experiment/` | `experiment/PROJ-60-graphql-spike` | Spike / proof-of-concept, may never merge | `main` | May not merge at all |

See [[05-Naming-Conventions]] for the full naming specification.

---

## 3. GitHub Branch Protection Rules

Apply these rules in **Settings → Branches → Branch protection rules** for each permanent branch.

### 3.1 `main` — Strictest

```
Require a pull request before merging
  ✓ Required approvals: 2
      - 1 from Engineering Lead
      - 1 from Product Owner (or designated stakeholder)
  ✓ Dismiss stale pull request approvals when new commits are pushed
  ✓ Require review from Code Owners (if CODEOWNERS file is present)

Require status checks to pass before merging
  ✓ Require branches to be up to date before merging
  Required checks (configure as GitHub Actions job names):
    - ci/build
    - ci/unit-tests
    - ci/integration-tests
    - ci/security-scan
    - ci/uat-smoke

Require conversation resolution before merging: ✓
Restrict who can push to matching branches: Engineering Leads only
Do not allow bypassing the above settings: ✓
Require linear history: ✓ (squash-merge only)
Include administrators: ✓
```

### 3.2 `uat`

```
Require a pull request before merging
  ✓ Required approvals: 1 (Engineering Lead)
  ✓ Dismiss stale approvals on new commits

Require status checks to pass before merging
  Required checks:
    - ci/build
    - ci/unit-tests
    - ci/integration-tests
    - ci/beta-smoke

Require conversation resolution before merging: ✓
Do not allow bypassing the above settings: ✓
```

### 3.3 `beta`

```
Require a pull request before merging
  ✓ Required approvals: 1 (QA Lead or designated senior developer)
  ✓ Dismiss stale approvals on new commits

Require status checks to pass before merging
  Required checks:
    - ci/build
    - ci/unit-tests
    - ci/alpha-smoke

Require conversation resolution before merging: ✓
```

### 3.4 `alpha`

```
Require a pull request before merging
  ✓ Required approvals: 1 (any other developer — peer review)

Require status checks to pass before merging
  Required checks:
    - ci/build
    - ci/unit-tests
    - ci/lint

Require conversation resolution before merging: ✓
```

---

## 4. CODEOWNERS Template

Place a `CODEOWNERS` file in `.github/` (monorepo) or the repo root to automate reviewer assignment.

```
# Default owner — all files
*                          @org/engineering-leads

# Monorepo: service-specific owners
/services/payments/        @org/payments-team
/services/auth/            @org/auth-team

# Infrastructure / CI
/.github/                  @org/devops-team
/terraform/                @org/devops-team
```

---

## 5. Merge Strategy per Branch

| Target Branch | Required Merge Strategy | Rationale |
|--------------|------------------------|-----------|
| `alpha` | Squash merge | Clean history; feature branch commits are noisy during development |
| `beta` | Squash merge | One squash commit per feature arriving in Beta |
| `uat` | Squash merge | Clean audit trail per feature |
| `main` | Squash merge | Production history is one-commit-per-feature; easy to revert |

> Do NOT use merge commits into permanent branches. Linear history on permanent branches is mandatory.

Feature branches themselves may use any commit style internally. Conventional Commits are encouraged but not enforced until the squash message is written at PR time.

---

## 6. GitHub Repository Settings

Configure these settings in **Settings → General** for every repo:

```
Pull Requests
  ✓ Allow squash merging
  ✗ Allow merge commits     (disable)
  ✗ Allow rebase merging    (disable)
  ✓ Automatically delete head branches

Default branch: main
```

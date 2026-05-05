---
title: Naming Conventions
tags: [git, naming, conventions, standards]
created: 2026-05-03
---

# Naming Conventions

Related: [[00-Overview]] | [[02-Feature-Workflow]] | [[03-Hotfix-Workflow]] | [[04-Release-Strategy]]

> This is the single authoritative reference for all naming rules. All other notes link here rather than duplicate the rules.

---

## 1. Branch Names

### Format

```
{type}/{TICKET-ID}-{short-description-in-kebab-case}
```

- **type** — one of the approved types listed below
- **TICKET-ID** — the project management ticket identifier (e.g., `PROJ-42`, `AUTH-7`, `INFRA-200`)
- **short-description** — 2–5 lowercase words, hyphen-separated, describing what the branch does

### Approved Branch Types

| Type | When to use |
|------|-------------|
| `feature/` | New user-facing feature or story |
| `fix/` | Bug fix that follows the normal promotion path |
| `hotfix/` | Urgent production fix that bypasses normal promotion |
| `release/` | Release stabilisation branch |
| `chore/` | Dependency updates, CI changes, config changes, documentation |
| `refactor/` | Code refactoring with no functional change |
| `experiment/` | Spike / proof-of-concept that may never be merged |

### Examples

```
feature/PROJ-42-user-authentication
feature/SHOP-18-product-search-filter
fix/PROJ-99-login-null-pointer
fix/SHOP-22-cart-price-rounding
hotfix/PROJ-101-payment-service-crash
hotfix/AUTH-5-token-expiry-bypass
release/1.4.0
release/2.0.0-beta
chore/update-spring-boot-3.3
chore/add-dependabot-config
refactor/PROJ-55-extract-auth-service
experiment/PROJ-60-graphql-spike
```

### Rules

1. All lowercase. No uppercase letters anywhere in the branch name.
2. Use hyphens (`-`) as separators. Never underscores or spaces.
3. Do not use slashes beyond the type prefix slash.
4. Keep the description part under 50 characters.
5. Always include the ticket ID. No ticket ID = no branch.

---

## 2. Commit Messages

Commits on feature branches follow [Conventional Commits](https://www.conventionalcommits.org/) format. Enforced at the squash commit level when merging to permanent branches.

### Format

```
{type}({scope}): {short imperative description}

[optional body]

[optional footer: Refs: PROJ-42]
```

### Conventional Commit Types

| Type | When to use |
|------|-------------|
| `feat` | New feature |
| `fix` | Bug fix |
| `chore` | Maintenance, dependency updates |
| `refactor` | Code refactoring |
| `test` | Adding or updating tests |
| `docs` | Documentation only |
| `ci` | CI/CD pipeline changes |
| `perf` | Performance improvements |
| `style` | Formatting, whitespace (no logic change) |
| `revert` | Reverting a previous commit |

### Examples

```
feat(auth): add JWT refresh token rotation
fix(cart): guard against null product id on checkout
chore(deps): upgrade Spring Boot to 3.3.1
refactor(payments): extract invoice builder to separate class
ci(github-actions): add security scan step to build workflow
```

---

## 3. PR Titles

PR titles become the squash commit message on the permanent branch. They appear in `git log`, GitHub Release notes, and `CHANGELOG.md` — they must be meaningful.

### Format

```
{type}({scope}): {description} [TICKET-ID]
```

### Examples

```
feat(auth): add JWT authentication and refresh token flow [PROJ-42]
fix(cart): correct rounding error on multi-currency checkout [SHOP-22]
hotfix(payments): guard against null invoice id causing 500 [PROJ-101]
chore(deps): upgrade Angular to v18 across all MFE repos [INFRA-55]
```

### Rules

1. Use imperative mood: "add", "fix", "update" — not "added", "fixes", "updating".
2. No trailing period.
3. Keep under 72 characters (ticket ID may go in the PR body if too long).
4. The ticket ID is mandatory and must appear at the end in square brackets.

---

## 4. Tag Names

### Application tags (single repo / whole platform)

```
v{MAJOR}.{MINOR}.{PATCH}
```

### Monorepo per-service tags

```
{service-name}/v{MAJOR}.{MINOR}.{PATCH}
```

### Pre-release identifiers

```
v2.0.0-rc.1
v2.0.0-rc.2
```

### Examples

```
v1.4.0
v1.3.1
v2.0.0
payments/v3.1.0
auth/v2.0.1
shell/v1.4.0
```

### Rules

1. Always prefix with `v` for application tags.
2. No build metadata suffixes in production tags (no `+build.123`).
3. Use annotated tags (`git tag -m`), never lightweight tags.

---

## 5. GitHub Environment Names

Use these exact values in GitHub Actions `environment:` blocks across all repos:

| Environment | GitHub name |
|------------|-------------|
| Alpha | `alpha` |
| Beta | `beta` |
| UAT | `uat` |
| Production | `production` |

All lowercase. Consistent naming enables reusable workflow templates across repos.

---

## 6. Quick-Reference Cheatsheet

```
Branch:     feature/PROJ-42-user-authentication
Commit:     feat(auth): add JWT validation middleware
PR title:   feat(auth): add JWT authentication and refresh token flow [PROJ-42]
Tag:        v1.4.0
MFE tag:    shell/v1.4.0
Service:    payments/v3.1.0
```

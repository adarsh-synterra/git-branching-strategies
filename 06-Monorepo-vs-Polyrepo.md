---
title: Monorepo vs. Polyrepo Adaptations
tags: [git, monorepo, polyrepo, microservices, microfrontend]
created: 2026-05-03
---

# Monorepo vs. Polyrepo Adaptations

Related: [[00-Overview]] | [[01-Branch-Structure]] | [[02-Feature-Workflow]] | [[05-Naming-Conventions]]

---

## 1. The Universal Rule

**The branch structure, PR promotion path, naming conventions, and protection rules in [[01-Branch-Structure]] and [[02-Feature-Workflow]] apply to every repository without exception.**

This note documents only the _additions_ or _adaptations_ required for specific project types. If a topic is not mentioned here, the base strategy applies as-is.

---

## 2. Spring Boot Microservices — Monorepo

### Repository Layout

```
/
├── services/
│   ├── auth/
│   ├── payments/
│   ├── notifications/
│   └── gateway/
├── libs/
│   └── shared-domain/
├── .github/
│   ├── workflows/
│   └── CODEOWNERS
└── README.md
```

### Branch Strategy

Identical to the base strategy. The same four permanent branches exist. Feature branches still follow `feature/{TICKET}-{description}`.

### Path Filters in CI

Because a single commit may touch only one service, GitHub Actions workflows use path filters to avoid running the entire test suite for every change.

```yaml
# .github/workflows/ci-auth.yml
on:
  push:
    paths:
      - 'services/auth/**'
      - 'libs/shared-domain/**'
  pull_request:
    paths:
      - 'services/auth/**'
      - 'libs/shared-domain/**'
```

> A change to `libs/shared-domain/` affects all services — all service CIs must run in that case.

### Monorepo Tagging

When a service needs independent versioning (e.g., for container image tagging):

```
payments/v3.1.0
auth/v2.0.1
gateway/v1.0.5
```

When the entire platform releases as a unit, use the standard `v{MAJOR}.{MINOR}.{PATCH}` tag and document which service versions it maps to in the GitHub Release body.

### CODEOWNERS in a Monorepo

```
# .github/CODEOWNERS
/services/auth/        @org/auth-team
/services/payments/    @org/payments-team
/libs/shared-domain/   @org/engineering-leads
/.github/              @org/devops-team
```

### Cross-Service Changes in the Monorepo

When a feature requires changes to multiple services:

- A single feature branch covers all services: `feature/PROJ-42-user-auth`.
- A single PR promotes all changes together through all environments.
- The PR description must list every service affected and the testing approach for each.
- All relevant CODEOWNERS teams are auto-requested as reviewers.

---

## 3. Modular Monolith — Fastify (Node.js)

### Repository Layout

```
/
├── src/
│   ├── modules/
│   │   ├── auth/
│   │   ├── billing/
│   │   └── notifications/
│   ├── plugins/
│   └── app.ts
├── test/
├── .github/
└── package.json
```

### Branch Strategy

Identical to the base strategy. No adaptations needed. Module boundaries are enforced at the code level, not at the Git level. Run the full test suite on every PR (no path filtering needed).

---

## 4. Microfrontend Angular — Polyrepo

### Repository Layout

Each micro-frontend is a separate GitHub repository:

```
org/mfe-shell          ← host application (routing, layout)
org/mfe-auth           ← authentication micro-frontend
org/mfe-dashboard      ← dashboard micro-frontend
org/mfe-payments       ← payments micro-frontend
org/mfe-shared-lib     ← shared Angular library (design system, utilities)
```

### Branch Strategy per Repo

Each repository is fully independent and applies the complete base branching strategy. All four permanent branches exist in every repo. Feature branches in `mfe-auth` are named and promoted the same way as in any other repo.

### Coordinating Cross-Repo Changes

#### Scenario: API Contract Change (Backend + Frontend)

1. **Define the contract first.** Create or update an OpenAPI spec in a dedicated `org/api-contracts` repo or shared library before implementation begins in either repo.
2. **Create aligned feature branches in each repo**, all referencing the same ticket:
   ```
   mfe-auth:      feature/PROJ-42-new-user-profile-api
   mfe-shell:     feature/PROJ-42-new-user-profile-api
   backend repo:  feature/PROJ-42-new-user-profile-api
   ```
3. **Backend promotes to Alpha first.** Frontend repos promote to Alpha only after the backend's Alpha PR is merged and the API is confirmed live.
4. **Link PRs across repos** in the PR description using GitHub's cross-repo reference: `org/backend-repo#PR-number`.
5. **All repos reach `main` together** (or backend reaches `main` first, behind a feature flag). Never merge only the frontend to `main` while the backend is still in Beta.

#### Scenario: Shared Library Update (`mfe-shared-lib`)

1. Changes to `mfe-shared-lib` go through the full promotion path in that repo.
2. After tagging (e.g., `v2.1.0`), consuming repos update their `package.json` via a `chore/` branch.
3. The chore PR must pass the consuming app's full CI before merging.
4. Do not point consuming apps at a branch of `mfe-shared-lib` in production builds. Always use a released tag.

### Module Federation Manifest

For Angular Module Federation, the shell application maintains a manifest file listing remote URLs and versions per environment:

```
/config/
  mfe-manifest.alpha.json
  mfe-manifest.beta.json
  mfe-manifest.uat.json
  mfe-manifest.production.json
```

When a micro-frontend is promoted to an environment, the corresponding manifest entry is updated (via PR or automatically by CI). The shell reads the correct manifest at runtime per environment.

---

## 5. Next.js — Single Repo

### Repository Layout

```
/
├── app/          ← App Router pages and layouts
├── components/
├── lib/
├── public/
├── .github/
└── package.json
```

### Branch Strategy

Identical to the base strategy. Single repo, single CI pipeline. No adaptations needed.

---

## 6. Future Project Types — Onboarding Checklist

For any new project type, follow this checklist:

- [ ] Apply the four permanent branches (`main`, `uat`, `beta`, `alpha`) without modification
- [ ] Apply the full naming convention from [[05-Naming-Conventions]]
- [ ] Configure the GitHub branch protection rules from [[01-Branch-Structure]]
- [ ] Determine if it is a monorepo or polyrepo and apply the relevant adaptation notes above
- [ ] If no adaptation exists, default to the base strategy
- [ ] If a genuine gap is found, propose a new adaptation note in this document via a PR to the standards repo — do not create ad-hoc per-project rules

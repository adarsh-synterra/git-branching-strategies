---
title: Release Strategy
tags: [git, release, versioning, semver, tagging]
created: 2026-05-03
---

# Release Strategy

Related: [[00-Overview]] | [[01-Branch-Structure]] | [[03-Hotfix-Workflow]] | [[05-Naming-Conventions]]

---

## 1. Core Model: Continuous Delivery from `main`

The default release model is **tag-based, release-from-main**:

- `main` is always deployable.
- Every merge to `main` represents a potential release.
- A release is created by tagging a commit on `main` after UAT sign-off.
- No separate release branch is needed for standard releases.

```
feature merged to main → CI auto-deploys to production → tag applied
```

---

## 2. Versioning Scheme (Semantic Versioning)

All projects use [Semantic Versioning 2.0.0](https://semver.org/): `MAJOR.MINOR.PATCH`

| Component | Increment when... |
|-----------|-------------------|
| `MAJOR` | Breaking API changes, architecture migrations, or stakeholder-agreed conceptual version boundary |
| `MINOR` | New features that are backward-compatible |
| `PATCH` | Bug fixes and hotfixes that are backward-compatible |

### Examples

| Release type | Previous tag | New tag |
|-------------|-------------|---------|
| New feature | `v1.3.0` | `v1.4.0` |
| Hotfix | `v1.3.0` | `v1.3.1` |
| Breaking change | `v1.3.0` | `v2.0.0` |

> **Microfrontends (polyrepo):** Each repo is versioned independently. They do not share a version number. See [[06-Monorepo-vs-Polyrepo]].

> **Spring Boot monorepo:** Each service MAY be versioned independently using a `service-name/v1.2.0` tag format. See [[06-Monorepo-vs-Polyrepo#Monorepo Tagging]].

---

## 3. Tagging Convention

Tags are applied to the exact commit on `main` that was deployed. Tags are **annotated** (not lightweight) so they carry a message and are visible in GitHub Releases.

```bash
# Standard feature release
git tag v1.4.0 -m "Release v1.4.0 — user authentication feature (PROJ-42)" main
git push origin v1.4.0

# Hotfix
git tag v1.3.1 -m "Hotfix v1.3.1 — payment crash fix (PROJ-101)" main
git push origin v1.3.1

# Monorepo service tag
git tag payments/v3.1.0 -m "Payments service v3.1.0 — invoice redesign (PROJ-55)" main
git push origin payments/v3.1.0
```

### GitHub Release Entry

After tagging, create a GitHub Release:
- **Title**: `v1.4.0 — User Authentication`
- **Body**: changelog from PR titles (use GitHub's "Generate release notes" button or `release-drafter`)
- **Target**: the tagged commit on `main`

---

## 4. Release Branches (When to Use Them)

A release branch is **optional** and used only in these specific scenarios:

| Scenario | Use a release branch? |
|----------|----------------------|
| Standard feature release (single feature or sprint batch) | No — tag directly from `main` |
| Multiple features being stabilised with different UAT timelines | Yes |
| Major version release requiring a freeze period (bug fixes only) | Yes |
| Regulatory or compliance freeze period | Yes |

### Creating a Release Branch

```bash
git checkout main && git pull origin main
git checkout -b release/1.4.0
git push origin release/1.4.0
```

During the freeze, only `fix/` branches merge into the release branch. Features continue to `main` and will be included in the next release.

### Completing a Release Branch

```bash
# Merge release branch to main (via PR, squash)
# Tag
git tag v1.4.0 -m "Release v1.4.0" main
git push origin v1.4.0

# Back-merge to permanent branches
git checkout uat && git merge release/1.4.0 && git push origin uat
git checkout beta && git merge release/1.4.0 && git push origin beta
git checkout alpha && git merge release/1.4.0 && git push origin alpha

# Delete the release branch
git push origin --delete release/1.4.0
```

---

## 5. Parallel Releases

If two major releases must be developed in parallel (e.g., v2.0 and continued v1.x maintenance):

- Create a maintenance branch: `release/1.x` (long-lived until the maintenance stream ends)
- `main` targets `v2.x`
- Hotfixes for `v1.x` are cut from `release/1.x`, tagged as `v1.3.x`, and cherry-picked to `main` if relevant
- Document the maintenance stream end date in the repo's `README.md`

Avoid parallel release streams wherever possible — they double the maintenance burden.

---

## 6. Release Calendar Guidelines

Releases do not require a fixed calendar, but teams must:

- Communicate planned production merges to `main` in sprint planning.
- Agree on a deployment window for high-risk changes (database migrations, infrastructure changes).
- **Do not merge to `main` on Fridays** or the day before a public holiday without an on-call engineer confirmed as available.
- Announce planned production deployments in the team channel at least 30 minutes in advance.

---

## 7. Changelog

Each project maintains a `CHANGELOG.md` at the repo root, following [Keep a Changelog](https://keepachangelog.com/) format.

The Engineering Lead updates `CHANGELOG.md` as part of the release PR or as a separate commit on that PR. Automated tooling (GitHub's "Generate release notes" or `release-drafter`) may draft the changelog from PR titles, but a human must review and curate the final text before publishing.

```markdown
## [1.4.0] - 2026-05-03
### Added
- User authentication with JWT refresh token rotation (PROJ-42)

## [1.3.1] - 2026-04-28
### Fixed
- Guard against null invoice id causing 500 on checkout (PROJ-101)
```

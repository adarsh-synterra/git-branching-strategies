---
title: Hotfix Workflow
tags: [git, hotfix, production, incident]
created: 2026-05-03
---

# Hotfix Workflow

Related: [[00-Overview]] | [[01-Branch-Structure]] | [[02-Feature-Workflow]] | [[05-Naming-Conventions]]

---

## 1. When to Use a Hotfix

A hotfix is reserved for **production incidents** that cannot wait for the normal feature promotion cycle. Criteria:

- The bug is causing data loss, security exposure, or a complete service outage.
- The bug affects a significant percentage of users.
- A business or regulatory deadline forces an immediate fix.

For bugs that are urgent but not production-critical, use the normal feature branch path but prioritise it in the sprint — create a `fix/` branch, not a `hotfix/` branch.

---

## 2. Hotfix Branch Rules

| Rule | Value |
|------|-------|
| Cut from | `main` (always — never from `alpha` or `beta`) |
| Naming | `hotfix/PROJ-{ticket}-{short-description}` |
| Merges into | `main` first, then back-propagated |
| PR approval | Engineering Lead (1 minimum; 2 for security-related fixes) |
| CI gates | Build + unit tests must pass; integration tests may be waived by Engineering Lead with written justification in the PR |

---

## 3. Step-by-Step Hotfix Workflow

### Step 1 — Create the Hotfix Branch

```bash
git checkout main
git pull origin main
git checkout -b hotfix/PROJ-101-payment-crash
```

### Step 2 — Fix and Test Locally

Write the minimal fix. Do not bundle unrelated changes. Add or update unit tests.

```bash
git commit -m "fix(payments): guard against null invoice id on checkout"
git push origin hotfix/PROJ-101-payment-crash
```

### Step 3 — Open a PR Directly to `main`

This is the **only workflow** where a branch merges to `main` without passing through `alpha`, `beta`, and `uat` first.

**Hotfix PR checklist:**
- [ ] Scope is limited to the single bug — no extra changes
- [ ] Unit tests added or updated
- [ ] CI build and unit tests pass
- [ ] Engineering Lead approved (and second approver for security fixes)
- [ ] Incident ticket linked
- [ ] Rollback plan documented in the PR description

### Step 4 — Deploy to Production

After merge to `main`, the CI/CD pipeline deploys automatically (or with a manual approval gate per your deployment configuration).

### Step 5 — Back-Propagate to All Permanent Branches

**This step is mandatory and must happen within 2 hours of the hotfix being merged to `main`.**

Cherry-pick the squash commit that landed on `main` into each downstream permanent branch.

```bash
# Get the squash commit SHA from main
HOTFIX_SHA=$(git log origin/main --oneline -1 | awk '{print $1}')

# Back-merge to uat
git checkout uat && git pull origin uat
git cherry-pick $HOTFIX_SHA
git push origin uat

# Back-merge to beta
git checkout beta && git pull origin beta
git cherry-pick $HOTFIX_SHA
git push origin beta

# Back-merge to alpha
git checkout alpha && git pull origin alpha
git cherry-pick $HOTFIX_SHA
git push origin alpha
```

If branch protection rules block direct cherry-picks, create short-lived backport branches and open PRs:

```bash
git checkout -b hotfix-backport/uat/PROJ-101
git cherry-pick $HOTFIX_SHA
git push origin hotfix-backport/uat/PROJ-101
# Open PR → uat
```

### Step 6 — Notify the Team and Rebase In-Flight Feature Branches

Engineering Lead must notify the team via the standard incident channel immediately after the hotfix lands on `main`. All developers with open feature branches must rebase:

```bash
git fetch origin
git rebase origin/main
```

### Step 7 — Tag the Release

```bash
git tag v1.3.1 -m "Hotfix v1.3.1 — payment crash fix (PROJ-101)" main
git push origin v1.3.1
```

See [[04-Release-Strategy]] for tagging conventions.

### Step 8 — Delete the Hotfix Branch

```bash
git push origin --delete hotfix/PROJ-101-payment-crash
git branch -d hotfix/PROJ-101-payment-crash
```

---

## 4. Hotfix Workflow Diagram (Mermaid)

```mermaid
gitGraph
   commit id: "v1.3.0" tag: "v1.3.0"

   branch hotfix/PROJ-101
   checkout hotfix/PROJ-101
   commit id: "fix: guard null invoice id"

   checkout main
   merge hotfix/PROJ-101 id: "Hotfix merged to main" tag: "v1.3.1"

   branch uat
   checkout uat
   commit id: "cherry-pick to uat"

   branch beta
   checkout beta
   commit id: "cherry-pick to beta"

   branch alpha
   checkout alpha
   commit id: "cherry-pick to alpha"
```

---

## 5. Emergency Override Policy

If a critical outage requires bypassing even the Engineering Lead review (e.g., Engineering Lead is unreachable):

1. Any two Senior Developers may co-approve the hotfix PR.
2. The Engineering Lead must review and ratify the change within 24 hours.
3. A post-incident review document must be created within 48 hours.
4. The override is logged in the incident ticket.

This override should be exercised fewer than 3 times per year. Frequent use is a process failure that must be escalated to leadership.

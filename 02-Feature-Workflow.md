---
title: Feature Development Workflow
tags: [git, workflow, feature, PR]
created: 2026-05-03
---

# Feature Development Workflow

Related: [[00-Overview]] | [[01-Branch-Structure]] | [[05-Naming-Conventions]] | [[07-Edge-Cases]]

---

## 1. The Golden Rule: Cut from `main`

Feature branches are **always cut from `main`**, not from `alpha`, `beta`, or `uat`.

**Why?** `alpha` may contain other developers' in-progress work that is not yet approved. Starting from `main` guarantees a clean, production-equivalent baseline.

```bash
git checkout main
git pull origin main
git checkout -b feature/PROJ-42-user-authentication
```

---

## 2. Promotion Path

A feature travels through each environment sequentially by being merged into the corresponding permanent branch via a PR. The **same feature branch** is the source for every PR in the chain — you do not create a new branch per stage.

```
main (baseline)
  └─► feature/PROJ-42-... (developer works here)
        ├─► PR → alpha      (Alpha PR: peer review + CI)
        ├─► PR → beta       (Beta PR: QA Lead review + CI + smoke)
        ├─► PR → uat        (UAT PR: Engineering Lead review + CI + smoke)
        └─► PR → main       (Prod PR: 2 approvals + all checks)
```

---

## 3. Step-by-Step Developer Workflow

### Step 1 — Create the Feature Branch

```bash
git checkout main && git pull origin main
git checkout -b feature/PROJ-42-user-authentication
```

### Step 2 — Develop and Commit

Work locally. Push frequently.

```bash
git add .
git commit -m "feat(auth): add JWT validation middleware"
git push origin feature/PROJ-42-user-authentication
```

### Step 3 — Open Alpha PR

When the backend is ready for frontend consumption (even partially), open a PR from your feature branch → `alpha`.

**Alpha PR checklist:**
- [ ] CI passes (build, lint, unit tests)
- [ ] Self-review complete
- [ ] 1 peer reviewer approved
- [ ] Feature works in isolation (does not break existing Alpha state)

After merge, Alpha CI/CD auto-deploys. Frontend developers can now consume the API/UI.

### Step 4 — Continue Development; Sync with `main` Regularly

While the feature is in Alpha, keep the feature branch up to date with `main` to avoid large merge conflicts later.

```bash
git fetch origin
git rebase origin/main   # preferred over merge for a clean history
```

### Step 5 — Open Beta PR

When **both frontend and backend** agree the feature is complete and tested locally:

1. Ensure the feature branch is up to date with `main`.
2. Open PR from feature branch → `beta`.
3. Reference the Alpha PR and link the ticket.

**Beta PR checklist:**
- [ ] Alpha deployment is green and has been demonstrated to the team
- [ ] CI passes (build, unit tests, integration tests, Alpha smoke)
- [ ] QA Lead has approved (or senior developer acting as gate)
- [ ] Frontend and backend devs have both signed off in the PR description

### Step 6 — QA Testing on Beta

QA team tests on Beta. If issues are found:
- Developer fixes on the **same feature branch**
- Pushes new commits
- Beta PR auto-updates (stale approvals dismissed by GitHub's protection rule)
- Re-review and re-merge

See [[07-Edge-Cases#Feature Demoted from Beta]] for rejection handling.

### Step 7 — Open UAT PR

After QA signs off on Beta:

1. Open PR from feature branch → `uat`.
2. Notify stakeholders that the feature is ready for acceptance testing.

**UAT PR checklist:**
- [ ] Beta is green and QA sign-off is documented (link QA report or test run)
- [ ] CI passes (build, integration tests, Beta smoke)
- [ ] Engineering Lead approved

### Step 8 — Stakeholder Sign-Off on UAT

Product owner / stakeholders test on UAT. The Engineering Lead holds the merge authority.

### Step 9 — Open Production PR (`main`)

After UAT sign-off:

1. Open PR from feature branch → `main`.
2. Requires 2 approvals: Engineering Lead + Product Owner.
3. Include in the PR description: link to ticket, Beta test report, UAT sign-off confirmation.

**Production PR checklist:**
- [ ] UAT sign-off documented
- [ ] All CI checks pass (including security scan and UAT smoke test)
- [ ] 2 approvals (Engineering Lead + Product Owner)
- [ ] Deployment window confirmed (if the release requires a scheduled window)

### Step 10 — Post-Merge Cleanup

After merge to `main`, GitHub auto-deletes the remote branch (if "Automatically delete head branches" is enabled). Clean up locally:

```bash
git branch -d feature/PROJ-42-user-authentication
git fetch origin --prune
```

---

## 4. Forward-Merge vs. Back-Merge Policy

| Situation | Action |
|-----------|--------|
| `main` has been updated while your feature branch is in-flight | Rebase your feature branch onto `origin/main`. Do this regularly. |
| A hotfix lands on `main` | Engineering Lead notifies the team. Rebase all in-flight feature branches onto the updated `main`. |
| A feature is merged to `main` | Permanent env branches (`uat`, `beta`, `alpha`) do NOT automatically receive it. They accumulate their own set of merged features. |

> **There is no "sync beta back to alpha" step.** Each feature branch is independent and rebased on `main`. The permanent branches reflect what has been deployed to that environment.

---

## 5. Workflow Diagram (Mermaid)

```mermaid
gitGraph
   commit id: "main: v1.3.0"

   branch feature/PROJ-42
   checkout feature/PROJ-42
   commit id: "feat: JWT middleware"
   commit id: "feat: user model"

   branch alpha
   checkout alpha
   merge feature/PROJ-42 id: "Alpha PR merged" tag: "alpha-deploy"

   checkout feature/PROJ-42
   commit id: "fix: QA feedback"

   branch beta
   checkout beta
   merge feature/PROJ-42 id: "Beta PR merged" tag: "beta-deploy"

   branch uat
   checkout uat
   merge feature/PROJ-42 id: "UAT PR merged" tag: "uat-deploy"

   checkout main
   merge feature/PROJ-42 id: "Prod PR merged" tag: "v1.4.0"
```

---

## 6. Feature Flags for Long-Running Work

If a feature will span more than one sprint and must integrate with `main` before it is user-visible, use a **feature flag** to hide the incomplete feature from end users rather than maintaining a long-lived branch. See [[07-Edge-Cases#Long-Running Features]].

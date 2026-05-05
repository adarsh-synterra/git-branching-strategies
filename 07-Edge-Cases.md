---
title: Edge Cases
tags: [git, edge-cases, workflow]
created: 2026-05-03
---

# Edge Cases

Related: [[00-Overview]] | [[02-Feature-Workflow]] | [[03-Hotfix-Workflow]] | [[06-Monorepo-vs-Polyrepo]]

---

## 1. Developer Works on Multiple Features Simultaneously

### Situation

A developer has `feature/PROJ-42-user-auth` in Beta review while starting new work on `feature/PROJ-55-profile-page`.

### Resolution

Both feature branches coexist and are independent. The developer:

1. Cuts `feature/PROJ-55-profile-page` from `main` (not from the other feature branch).
2. Works on both independently.
3. Does NOT merge one feature branch into the other, even if there appears to be a dependency. If there is a real dependency, see [[#Two Features with a Dependency]].

**Risk to monitor:** If `PROJ-42` lands on `main` before `PROJ-55` is promoted, the developer must rebase `PROJ-55` onto the updated `main`. This is expected and normal — rebase often.

---

## 2. Feature Demoted from Beta (Rejected by QA)

### Situation

QA discovers significant issues on Beta. The feature is not suitable for UAT and the team wants to unblock other features from being promoted.

### Resolution

**Beta is not a cherry-pick environment.** Removing a single feature without a full reset is operationally complex. The recommended approach depends on severity:

#### Option A — Fix in Place (Preferred for Minor Issues)

1. Developer fixes the issues on the same feature branch.
2. Pushes new commits to the feature branch.
3. The Beta PR auto-updates (stale approval is dismissed by GitHub's protection rule).
4. QA Lead re-reviews and re-approves.
5. Beta is re-deployed once the PR is re-merged.

#### Option B — Feature Pull-Back (for Major Issues Requiring Significant Rework)

1. Revert the squash commit that merged the feature into Beta:
   ```bash
   git checkout beta && git pull origin beta
   git revert {merge-commit-sha} --no-commit
   git commit -m "revert: pull back PROJ-42 from beta pending rework [PROJ-42]"
   git push origin beta
   ```
2. Open a PR for this revert commit to Beta (even a small change requires a PR per branch protection rules).
3. Beta re-deploys without the feature.
4. Developer continues working on the feature branch with fixes.
5. When ready, a new Beta PR is opened.

> The revert on Beta does NOT affect `main`, `uat`, or `alpha`. The feature may remain on `alpha` for continued frontend integration work.

---

## 3. Long-Running Features That Outlive a Sprint

### Situation

A feature is estimated at 3 sprints. Keeping a branch alive for 3 sprints risks massive merge conflicts and blocks other work.

### Resolution: Feature Flags

**Do not maintain a long-lived feature branch.** Use a feature flag instead.

1. Break the feature into smaller, merge-ready increments.
2. Each increment is developed on a short-lived feature branch.
3. Code is merged to `main` behind a feature flag (`FF_PROJ42_USER_AUTH = false`).
4. The flag is enabled in Alpha → Beta → UAT → Production following the normal promotion sequence.
5. When the full feature is complete and UAT-approved, the flag is permanently enabled and eventually removed from the code.

**Feature flag rules:**
- Use a centralised configuration system (e.g., LaunchDarkly, Unleash, or a simple config service).
- Document every active flag in the project's feature flag registry.
- Set a removal deadline for every flag — flags are tech debt.

If a feature flag system is not available, break the feature into truly independent vertical slices that each provide standalone value, and merge each slice individually through the full promotion path.

---

## 4. Two Features with a Dependency

### Situation

`feature/PROJ-42` depends on code that `feature/PROJ-55` will add, and both are in flight simultaneously.

### Resolution

Do not merge one feature branch into the other.

1. **Prefer sequencing:** If possible, get `PROJ-55` fully merged to `main` first, then cut `PROJ-42` from the updated `main`.
2. **If parallel development is unavoidable:** Have the developer of `PROJ-42` build against the existing interface and use a feature flag to enable the new behaviour once `PROJ-55` lands on `main`.
3. **Cross-repo dependency:** See [[06-Monorepo-vs-Polyrepo#Coordinating Cross-Repo Changes]].

---

## 5. Hotfix Needed While a Release Branch is Active

### Situation

A `release/1.4.0` stabilisation branch is open. Meanwhile, a production incident requires a hotfix to `main` (currently at `v1.3.0`).

### Resolution

1. Cut the hotfix branch from `main` as normal: `hotfix/PROJ-101-payment-crash`.
2. Merge the hotfix to `main` and tag `v1.3.1`.
3. Back-propagate to `uat`, `beta`, `alpha` as normal.
4. **Additionally**, cherry-pick the hotfix commit to the `release/1.4.0` branch so the upcoming release also includes the fix:
   ```bash
   git checkout release/1.4.0
   git cherry-pick {hotfix-sha}
   git push origin release/1.4.0
   ```

---

## 6. Accidental Commit to a Permanent Branch

### Situation

A developer accidentally commits directly to `alpha` (bypassed the PR, perhaps with admin rights).

### Resolution

1. **Do not force-push the permanent branch.** Other developers may have already pulled.
2. Open a revert PR immediately:
   ```bash
   git checkout -b fix/revert-accidental-alpha-commit
   git revert {bad-commit-sha}
   git push origin fix/revert-accidental-alpha-commit
   # Open PR → alpha
   ```
3. Notify the team on the incident channel.
4. Audit who has admin bypass rights to permanent branches. Remove unnecessary bypass access.
5. Verify "Include administrators" is checked in all branch protection rules.

---

## 7. `main` is Broken After a Merge

### Situation

A feature passed all CI checks and was merged to `main`, but the production deployment fails or a critical regression is discovered post-deployment.

### Resolution

1. **Revert the merge commit on `main` immediately.** Do not attempt to fix forward under time pressure.
   ```bash
   git checkout -b hotfix/revert-PROJ-42-from-main
   git revert {merge-commit-sha}
   git push origin hotfix/revert-PROJ-42-from-main
   # Open emergency PR → main with Engineering Lead approval
   ```
2. This revert is treated as an emergency hotfix — follow the full hotfix process including back-propagation.
3. The original feature branch is preserved. The developer investigates root cause, fixes it, and re-enters the promotion cycle from `alpha`.
4. Post-incident review required: why did CI not catch this? Improve the gate.

---

## 8. Two Developers Conflict on the Same File in Alpha

### Situation

Developer A and Developer B both have features merged to `alpha` that touched the same file. The second merge caused a conflict and Alpha is now broken.

### Resolution

`alpha` is the integration environment — conflicts here are expected and acceptable. That is its purpose.

1. The second developer to merge (Developer B) is responsible for the conflict resolution.
2. Developer B creates a fix on their feature branch, resolves the conflict incorporating Developer A's changes, and opens a new PR to `alpha`.
3. If the conflict is logic-level (not just syntax), both developers pair on the resolution.
4. The fix stays on Developer B's feature branch so it travels with the feature to Beta and beyond.
5. Developer A does NOT need to change their branch.

---

## 9. Environment Rollback Required

### Situation

Beta has been promoted to UAT but stakeholder review reveals a blocker. UAT needs to be rolled back to the previous state.

### Resolution

1. Identify the last known good commit on `uat`.
2. Create a revert PR to `uat` that reverts the offending merge commit.
3. Merge the revert PR to re-deploy `uat` from the reverted state.
4. The feature branch remains open — the developer addresses the blocker.
5. A new UAT PR is opened when the fix is complete on `beta`.

> Environment rollbacks are an operations concern (redeploying a previous container image) as much as a Git concern. Coordinate with the DevOps team who controls the GitHub Actions deployment workflows.

---
title: Git Branching Strategy — Overview
tags: [git, branching, standards, devops]
created: 2026-05-03
---

# Git Branching Strategy — Overview

> This document is the authoritative company standard for Git branching across all project types. Every team adopts this strategy without modification unless an [[06-Monorepo-vs-Polyrepo|adaptation note]] explicitly permits a variation.

## Guiding Principles

1. **One standard, many projects.** A developer moving between a Spring Boot monorepo and a Next.js repo must find the same branch names, the same PR process, and the same rules.
2. **Branches map to environments, not teams.** The promotion path mirrors the deployment pipeline. No branch exists without a corresponding purpose.
3. **Main is always production-ready.** Nothing reaches `main` that has not passed Alpha → Beta → UAT in that sequence.
4. **Short-lived feature branches.** Feature branches are merged and deleted. Long-lived feature branches are a code smell; use feature flags instead.
5. **No direct pushes to permanent branches.** Every change arrives via a Pull Request, without exception.
6. **Automation enforces the rules.** GitHub branch protection rules and GitHub Actions status checks are the single source of truth for gate criteria — not documentation alone.

---

## Environment Map

| Environment | Purpose | Permanent Branch | Deployed By | Audience |
|-------------|---------|-----------------|-------------|----------|
| **Alpha** | Developer integration; backend exposes APIs so frontend can start work | `alpha` | Auto on merge to `alpha` | Dev team |
| **Beta** | Feature-complete testing; QA validates the full slice | `beta` | Auto on merge to `beta` | QA team |
| **UAT** | Stakeholder / user acceptance sign-off | `uat` | Auto on merge to `uat` | Product owners, key users |
| **Production** | Live system | `main` | Auto on merge to `main` (with manual approval gate) | End users |

The promotion order is always:

```
feature/* ──► alpha ──► beta ──► uat ──► main
```

---

## Note Index

| Note | Contents |
|------|----------|
| [[01-Branch-Structure]] | Permanent branches, GitHub protection rules, merge strategy |
| [[02-Feature-Workflow]] | Day-to-day developer loop, PR promotion, checklists |
| [[03-Hotfix-Workflow]] | Urgent production fixes, back-propagation |
| [[04-Release-Strategy]] | Versioning, tagging, release branches |
| [[05-Naming-Conventions]] | All naming rules in one place |
| [[06-Monorepo-vs-Polyrepo]] | Project-type adaptations |
| [[07-Edge-Cases]] | Tricky scenarios and how to handle them |

---

## Quick-Reference Decision Tree

```
Starting a new task?
  └─► Cut a feature branch from main → [[02-Feature-Workflow]]

Production is broken?
  └─► Cut a hotfix branch from main → [[03-Hotfix-Workflow]]

Need to release?
  └─► Tag main after UAT sign-off → [[04-Release-Strategy]]

Working in a monorepo or across repos?
  └─► Check project-type adaptations → [[06-Monorepo-vs-Polyrepo]]

Something unusual happening?
  └─► Check edge cases → [[07-Edge-Cases]]
```

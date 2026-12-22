---
id: processes-how-a-call-runs
type: process
title: How a call runs
description: What happens between a repository's workflow and the tool, with versions, permissions, secrets and concurrency.
tags: [workflows, versions, permissions]
links:
  - rel: references
    to: components-the-workflows
verified:
  - by: openwiki/0.11.0
    at: 2026-12-22T13:12:00.946Z
sources:
  - id: openwiki-source-e05e3253cc972e8bd548b5cf
    resource: repo://.github/workflows/check.yml
  - id: openwiki-source-cd9ba4e69e55e460553a85cc
    resource: repo://.github/workflows/checks.yml
  - id: openwiki-source-4da3293eda4b985c138127a5
    resource: repo://.github/workflows/review-and-merge.yml
generated: { by: "coding-agent", at: "2026-12-22T13:12:00.946Z" }
---

# How a call runs

```mermaid
flowchart LR
  A[Workflow in a repository] -- "@main" --> B[Reusable workflow here]
  B -- "@ one commit" --> C[Action in the common repository]
  D[Submodule common] -. "same commit, compared by check.yml" .- B
```

The job runs in the repository that called. It has that repository's token, its event and its name. Nothing runs in this repository, except for its own pull requests and pushes, and its own clean-up, which also runs daily and by hand. What each workflow chooses is in [The workflows](../components/the-workflows.md).

## Versions

Two different rules hold on purpose:

- **Callers follow `main`** here. A tool is raised in one place, and all of them get it at once.
- **This repository names a full commit** of the common repository, in each `uses:` line and in the submodule. Nothing changes here because somebody merged something there.

The commit stands in several places because GitHub downloads a repository without its submodules, so a workflow cannot reach an action through `common/`. The job `pins` fails when two of them differ. `common/tools/pins.py set` moves all of them together, as the [README](../../README.md) shows.

Actions of others, such as `actions/checkout`, are named by commit too. Those are moved by hand.

## Permissions

A called workflow cannot give itself more than its caller has. Each one starts with `permissions: {}`, and each job then asks for what it needs. If the caller grants less than a job asks for, GitHub refuses to start the run. The callers in the README grant exactly what is needed.

This shows only in a real call. So `check.yml` calls the clean-up on every pull request as a dry run. That proves that GitHub accepts the way from here to the common repository. It does not prove the same for the other three.

## Secrets

Only the review needs any, and the caller hands over each by name. A repository that does not have them still runs: the review then says that nothing was reviewed. A pull request from a fork gets no secrets, so the review does not run for it.

## Concurrency

A called workflow shares the names of its groups with the caller. If a caller uses the group of the workflow that it calls, the two cancel each other. The group of the checks is made of the caller's workflow, the version of Python and the pull request, or the commit where there is none. So a workflow can call the checks twice only with different versions of Python.

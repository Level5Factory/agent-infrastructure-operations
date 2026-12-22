---
id: quickstart
type: guide
title: Quickstart
description: What this repository adds to the common tools, and which page answers what.
tags: [overview]
links:
  - rel: references
    to: processes-how-a-call-runs
  - rel: references
    to: components-the-workflows
  - rel: depends-on
    to: level5factory-common-agent-infrastructure-operations/quickstart
verified:
  - by: openwiki/0.11.0
    at: 2026-12-22T13:09:18.353Z
sources:
  - id: openwiki-source-ed77bc20b48d193bace3dde6
    resource: repo://.gitmodules
  - id: openwiki-source-23775c3de52f3ab95a13cb8b
    resource: repo://README.md
generated: { by: "coding-agent", at: "2026-12-22T13:09:18.353Z" }
---

# Quickstart

This repository stands between Level5Factory's repositories and the [common tools](https://github.com/Level5Factory/common-agent-infrastructure-operations/blob/main/openwiki/quickstart.md). It holds no code of its own. It says which of the tools the organization uses, with which settings, and at which commit. Each tool is a reusable workflow here, and the other repositories call that.

The [README](../README.md) says how to call one. This wiki says how a call works and why the workflows are written as they are, for somebody who has to change one or find out why a call did not start.

## Where things are

| Place | What is in it |
| --- | --- |
| `.github/workflows/checks.yml`, `review-and-merge.yml`, `branch-cleanup.yml`, `main-guard.yml` | The workflows that others call. They run for this repository too |
| `.github/workflows/check.yml` | Only for this repository: are all versions the same, and does GitHub accept a call? |
| `common/` | The common repository as a submodule, for its guides and commands. No workflow of another repository reads it |

## Which page to read

- **A call does not start, is cancelled, or uses another version than expected:** [How a call runs](processes/how-a-call-runs.md).
- **Changing a workflow, or asking why it has a certain setting:** [The workflows](components/the-workflows.md).
- **What a tool does once it runs:** the [wiki of the common repository](https://github.com/Level5Factory/common-agent-infrastructure-operations/blob/main/openwiki/quickstart.md).

## Before you change something

A change here reaches every repository that calls the workflow, as soon as it is on `main`. There is no step in between. So a person merges each change to a workflow or to the submodule.

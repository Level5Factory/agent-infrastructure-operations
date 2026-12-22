---
id: components-the-workflows
type: component
title: The workflows
description: The choices that each workflow here makes for the organization, and why.
tags: [workflows, settings]
links:
  - rel: depends-on
    to: level5factory-common-agent-infrastructure-operations/processes-review-and-merge
  - rel: depends-on
    to: level5factory-common-agent-infrastructure-operations/components-checks-and-documentation
  - rel: depends-on
    to: level5factory-common-agent-infrastructure-operations/components-branches-and-releases
verified:
  - by: openwiki/0.11.0
    at: 2026-12-22T13:12:00.946Z
sources:
  - id: openwiki-source-65dec6a1179b563fe4ec5c30
    resource: repo://.github/workflows/branch-cleanup.yml
  - id: openwiki-source-cd9ba4e69e55e460553a85cc
    resource: repo://.github/workflows/checks.yml
  - id: openwiki-source-67aa2f159d4fa6a74485867b
    resource: repo://.github/workflows/main-guard.yml
  - id: openwiki-source-4da3293eda4b985c138127a5
    resource: repo://.github/workflows/review-and-merge.yml
generated: { by: "coding-agent", at: "2026-12-22T13:12:00.946Z" }
---

# The workflows

Each workflow adds only the organization's choices. What the tools do is described where they are: [review and merge](https://github.com/Level5Factory/common-agent-infrastructure-operations/blob/main/openwiki/processes/review-and-merge.md), [checks and documentation](https://github.com/Level5Factory/common-agent-infrastructure-operations/blob/main/openwiki/components/checks-and-documentation.md), [clean-up and main guard](https://github.com/Level5Factory/common-agent-infrastructure-operations/blob/main/openwiki/components/branches-and-releases.md). How a call gets here is in [How a call runs](../processes/how-a-call-runs.md).

## checks.yml

There are two forms of the same checks, because GitHub bills private repositories for each job, rounded up to a minute.

- **A job for each kind** is the default. Results come sooner, and each kind has a name of its own.
- **`one-job`** runs them one after the other in the job `all`. The order matters there. The kinds that only read files come first. The build, the types and the tests can run code from the pull request, and that code could change what a later kind sees. Each kind runs even if one before it failed.

A kind that is added must go into both forms. A new push to a pull request ends the checks of the push before it. On `main` each commit keeps its own.

`docs` is the only kind that the merge does not ask for by name, so a repository that does not run it can still merge. Where there is no wiki, it passes. Where it fails, it stops the merge like any other check.

## review-and-merge.yml

- **The checks come first.** The review job begins by waiting for them, and stops if one failed. A review costs money, and a change with a failed check cannot merge anyway.
- **Two repositories are trusted:** this one and the common one. When a change moves to a commit on their `main`, the reviewer is told that it was reviewed there, and does not ask for its code.
- **A draft has a group of its own.** Its run does nothing. In the same group it could cancel the run that starts when the draft is marked ready.
- **The merge job is short.** It runs on the small runner, which GitHub stops after 15 minutes, so its `patience` ends before that.
- **Private repositories are left out**, because GitHub bills each minute there. The jobs are skipped, and the session of the agent that wrote the change reviews it, with the settings in `land.toml`. The same goes for a review that did not happen, for example because the API credit is used up: the job fails then, and a session steps in.
- **No kind of file waits for a person**, unless the caller names it under `by-hand`.
- **It names its own checks when it looks after this repository**, because nobody calls it then.

- **A change to a workflow, a lockfile or the rules for agents gets the strongest model**, because no person looks at it any more.

## branch-cleanup.yml

It checks out the default branch and not the pull request, so the settings that count are the ones already merged. A repository may add its own in `.github/branch-cleanup.toml`. The clean-up runs when a person closes or merges a pull request, and once a day. The daily run does what the other cannot: a merge by `review-and-merge.yml` starts no other workflow, and a pull request from a fork gets a token that cannot delete.

## main-guard.yml

It adds one sentence to the issue that the tool opens. It has no other settings.

## check.yml

It is not for calling. The job `pins` compares the versions, and the job `call` is a real call of the clean-up as a dry run. The other checks of this repository come from `checks.yml`, which runs here like everywhere else.

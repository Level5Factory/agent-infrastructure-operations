# Agent infrastructure operations

The public workflows that Level5Factory's repositories call, and this organization's settings for them. Each one runs tools from [common-agent-infrastructure-operations](https://github.com/Level5Factory/common-agent-infrastructure-operations). That repository has more tools. Only the ones that are used here are listed.

| Workflow | What it does | When to call it |
| --- | --- | --- |
| [review-and-merge.yml](.github/workflows/review-and-merge.yml) | Has Claude review a pull request, and merges it when every check passes | On a pull request |
| [checks.yml](.github/workflows/checks.yml) | Checks the build, types, tests, lint, secrets, security and documentation | On a pull request, and on a push to `main` |
| [branch-cleanup.yml](.github/workflows/branch-cleanup.yml) | Deletes branches that are done with, such as merged ones | When a pull request closes, and once a day |
| [main-guard.yml](.github/workflows/main-guard.yml) | Opens an issue when a push goes around pull requests | On a push to `main` |

They look after this repository too.

## Which repository to call

- **A repository of this organization calls the workflows here**, never the common repository directly. So a tool is chosen, set up and raised in one place.
- **Anything private goes through this organization's private repository**: a workflow, a setting, a name or a rule that the public may not see. Nothing here refers to what is in it.

## Use one in a repository

Say when it runs and what it may do, and call it. Give it all the permissions shown, or GitHub refuses to start it.

**Review and merge**, in `.github/workflows/review-and-merge.yml`:

```yaml
name: review and merge
on:
  pull_request:
    types: [opened, synchronize, reopened, ready_for_review]
permissions:
  contents: write
  issues: write
  pull-requests: write
  actions: read
  checks: read
  statuses: read
jobs:
  call:
    uses: Level5Factory/agent-infrastructure-operations/.github/workflows/review-and-merge.yml@main
    with:
      # the check that covers each kind, by the name that GitHub shows; one check may cover several
      checks: |
        build: checks / build
        types: checks / types
        tests: checks / tests
        lint: checks / lint
        secrets: checks / secrets
        security: checks / security
    secrets:
      CLAUDE_CODE_OAUTH_TOKEN: ${{ secrets.CLAUDE_CODE_OAUTH_TOKEN }}
      ANTHROPIC_API_KEY: ${{ secrets.ANTHROPIC_API_KEY }}
```

It needs [one of the two secrets](https://github.com/Level5Factory/common-agent-infrastructure-operations/blob/main/docs/review-and-merge.md#set-it-up). Nothing merges by itself until all six kinds are named. That guide also lists what always waits for a person.

The review starts once every check has passed, so a change that fails one costs no review. A review reads and writes 100,000 tokens at most. A change that needs more waits for a person, or for a larger `max-tokens` under `with:`. A move to a commit on `main` of the common repository or of this one counts as reviewed, and so does a call that follows `main` here.

**Checks**, in a workflow of its own, because the one above does not count its own jobs. It runs what fits the files that it finds, and takes `skip`, `install` and `python-version` under `with:`. Call it only once in a workflow, because two calls with the same `python-version` stop each other.

```yaml
name: checks
on:
  pull_request:
  push:
    branches: [main]
permissions:
  contents: read
jobs:
  checks:
    uses: Level5Factory/agent-infrastructure-operations/.github/workflows/checks.yml@main
```

A repository that has checks of its own names those above instead, for the kinds that they cover.

The seventh kind, `docs`, checks the format of the repository's wiki, and passes where there is none. The merge does not ask for it by name, but like every check it stops the merge when it fails. How to write the wiki is in the [guide to documentation](https://github.com/Level5Factory/common-agent-infrastructure-operations/blob/main/docs/documentation.md).

In a private repository, GitHub [counts every job as at least a minute](https://docs.github.com/en/billing/reference/actions-runner-pricing). So leave out the `push` lines there, and have all kinds run in one job:

```yaml
    with:
      one-job: true
```

That job is called `checks / all`. Name it for each of the six kinds in the workflow that merges. Public repositories pay nothing, and separate jobs show sooner what failed.

**Branch clean-up**, in `.github/workflows/branch-cleanup.yml`:

```yaml
name: branch clean-up
on:
  pull_request:
    types: [closed]
  schedule:
    - cron: "23 4 * * *"
  workflow_dispatch:
permissions:
  contents: write
  pull-requests: read
  issues: read
jobs:
  tidy:
    uses: Level5Factory/agent-infrastructure-operations/.github/workflows/branch-cleanup.yml@main
```

**Main guard**, in `.github/workflows/main-guard.yml`:

```yaml
name: main guard
on:
  push:
    branches: [main]
permissions:
  contents: read
  pull-requests: read
  issues: write
jobs:
  guard:
    uses: Level5Factory/agent-infrastructure-operations/.github/workflows/main-guard.yml@main
```

## Raise the common tools

Everything here uses one commit of the common repository, which is also the submodule `common/`. To move all of it:

```sh
git submodule update --init
python3 common/tools/pins.py set common main
```

Read what changed there, then open a pull request. When it merges, every repository that calls a workflow here gets the change at once. So a pull request here that changes a workflow, an action or the submodule waits for a person, who merges it.

## What belongs here

Public workflows for this organization's repositories, and its settings for the common tools. A tool that any organization could use goes in the common repository. This repository is public, and so is everything written in its issues and pull requests.

## Licence

Licensed under either of the Apache License, Version 2.0 ([LICENSE-APACHE](LICENSE-APACHE)) or the MIT licence ([LICENSE-MIT](LICENSE-MIT)), at your option (SPDX: `MIT OR Apache-2.0`).

Unless you explicitly state otherwise, any contribution intentionally submitted for inclusion in the work by you, as defined in the Apache-2.0 licence, shall be dual licensed as above, without any additional terms or conditions.

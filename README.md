# Agent infrastructure operations

The public workflows that Level5Factory's repositories call, and this organization's settings for them. Each one runs tools from [common-agent-infrastructure-operations](https://github.com/Level5Factory/common-agent-infrastructure-operations). That repository has more tools. Only the ones that are used here are listed.

| Workflow | What it does | When to call it |
| --- | --- | --- |
| [branch-cleanup.yml](.github/workflows/branch-cleanup.yml) | Deletes branches that are done with, such as merged ones | When a pull request closes, and once a day |
| [main-guard.yml](.github/workflows/main-guard.yml) | Opens an issue when a push goes around pull requests | On a push to `main` |

## Use one in a repository

Say when it runs and what it may do, and call it. For the clean-up, that is `.github/workflows/branch-cleanup.yml` with:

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

For the guard:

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

Public workflows that only this organization needs, and its settings for the common tools. A tool that any organization could use goes in the common repository. Anything private goes in this organization's private repository. This repository is public, and so is everything written in its issues and pull requests.

## Licence

Licensed under either of the Apache License, Version 2.0 ([LICENSE-APACHE](LICENSE-APACHE)) or the MIT licence ([LICENSE-MIT](LICENSE-MIT)), at your option (SPDX: `MIT OR Apache-2.0`).

Unless you explicitly state otherwise, any contribution intentionally submitted for inclusion in the work by you, as defined in the Apache-2.0 licence, shall be dual licensed as above, without any additional terms or conditions.

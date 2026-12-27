# Agent infrastructure operations

The public workflows that Level5Factory's repositories call, how its agents review and merge, and this organization's settings for both. Each one runs tools from [common-agent-infrastructure-operations](https://github.com/Level5Factory/common-agent-infrastructure-operations). That repository has more tools. Only the ones that are used here are listed.

| Workflow | What it does | When to call it |
| --- | --- | --- |
| [review-and-merge.yml](.github/workflows/review-and-merge.yml) | In a public repository, has Claude review a pull request, and merges it when every check passes | On a pull request |
| [checks.yml](.github/workflows/checks.yml) | Checks the build, types, tests, lint, secrets, security and documentation | On a pull request, and on a push to `main` |
| [code-scanning.yml](.github/workflows/code-scanning.yml) | In a public repository, has GitHub's CodeQL look for security faults | On a pull request, on a push to `main`, and once a week |
| [reading.yml](.github/workflows/reading.yml) | In a public repository, has Claude read all of it for faults, and for documentation that does not fit the code | When you press its button |
| [branch-cleanup.yml](.github/workflows/branch-cleanup.yml) | Deletes branches that are done with, such as merged ones | When a pull request closes, and once a day |
| [main-guard.yml](.github/workflows/main-guard.yml) | Opens an issue when a push goes around pull requests | On a push to `main` |

They look after this repository too. [`land.toml`](land.toml) holds the settings for a review in an agent's session, and [`rulesets/`](rulesets) the rules that [lock the main branches](#lock-the-main-branch).

## Which repository to call

- **A repository of this organization calls the workflows here**, never the common repository directly. So a tool is chosen, set up and raised in one place.
- **Anything private goes through this organization's private repository**: a workflow, a setting, a name or a rule that the public may not see. Nothing here refers to what is in it.

## Review and merge

Every change merges once its checks and one review by Claude have passed on its last commit. A pull request from a fork waits for a person. Which of two ways reviews the others needs no setting:

| | Where | Who pays |
| --- | --- | --- |
| 1. The workflow `review-and-merge.yml` | In public repositories, by itself, once a pull request is ready | The [API credit](https://platform.claude.com/docs/en/about-claude/api-credits-for-subscribers) of the Claude plan. GitHub's runners are free there |
| 2. The session of the agent that wrote the change | In private repositories, where GitHub bills each minute, and wherever the workflow ended without a review, for example because the credit is used up or the change needs more than 400,000 tokens | The Claude plan |

In a session, this command does it, first with `start` and then with `finish`. Run it in a clone of the repository, once the pull request is ready and its checks have passed. `NUMBER` is that of the pull request:

```sh
T="$(mktemp -d)" && git clone -q --depth 1 --recurse-submodules --shallow-submodules https://github.com/Level5Factory/agent-infrastructure-operations "$T" && CODE_HOST=github python3 "$T/common/tools/land.py" start NUMBER --settings "$T/land.toml"
```

`start` says so if the workflow reviews already, or has done so. Otherwise it prints a task, and the file that the reviewer writes its answer to, which is `ANSWER`. Give the task to a subagent or a new session, word for word and with nothing added. For a change to what runs checks, pins packages or tells agents how to work, use the strongest model that you have, because no person looks at it. For any other change, one of medium size is enough. The smallest ones refuse good changes too, and each round after that costs more than a review. `start` says when it takes the strongest.

Then run the command again with `finish NUMBER ANSWER` in place of `start NUMBER`. It posts the review and merges. In a public repository it first searches the review with the lists of private terms that your session has [set up](https://github.com/Level5Factory/common-agent-infrastructure-operations/blob/main/docs/leaks.md#set-it-up).

Each run leaves its clone in the temporary folder, and you can delete it afterwards.

If the workflow approved a change and left it open, `finish NUMBER` without an `ANSWER` merges it. That can be needed for a change to a file in `.github/workflows/`, because GitHub can refuse those to the token that it gives a workflow. If the workflow left it open for a person, `finish` says why, and with which code it goes on after that person's yes. That needs `--where` too, which says where the yes can be found. `finish` posts it with the merge, so in a public repository it must name nothing private. If a repository gives the workflow `rules` or a `spec`, it needs the same ones in its `.github/land.toml`, because `finish` goes by an approval only if both name the same files. The [guide](https://github.com/Level5Factory/common-agent-infrastructure-operations/blob/main/docs/land.md) says what stops it.

After two reverts for the same issue within 90 days, a person decides about the next change for it. No kind of file and no size waits for a person. A repository that wants that says so twice, because each way has its own settings: under `by-hand` and `max-lines` in its workflow, and in a `.github/land.toml`. A private one needs only the second:

```toml
person = ["default", "pyproject.toml"] # `default`: what runs checks, pins packages or tells agents how to work
max_lines = 300                        # added and deleted ones together
```

Only the files that you name wait. Add `default` to include what runs checks, pins packages or tells agents how to work.

Each repository tells its agents in `AGENTS.md`, because an agent there does not read this page by itself:

```markdown
## Review and merge

Mark a pull request ready when it is finished. In a public repository, Claude then reviews it, and it merges by itself once every check has passed. If it stays open although it was approved, if the workflow could give no review, or in a private repository, use [this command](https://github.com/Level5Factory/agent-infrastructure-operations#review-and-merge). It merges only what a fresh reviewer has approved and what has passed every check. Merge in no other way.
```

## Lock the main branch

[`rulesets/`](rulesets) has a ruleset for each public repository. It lets changes into `main` only by a pull request that has passed the checks named there. An owner imports it under Settings > Rules > Rulesets > New ruleset > Import a ruleset. An owner can still merge a pull request past a check, for when GitHub never ends one. That is for the person, and agents must not use it. If the name of a check changes, change it there too, or nothing can merge.

## Use a workflow in a repository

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
      PRIVATE_TERMS: ${{ secrets.PRIVATE_TERMS }}
```

It needs [one of the two secrets](https://github.com/Level5Factory/common-agent-infrastructure-operations/blob/main/docs/review-and-merge.md#set-it-up). Nothing merges by itself until all six kinds are named.

`PRIVATE_TERMS` is a secret of the organization with the words that must not become public. In a public repository, each review is searched for them before it is posted, and also for keys and tokens. If one is found, [only the verdict is posted](https://github.com/Level5Factory/common-agent-infrastructure-operations/blob/main/docs/review-and-merge.md#what-a-review-may-say-in-public), and a session can review the commit again to learn the reasons. Without that line in the workflow, only keys and tokens are looked for, and the run says so.

The review starts once every check has passed, so a change that fails one costs no review. A review reads and writes 400,000 tokens at most, unless you set another `max-tokens` under `with:`. In a private repository the jobs are skipped, which costs nothing, unless you set `private: true`. A move to a commit on `main` of the common repository or of this one counts as reviewed, and so does a call that follows `main` here.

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

**Code scanning**, in `.github/workflows/code-scanning.yml`, only in a public repository:

```yaml
name: code scanning
on:
  pull_request:
  push:
    branches: [main]
  schedule:
    - cron: "41 5 * * 2"
permissions:
  contents: read
  security-events: write
jobs:
  scan:
    uses: Level5Factory/agent-infrastructure-operations/.github/workflows/code-scanning.yml@main
```

It scans workflows, and Python where there is any. Name another language that needs no build under `with:`, as `languages: ruby`. A finding of the severity error, critical or high stops the merge. Add the line `code scanning: scan / scan` under `checks` of review and merge, so that nothing merges if the scan never started. Leave GitHub's own switch for CodeQL off, because it refuses the results of this workflow. More is in the [guide](https://github.com/Level5Factory/common-agent-infrastructure-operations/blob/main/docs/checks.md#githubs-own-code-scanning).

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

**Reading**, in `.github/workflows/reading.yml`:

```yaml
name: reading
on: workflow_dispatch
permissions:
  contents: read
  issues: write
jobs:
  read:
    uses: Level5Factory/agent-infrastructure-operations/.github/workflows/reading.yml@main
    secrets:
      ANTHROPIC_API_KEY: ${{ secrets.ANTHROPIC_API_KEY }}
      PRIVATE_TERMS: ${{ secrets.PRIVATE_TERMS }}
```

It keeps what it finds in one issue for each question. In a public repository, `PRIVATE_TERMS` does the same here as for the reviews: if one of those words is in an issue, the issue only says how many things were found. Of a fault that an attacker could use, it names only the place, because everybody can read the issue. Check a finding against the code before you mend it. If one is wrong, say why in a comment there, and the next reading leaves it out. The [guide](https://github.com/Level5Factory/common-agent-infrastructure-operations/blob/main/docs/reading.md) has the rest. A reading costs as much as several reviews, so nothing starts it by itself.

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

Read what changed there, then open a pull request. When it merges, every repository that calls a workflow here gets the change at once. So read it with that in mind.

## What belongs here

Public workflows for this organization's repositories, and its settings for the common tools. A tool that any organization could use goes in the common repository. This repository is public, and so is everything written in its issues and pull requests.

## Licence

Licensed under either of the Apache License, Version 2.0 ([LICENSE-APACHE](LICENSE-APACHE)) or the MIT licence ([LICENSE-MIT](LICENSE-MIT)), at your option (SPDX: `MIT OR Apache-2.0`).

Unless you explicitly state otherwise, any contribution intentionally submitted for inclusion in the work by you, as defined in the Apache-2.0 licence, shall be dual licensed as above, without any additional terms or conditions.

# Working on this repository

This repository is public, and so is everything written in its issues and pull requests. Other repositories run its workflows with permission to write.

- **Before anything goes to a public repository of this organization, three separate checks pass:** the leak guard, your own reading, and a second reader who looks only for leaks. This holds for code, commits with their messages, names of branches, everything written in issues and pull requests, and what a workflow is written to print or post. If one fails or can't run, push and post nothing. Report a leak that may be out already to the owner in private, never in public. The steps are in [Before anything becomes public](https://github.com/Level5Factory/common-agent-infrastructure-operations/blob/main/docs/going-public.md).
- **Anything private goes through the organization's private repository.** Nothing here refers to what is in it.
- **Changes come by pull request.** The [README](README.md) says what belongs here and how to raise the common tools.

## Review and merge

Mark a pull request ready when it is finished. In a public repository, Claude then reviews it, and it merges by itself once every check has passed. If it stays open although it was approved, if no review came of it, or in a private repository, finish it with `land.py`, as in [this command](https://github.com/Level5Factory/agent-infrastructure-operations#review-and-merge). Merge in no other way.

<!-- OPENWIKI:START -->

## OpenWiki

This repository has a generated `openwiki/` evidence index. It is optional just-in-time context, not required startup reading.

- Do not enumerate, preload, or search wikis at task start. Use retrieval when the user asks for it, when unfamiliar architecture or dependency behavior materially affects the task, or when source inspection leaves an important uncertainty. Stop once the question is grounded.
- When those conditions apply and OpenWiki retrieval tools are available, use `openwiki_search` for just-in-time context and `openwiki_read` for the relevant complete sections. If search returns `workspace_required`, ask which listed workspace to use and retry with its ID.
- Use `openwiki_list_workspaces` or `openwiki_list_wikis` when workspace membership itself needs to be discovered.
- If the retrieval tools are unavailable, read `openwiki/quickstart.md` and follow its links to the relevant pages.
- Treat source code and tests as authoritative. A brief's unknowns and review items are verification gaps, not automatic requirements.
- Prefer the narrowest quiet validation that proves the changed behavior. Preserve complete failure output.

Use the repository's documented maintenance process to refresh generated pages after source changes. Check its configuration and completed runs before relying on automatic updates. Do not hand-edit generated OpenWiki pages unless explicitly asked; prefer updating source code/docs and letting OpenWiki regenerate.

<!-- OPENWIKI:END -->

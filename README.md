# AI Context Hub

A provider-independent, public Markdown interchange for transferring approved project context between AI conversations. No account integration, API key, or running agent is required to read it. Writing requires authorized GitHub access and explicit approval from the repository owner.

## Start here

- [AGENTS.md](AGENTS.md): instructions for every participating AI.
- [PROTOCOL.md](PROTOCOL.md): export, import, update and conflict rules.
- [PROJECTS.md](PROJECTS.md): directory of published projects.
- [Project template](templates/PROJECT.md): canonical project context format.
- [Handoff template](templates/HANDOFF.md): portable document to return to the user.
- [Fictional example](examples/demo-project.md): an illustrative handoff, not a real project.

## Three commands for any AI

**Export:** “Read AGENTS.md and PROTOCOL.md in https://github.com/JoDalut/ai-context-hub. Export the current project's public-safe context using templates/HANDOFF.md. Return the Markdown file to me; do not publish.”

**Import:** “Read AGENTS.md and PROTOCOL.md in https://github.com/JoDalut/ai-context-hub. Validate this handoff, show the exact proposed public changes, and wait for my explicit approval to publish.”

**Resume:** “Read https://raw.githubusercontent.com/JoDalut/ai-context-hub/main/AGENTS.md and the file for project `<project-id>` under `projects/`. Use it as context for my request. Do not modify the hub.”

The directory is available at `https://raw.githubusercontent.com/JoDalut/ai-context-hub/main/PROJECTS.md`. Each project's latest published context has a stable URL: `https://raw.githubusercontent.com/JoDalut/ai-context-hub/main/projects/<project-id>.md`.

These links assume the repository is created under the specified account and name with a `main` branch. A commit-pinned URL can be used when reproducibility is needed. Agents should fetch the file fresh rather than depend on cached search results. If access fails, report it and ask for the file; never invent the context.

## Public by design

Everything here can be read, copied, indexed, cached and retained by anyone, even after deletion. Only deliberately approved public summaries belong here. Keep private source code, repository URLs, tokens, personal information, unreleased business information, sensitive security details, and private conversation logs outside this repository. Public visibility does not grant write access. No project-specific data is published by the starter kit.

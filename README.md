# AI Context Hub

A provider-independent, public Markdown interchange for transferring comprehensive, revisioned project context between AI conversations. No account integration, API key, or running agent is required to read it. Writing requires authorized GitHub access and explicit approval from the repository owner.

## Start here

- [AGENTS.md](AGENTS.md): instructions for every participating AI.
- [PROTOCOL.md](PROTOCOL.md): export, import, update and conflict rules.
- [PROJECTS.md](PROJECTS.md): directory of published projects.
- [COMPILER.md](COMPILER.md): optional lossless modular representation and manifest.
- [Project template](templates/PROJECT.md): canonical project context format.
- [Handoff template](templates/HANDOFF.md): portable document to return to the user.
- [Fictional example](examples/demo-project.md): an illustrative handoff, not a real project.

## Three commands for any AI

**Export:** “Read AGENTS.md and PROTOCOL.md in https://github.com/JoDalut/ai-context-hub. Export the full available project context using templates/HANDOFF.md, without a fixed word limit. Separate anything needing private transfer from the public publication candidate. Return the Markdown file to me; do not publish.”

**Import:** “Read AGENTS.md and PROTOCOL.md in https://github.com/JoDalut/ai-context-hub. Preserve all relevant facts and detail from the handoff and existing context, reconcile revisions, show the exact proposed public changes, and wait for my explicit approval to publish.”

**Resume:** “Read https://raw.githubusercontent.com/JoDalut/ai-context-hub/main/AGENTS.md and the file for project `<project-id>` under `projects/`. Read the full context and relevant linked evidence you can access. Use it to continue my requested work. Do not modify the hub unless I request it.”

The directory is available at `https://raw.githubusercontent.com/JoDalut/ai-context-hub/main/PROJECTS.md`. Each project's latest published context has a stable URL: `https://raw.githubusercontent.com/JoDalut/ai-context-hub/main/projects/<project-id>.md`.

These links assume the repository is created under the specified account and name with a `main` branch. A commit-pinned URL can be used when reproducibility is needed. Agents should fetch the file fresh rather than depend on cached search results. If access fails, report it and ask for the file; never invent the context.

## Public by design

Everything here can be read, copied, indexed, cached and retained by anyone, even after deletion. Detailed project documentation is welcome: architecture, implementation, code examples, filenames, decisions, tests, troubleshooting, plans, and public references may be included when suitable for public release. There is no protocol word or file-length target. Full private handoffs can be returned directly to the owner; public imports retain all approved details without arbitrary compression. Keep credentials and genuinely sensitive, confidential, or unauthorized material outside the public repository. Review the actual proposed public changes before publishing. Public visibility does not grant write access.

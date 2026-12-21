# Skills for GitHub Copilot

This repository contains 243 Agent Skills imported from the following Claude Code Skills marketplace packages:

- `engineering-skills` and `engineering-advanced-skills`
- `product-skills`, `marketing-skills`, `ra-qm-skills`, and `pm-skills`
- `c-level-skills`, `business-growth-skills`, and `finance-skills`
- `pw`, `self-improving-agent`, `karpathy-coder`, and `grill-me`

Skills are stored in `.github/skills/<skill-name>/SKILL.md`, with their bundled reference files and scripts. Copilot loads a skill when it is relevant to a task. See [GitHub's Agent Skills documentation](https://docs.github.com/en/copilot/concepts/customizations/agent-skills).

The import is based on [`alirezarezvani/claude-skills`](https://github.com/alirezarezvani/claude-skills) at revision `40b19f35dbeb989f87fae219f700cbc7af635a61`. See [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md) for attribution and license.

Claude Code-specific plugin metadata, slash commands, lifecycle hooks, and MCP configuration are not included; these do not automatically transfer to Copilot.

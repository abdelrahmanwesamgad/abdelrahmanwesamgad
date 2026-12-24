# Abdelrahman Gad

I work on one problem: code that can run on a developer's machine before they decide to run it. Editor tasks, install scripts, agent hooks, MCP servers. Self-taught, based in Saudi Arabia.

## Tools

| Tool | What it does |
|---|---|
| [agentaudit](https://github.com/abdelrahmanwesamgad/agentaudit) | Checks a repository before you open it: auto-run tasks, disguised scripts, risky hooks and MCP servers, exposed keys. Runs nothing. |
| [postscan](https://github.com/abdelrahmanwesamgad/postscan) | Flags risky npm install scripts before you approve them. Its README lists what it was tested on and what it can't detect. |
| [scrubrun](https://github.com/abdelrahmanwesamgad/scrubrun) | Runs a command and removes the secrets you registered from its output, even as base64, hex or reversed. Tested with 44 bypass attempts: 35 blocked, 2 skipped, 7 documented leaks it cannot stop. |
| [agent-undo](https://github.com/abdelrahmanwesamgad/agent-undo) | Snapshots a project around an AI agent and restores it. |

Rust, MIT, tested on macOS and Linux.

## Research

- [Fonts that are not fonts](https://github.com/abdelrahmanwesamgad/fake-font-tasks): 51 of 287 sampled public repositories were set to run a script disguised as a font when the folder is opened and trusted. The trick was already known; this adds a December 2026 snapshot and 23 file hashes.

## Security fixes in other projects

- [mcpproxy-go #2412](https://github.com/smart-mcp-proxy/mcpproxy-go/pull/2412): fixed six places the maintainer had listed where OAuth codes could reach logs and errors. The maintainer added a follow-up commit for a case my fix missed
- [openmagpie #258](https://github.com/obris-dev/openmagpie/pull/258): a small CI fix for shell injection through branch names

## How I work

AI agents, mainly Claude Code, do most of the coding, searching and code reading. I set the goals and answer for what is published under my name. Vulnerabilities go to maintainers privately first.

In December 2026 I opened far too many AI-assisted pull requests in a few days, including translations into languages I can't read. Some maintainers marked them as spam, and they were right.

Found a problem in one of my tools? Use "Report a vulnerability" on that repo's Security tab.

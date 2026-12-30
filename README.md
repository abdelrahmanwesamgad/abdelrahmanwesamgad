# Abdelrahman Gad

Abdelrahman Gad (Abdelrahman Wesam Gad) is the founder of [Leonis](https://tryleonis.com) and a security researcher. He builds robots, software and free security tools.

The best places to start are [agentaudit](https://github.com/abdelrahmanwesamgad/agentaudit), which checks a repository before you open it, and [The Dog](https://abdelrahmangad.com/projects/the-dog-quadruped), a large four-legged robot based on James Bruton's OpenDog. More on [abdelrahmangad.com](https://abdelrahmangad.com).

I work with a team of AI agents and publish most of what we make.

<a href="https://github.com/abdelrahmanwesamgad/vesper"><img src="https://raw.githubusercontent.com/abdelrahmanwesamgad/vesper/main/docs/draw.png" width="640" alt="A sun, a sailing boat and a hot-air balloon that Vesper drew and labelled on a Mac desktop"></a>

## What I've built

| Project | What it does |
|---|---|
| [agentaudit](https://github.com/abdelrahmanwesamgad/agentaudit) | Checks a repository before you open it: auto-run tasks, disguised scripts, risky hooks and exposed keys. Runs nothing. |
| [Vesper](https://github.com/abdelrahmanwesamgad/vesper) | Talk to your computer and watch it work. It clicks, types, writes and draws on your screen. Mac, Windows and Linux, in twelve languages. The picture above is its work. |
| [Corvus](https://github.com/abdelrahmanwesamgad/corvus) | One memory for all your AI agents. Tell Claude something once, and Codex and Antigravity can look it up. |
| [Leonis](https://tryleonis.com) | My company: business software where AI answers customers for small businesses. |

Smaller tools: [postscan](https://github.com/abdelrahmanwesamgad/postscan) flags risky npm install scripts, [scrubrun](https://github.com/abdelrahmanwesamgad/scrubrun) removes stored secrets from command output (with [known limits](https://github.com/abdelrahmanwesamgad/scrubrun)), [agent-undo](https://github.com/abdelrahmanwesamgad/agent-undo) restores a project after an AI agent, and [nightshift](https://github.com/abdelrahmanwesamgad/nightshift) runs Claude Code overnight.

## Research

[51 projects set up to run a hidden script when you open the folder](https://abdelrahmangad.com/blog/fonts-that-are-not-fonts/) ([data and rules](https://github.com/abdelrahmanwesamgad/fake-font-tasks)): 51 of 287 sampled public repositories were configured to run a script disguised as a font when you open and trust the folder and allow automatic tasks. The trick was already known; this adds a December 2026 snapshot and 23 file hashes.

## Security

[My checkers compared with three known ones](https://github.com/abdelrahmanwesamgad/repo-check-comparison), on public test cases, with the cases where mine lose. [Threat model](https://github.com/abdelrahmanwesamgad/agentaudit/blob/main/THREAT-MODEL.md) for opening a stranger's project with an AI agent.

I have done security research since 2024, and made it my main focus in 2026. [What I do, what I found and how I report](https://abdelrahmangad.com/security). Fixes merged in other projects (the first three were already public issues, reported by others):

- [mcpproxy-go #2412](https://github.com/smart-mcp-proxy/mcpproxy-go/pull/2412): OAuth login codes no longer reach logs and error messages, in four places from a list the maintainer had published. The maintainer added a follow-up commit for a case my fix missed.
- [KiroCrew #58147](https://github.com/kirodotdev/KiroCrew/pull/58147): another local process can no longer receive the sign-in callback over IPv6.
- [Acode #3367](https://github.com/Acode-Foundation/Acode/pull/3367): choosing FTPS on Android really uses TLS. The maintainer added fixes for the data transfers. Sent from my second account.
- [openmagpie #258](https://github.com/obris-dev/openmagpie/pull/258): a small CI fix for shell injection through branch names.

Other pull requests are mostly ordinary bug fixes, drafted with AI: [all of them, merged or not](https://github.com/search?q=author%3Aabdelrahmanwesamgad+is%3Apr+-user%3Aabdelrahmanwesamgad&type=pullrequests). The number of merged ones, counted every hour, is on [my site](https://abdelrahmangad.com). My second account is [@Abdelrahmanwesam-gad](https://github.com/Abdelrahmanwesam-gad).

## How I work

AI agents, mainly Claude Code, do most of the coding, searching, code reading and drafting of texts. I set the goals and answer for what is published under my name. Found a security problem in one of my tools? Use "Report a vulnerability" on that project's Security tab.

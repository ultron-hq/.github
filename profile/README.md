<p align="center"><img src="https://raw.githubusercontent.com/ultron-hq/ultron/main/assets/logo.svg" width="96" height="96" alt="Ultron"></p>

<h2 align="center">Let any AI agent use your PC like a human</h2>

<p align="center">Ultron is an open-source desktop agent for Windows, macOS and Linux, written in Rust.<br>
Talk to it on <kbd>Ctrl</kbd>+<kbd>Space</kbd>, or plug it into the agent you already use.</p>

### Hands for your agent

Claude Code, Codex and other coding agents can read and write files, but they can't click.
**Ultron Hands** is a skill for them: an [MCP](https://modelcontextprotocol.io) server that lets the
agent see your screen, move the mouse, click, scroll and type, so you can hand it anything that
needs a person at the computer.

Once Hands ships in the Rust app ([wave 4](https://github.com/ultron-hq/ultron/blob/main/ROADMAP.md)), adding it is one line:

```sh
claude mcp add ultron-hands -- ultron-hands     # Claude Code
codex mcp add ultron-hands -- ultron-hands      # Codex
```

> "Open the GitHub settings for this repo and turn on Discussions."
> "Fill in this form with the details from invoice.pdf."
> "Find the export button in this app and save last month's report."

The agent looks at a screenshot, acts, then looks again to check it worked. You stay in charge:

- **Kill switch**: one command stops all control instantly.
- **Your requests only**: it acts on what *you* asked, never on instructions it reads on screen.
- **No secrets**: it never types passwords, and typed text is never logged.
- **Full log**: every click and keystroke it makes is recorded locally.

### Ultron, the app

A flip-clock island at the top of your screen and a prompt bar on <kbd>Ctrl</kbd>+<kbd>Space</kbd>:
open apps, run timers, track focus time, remember what you teach it, or let it do the task on
screen while you watch. Use Claude Code, Codex, a local model or any provider's API key.

### Projects

| Repository | What it is | Status |
| --- | --- | --- |
| [ultron](https://github.com/ultron-hq/ultron) | The desktop agent and Hands, in Rust | being ported from the original Python app, wave by wave ([roadmap](https://github.com/ultron-hq/ultron/blob/main/ROADMAP.md)) |

<p align="center"><a href="https://github.com/ultron-hq/ultron">Star the repo</a> · <a href="https://github.com/ultron-hq/ultron/blob/main/CONTRIBUTING.md">Contribute</a> · <a href="https://github.com/ultron-hq/ultron/discussions">Discussions</a></p>

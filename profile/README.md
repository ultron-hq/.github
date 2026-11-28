<p align="center"><img src="https://raw.githubusercontent.com/ultron-hq/openhud/main/assets/logo.svg" width="96" height="96" alt="OpenHUD"></p>

<h2 align="center">The heads-up display for AI agents</h2>

<p align="center"><b>OpenHUD</b> lets Claude Code, Codex, Cursor or any MCP agent see your screen, move the mouse and type,<br>
so it can do anything that needs a person at the computer, or teach you how while you click.</p>

<p align="center"><a href="https://openhud.ai">Website</a> · <a href="https://openhud.ai/docs">Docs</a> · <a href="https://github.com/ultron-hq/openhud">GitHub</a> · <a href="https://github.com/ultron-hq/openhud/releases/latest">Download</a> · <a href="https://discord.gg/32uFQ8PUQB">Discord</a></p>

### Install

| | |
| --- | --- |
| **macOS** (the app) | `curl -fsSL https://openhud.ai/mac.sh \| sh` |
| **Windows** | `irm https://openhud.ai/install.ps1 \| iex` |
| **Linux** | `curl -fsSL https://openhud.ai/install.sh \| sh` |

Setup connects Claude Code, Codex, Cursor, VS Code, Windsurf, Claude Desktop and Gemini CLI. On a Mac you allow it once, for OpenHUD, and every AI app works through it.

### Three skills

| | |
| --- | --- |
| `/openhud` | Do it for me: forms, settings, apps without an API |
| `/openhud-teach` | Show me how: a glowing box on each button while you click |
| `/openhud-post` | Post on X, LinkedIn, Threads or Bluesky from your own browser |

You always see it working (an orange frame and a tag by the pointer), and `openhud stop` halts it at once.

Fair source (FSL-1.1-ALv2): free to use at home and at work, Apache-2.0 after two years. Written in Rust. [Contributions welcome](https://github.com/ultron-hq/openhud/blob/main/CONTRIBUTING.md).

<p align="center"><img src="assets/icon.png" width="96" alt="DeskTraverse icon"></p>

# DeskTraverse skills

Skills that teach AI assistants to work well on **your own computer** through [DeskTraverse](https://mcp.lbdigitalworks.pl/download) — the remote MCP server that connects Claude, ChatGPT and Gemini to Windows, macOS and Linux while you run the DeskTraverse agent there.

The DeskTraverse connector gives the assistant the tools (files, terminal, Excel, PDF, websites in your browser, screen). These skills give it the know-how: which tool to pick, what to check first, when to stop and ask, and how to keep every change reversible.

| Skill | What it helps with |
| --- | --- |
| [`desktraverse-overview`](plugins/desktraverse/skills/desktraverse-overview/SKILL.md) | Picking the right tool, sessions, safety settings, undo, limits |
| [`excel-and-reports`](plugins/desktraverse/skills/excel-and-reports/SKILL.md) | Analysing Excel and CSV files, writing workbooks and PDF reports with charts |
| [`computer-health-check`](plugins/desktraverse/skills/computer-health-check/SKILL.md) | Disk, memory, startup apps, uptime and battery, with cleanups only after approval |
| [`file-organizer`](plugins/desktraverse/skills/file-organizer/SKILL.md) | Sorting Downloads or the Desktop, bulk renames, duplicates — plan first, undo any time |
| [`screen-automation`](plugins/desktraverse/skills/screen-automation/SKILL.md) | Websites in your own Chrome or Edge through the browser extension, and apps with no files or command line through screenshots, mouse and keyboard |
| [`server-over-ssh`](plugins/desktraverse/skills/server-over-ssh/SKILL.md) | Checking and managing a VPS or server with the SSH keys already on your computer |
| [`first-run-help`](plugins/desktraverse/skills/first-run-help/SKILL.md) | Setup, approving a session, and fixing "computer offline" and similar problems |

## Install

### Claude Code

```
/plugin marketplace add LBDigitalWorksPL/desktraverse-skills
/plugin install desktraverse@desktraverse
```

The plugin adds the skills and the DeskTraverse connector (`https://mcp.lbdigitalworks.pl/mcp`). Sign in when Claude Code asks.

### Claude (claude.ai and the desktop app)

1. Add DeskTraverse as a custom connector with the URL `https://mcp.lbdigitalworks.pl/mcp`.
2. Download the `.skill` files from the [latest release](https://github.com/LBDigitalWorksPL/desktraverse-skills/releases/latest) and upload them where you manage skills in Claude's settings, or zip a folder from `plugins/desktraverse/skills/` yourself.

### ChatGPT

The skills are included in the DeskTraverse plugin in the ChatGPT app directory.

### Other assistants

Each skill is a plain `SKILL.md` file. Any assistant that supports Agent Skills can load the folders in `plugins/desktraverse/skills/`.

## Before you start

Install and start the DeskTraverse agent on your computer and approve the session there — see [mcp.lbdigitalworks.pl/download](https://mcp.lbdigitalworks.pl/download). The assistant can reach only computers connected to your account, only while the agent is running, and only within the folders and commands you allow.

## License

The skills and plugin files in this repository are MIT licensed. The DeskTraverse agent and service are proprietary and are not included here.

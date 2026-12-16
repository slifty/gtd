# OmniFocus GTD Guidebook

Your personal reference for maintaining a low-friction productivity system.

## How to Use This Directory

**Come here when you need to:**
- Remember how to think about your system
- Follow a process (daily review, weekly review, onboarding)
- Get unstuck when overwhelmed
- Add or change something in your system
- Ask Claude for help (it reads AGENTS.md to understand your setup)

---

## Setup: OmniFocus MCP Integration

This repo includes an MCP server that lets Claude directly create, edit, and query OmniFocus tasks — no copy-pasting instructions.

**Prerequisites:** macOS with OmniFocus installed, [Node.js](https://nodejs.org/) (v18+), [Claude Code](https://code.claude.com)

**Setup:** The MCP server is already configured in `.mcp.json`. Just make sure Node.js is installed (`node --version`), then restart Claude Code in this directory and approve the `omnifocus` server when asked. It starts automatically after that.

The server version is pinned in `.mcp.json` so tool behavior doesn't change unexpectedly. To upgrade, change the version there and restart Claude Code.

**What this enables:**
- "Add a task to check the GitHub backlog for Acme Corp" — Claude creates it directly in OmniFocus
- "Show me everything due this week" — Claude queries OmniFocus and shows results
- "Mark that task complete" — Claude edits items in place

If you don't have Node.js installed, Claude still works — it just gives you instructions to follow manually instead of doing it directly.

---

## Quick Navigation

### I need to...

| Do this... | Go here |
|------------|---------|
| **Do my morning planning** | [RECIPES.md → Morning Planning](docs/RECIPES.md#morning-planning) |
| **Do my weekly review** | [RECIPES.md → Weekly Review](docs/RECIPES.md#weekly-review) |
| **Add a new client/project** | [RECIPES.md → Onboarding](docs/RECIPES.md#onboarding-a-new-client) |
| **Get unstuck / overwhelmed** | [WHEN-STUCK.md](docs/WHEN-STUCK.md) |
| **Remember why I set it up this way** | [PHILOSOPHY.md](docs/PHILOSOPHY.md) |
| **See the system structure** | [STRUCTURE.md](docs/STRUCTURE.md) |
| **Set up from scratch** | [INITIAL-SETUP.md](docs/INITIAL-SETUP.md) |

---

## File Guide

```
gtd/
├── README.md                  ← You are here
├── AGENTS.md                  # Instructions for Claude
└── docs/
    ├── PHILOSOPHY.md          # Core principles and rationale
    ├── STRUCTURE.md           # Folders, projects, tags, perspectives
    ├── RECIPES.md             # Step-by-step procedures
    ├── ROUTINES.md            # Daily and weekly rhythms
    ├── WHEN-STUCK.md          # Overwhelm recovery protocols
    └── INITIAL-SETUP.md       # One-time setup instructions
```

| File | Purpose |
|------|---------|
| [PHILOSOPHY.md](docs/PHILOSOPHY.md) | Core principles. Why the system works this way. |
| [STRUCTURE.md](docs/STRUCTURE.md) | What exists: folders, projects, tags, perspectives. |
| [RECIPES.md](docs/RECIPES.md) | Step-by-step procedures: daily review, weekly review, onboarding. |
| [ROUTINES.md](docs/ROUTINES.md) | Daily and weekly rhythms. What to do and when. |
| [WHEN-STUCK.md](docs/WHEN-STUCK.md) | Overwhelm recovery. Quick wins, context switching, movement. |
| [INITIAL-SETUP.md](docs/INITIAL-SETUP.md) | One-time setup instructions. |
| [AGENTS.md](AGENTS.md) | Instructions for Claude. Helps AI understand your system. |

---

## The One-Sentence Summary

**OmniFocus is your hub for next actions across all life areas; details live elsewhere; every project is a simple to-do list; when stuck, do any small thing.**

---

## Ask Claude

This directory is designed to work with Claude. When you have questions:

1. Open this directory in Claude Code
2. Ask your question — Claude will read AGENTS.md and understand your system
3. Claude can help with: troubleshooting, process questions, system evolution, adding new things

Example questions:
- "How should I handle a new client project?"
- "I haven't done a weekly review in 3 weeks, how do I catch up?"
- "Should I create a tag for X?"
- "I'm feeling overwhelmed, what should I do?"

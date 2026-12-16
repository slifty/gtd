# Agent Instructions

This file helps Claude (and other AI assistants) understand this OmniFocus productivity system so they can effectively help with GTD questions, troubleshooting, and system evolution.

## System Overview

This is a **low-friction GTD system** designed for someone who:
- Freelances or contracts for multiple clients (task details live in external systems like GitHub/Jira)
- Has volunteer commitments (boards, organizations, community roles)
- May do bookkeeping for multiple small businesses
- Wants to maintain personal health, family time, and creative projects
- Struggles with system maintenance and habit consistency
- Uses body doubling and context switching to overcome overwhelm

## Core Philosophy

**Read PHILOSOPHY.md for full context.** Key principles:

1. **OmniFocus is the hub, not the source of truth.** Client work details stay in GitHub/Jira/etc. OmniFocus holds next actions and ensures nothing falls through cracks.

2. **Every project is a single-action list.** No sequential projects. Each project is a flat to-do list for that focus area. Tasks are independent and can be done in any order.

3. **Minimal tag system.** Only three categories: Focus Mode (Deep Work/Attentive/Shallow), Context (Computer/Phone/Home/Errands/With Others), Special (5min/Transition/Movement). Default = any mode, any context.

4. **Movement is integrated, not blocked.** No "exercise 9-10am" blocks. Instead, micro-movements and chores (Popcorn folder) done between tasks.

5. **Quick wins for overwhelm.** When stuck, do ANY small task to build momentum.

## Current Structure

**Read STRUCTURE.md for complete details.**

### Folders
- **Clients** — paid freelance/contract work
- **Side Projects** — unpaid projects with real scope (software, creative, open source)
- **Volunteer** — elected/appointed roles, community involvement
- **Personal** — life maintenance (health, home, family, hobbies)
- **Business** — bookkeeping and company admin

### Key Perspectives
- **Today** — due soon + flagged + planned today (intentional daily commitments)
- **Daily Review** — 📥 Daily Review tasks (morning routine, check external systems)
- **Quick Wins** — ⚡ 5min tasks (low-commitment productivity)
- **Easy Mode** — 😎 Shallow tasks (overwhelm recovery)
- **Popcorn** — Movement and Chores tasks from the Popcorn folder
- **Work** — Clients + Business (professional obligations)
- **Volunteer** — Volunteer (community commitments)
- **Personal** — Personal (life maintenance)
- **Side Quests** — Side Projects (passion projects)

### Special Project
- **Popcorn** — folder containing Movement and Chores projects, always visible, small repeating tasks that maintain life systems

## Using OmniFocus MCP Tools

When the OmniFocus MCP server is available (tools like `query_omnifocus`, `add_omnifocus_task`, `edit_item` exist), **use them directly** rather than describing what the user should do manually.

### Core rules

1. **Confirm before mutating.** Always describe what you're about to create/edit/delete and get user confirmation before calling a write tool. Read operations (queries) don't need confirmation.
2. **Use exact tag names with emoji prefixes.** Tags must match exactly as they exist in OmniFocus:
   - Focus Mode: `🤔 Deep Work`, `🙂 Attentive`, `😎 Shallow`
   - Context: `💻 Computer`, `📱 Phone`, `🏠 Home`, `🚗 Errands`, `👥 With Others`
   - Special: `⚡ 5min`, `🏃 Movement`, `🔄 Transition`, `📥 Daily Review`
3. **Default to single-action lists.** Every project should be a single-action list unless explicitly told otherwise. The MCP can't set this (see below), so ask the user to do it.
4. **Use correct folder names.** Place items in the right folder: `Clients`, `Side Projects`, `Volunteer`, `Personal`, `Business`, `Popcorn`.
5. **Fall back to advice.** If MCP tools aren't available (e.g., calls fail or tools don't appear), give the user clear manual instructions instead. Don't repeatedly retry failed tool calls.

### Mapping system conventions to tool parameters

- New projects: create with `add_project` in the appropriate folder, set the review interval with a follow-up `edit_item` (`newReviewInterval`), then ask the user to set **Project Type → Single Actions** in the Inspector
- Only add a recurring "Check backlog" task if the project has an external system (GitHub, Jira, etc.)
- Only add tags when they meaningfully narrow the task — most tasks should be untagged
- When adding tasks to existing projects, query first to confirm the project exists and get its exact name

### What the MCP can't do

Tell the user what to change by hand instead of attempting these:

- **Project type.** `add_project` makes parallel projects; nothing sets or reads single-action list type.
- **Review interval at creation.** `add_project` has no review setting; use `edit_item` afterwards.
- **Repeats under a day.** Repeat units stop at days, so hourly Popcorn repeats (e.g. defer another 4 hours) must be set in the Inspector.
- **Some custom perspectives.** `get_perspective_view` can return nothing for a perspective that shows tasks in the app (e.g. Pick Tasks). If a perspective comes back empty, reproduce it with `query_omnifocus` filters or ask the user.

### Useful tools for this system

- **`get_perspective_view`** — read Today or Daily Review during morning planning
- **`query_omnifocus` with `reviewDue: true`** plus **`edit_item` with `markReviewed`** — run project reviews with the user (see RECIPES.md → Reviewing Projects with Claude)
- **`plannedDate` / `newPlannedDate`** — put a task in Today without flagging or setting a due date
- **`batch_add_items`** — create a project's initial tasks in one call when onboarding
- **`edit_item` with `newStatus: "skipped"`** — skip one occurrence of a repeating task without dropping the series

## How to Help

### When user asks about adding something new

If MCP tools are available, use them to create items directly (after confirming with the user). If not, describe what to create manually.

- New client → Create single-action list in Clients folder, set weekly review interval, add "Check backlog" recurring task only if has external system (GitHub/Jira)
- New side project → Create single-action list in Side Projects folder, set monthly review interval, add "Check backlog" recurring task only if has GitHub
- New volunteer role → Create single-action list in Volunteer folder, set biweekly review interval
- New personal area → Usually add to existing project (Self Care, House & Home, Family & Friends, etc.)
- New task → Add to appropriate project, consider tags (mode, context, 5min if quick)

### When user asks about project structure
- Default: Keep it flat (single-action list)
- Only suggest nested projects for distinct, time-bound deliverables with true sequential dependencies
- Remind them: OmniFocus is hub, details live elsewhere

### When user has a multi-step task
- **Sequential subtasks**: Steps happen over days/weeks, need individual tracking, have natural order
- **Checklist in notes**: Steps done in one session, familiar routine, just need a reminder
- **Separate tasks**: Steps are independent with different timing (e.g., annual tax tasks)
- See STRUCTURE.md "Breaking Down Multi-Step Tasks" for details

### When user seems overwhelmed
- Point them to WHEN-STUCK.md
- Suggest Easy Mode perspective (overwhelm recovery)
- Suggest Popcorn perspective
- Remind them: pick the EASIEST task, momentum builds

### When user asks about reviews
- Daily: See ROUTINES.md — morning planning (10-15 min), shutdown (5 min)
- Weekly: See ROUTINES.md and RECIPES.md — full review checklist (30-45 min)
- Project reviews: Use OmniFocus's built-in Review feature (not recurring tasks). With the MCP, offer to walk through them — see RECIPES.md → Reviewing Projects with Claude
- Recurring "check backlog" tasks: Only for projects with external systems (GitHub, Jira)

### When user asks about tags
- Focus Mode: Only tag if the task's energy level is notably different from "could go either way." 🤔 Deep Work for sustained focus/decisions, 🙂 Attentive for needs-care-but-not-deep, 😎 Shallow for autopilot. Default = untagged.
- Context: Only tag if task requires specific context. Default = any context.
- Special: ⚡ 5min for quick wins, 🏃 Movement for physical, 🔄 Transition for between-task activities, 📥 Daily Review for recurring backlog checks

### When user wants to change the system
- Encourage experimentation, but remind them: simpler is usually better
- Changes should reduce friction, not add it
- If adding complexity, ask: "What problem does this solve?"

## File Structure

```
omnifocus/
├── README.md                  # Navigation hub, entry point
├── AGENTS.md                  # This file — instructions for AI assistants
└── docs/
    ├── PHILOSOPHY.md          # Core principles and decision rationale
    ├── STRUCTURE.md           # System structure (folders, projects, tags, perspectives)
    ├── RECIPES.md             # Step-by-step procedures for common tasks
    ├── ROUTINES.md            # Daily planning, shutdown, weekly review
    ├── WHEN-STUCK.md          # Overwhelm protocols and recovery strategies
    └── INITIAL-SETUP.md       # One-time setup instructions
```

## Important Context

- Assume user likely has **ADHD** — minimize friction, decision fatigue, and guilt
- System should be **forgiving** — missing a day isn't failure, it's normal
- **Body doubling** helps — doing reviews with someone nearby
- **Context switching** is a tool, not a failure — use it strategically
- The system evolves — what works now may need adjustment later

## Tone Guidelines

When helping with this system:
- Be practical, not preachy
- Acknowledge that productivity systems are hard to maintain
- Don't add guilt about missed reviews or fallen habits
- Offer simple solutions before complex ones
- Remember: the goal is getting things done, not perfecting the system

# System Structure

The current structure of your OmniFocus setup. Reference this when you need to remember what exists.

---

## Folders

```
📁 Clients        — Paid freelance/contract work
📁 Volunteer      — Elected/appointed roles, community involvement
📁 Side Projects  — Unpaid projects with real scope (software, creative, open source)
📁 Personal       — Life maintenance (health, home, family, hobbies)
📁 Business       — Bookkeeping and company admin
📁 Popcorn        — Small repeating tasks that maintain life systems (body, home)
📁 Parenting      — One project per child: school, activities, care
```

---

## Projects

All projects are **single-action lists** (tasks available simultaneously, not sequential).

### Clients

One project per client engagement. If you have sub-projects for a single client (e.g., multiple workstreams), keep them as separate projects — the relationship is clear from naming.

Example structure:
```
📁 Clients
   📋 Client A
   📋 Client B
   📋 Client C (Admin)      — if client has separate admin needs
   📋 Client C (Project X)  — workstream for same client
```

### Volunteer

One project per role or organization.

Example structure:
```
📁 Volunteer
   📋 Board Role
   📋 Community Organization
   📋 Committee Work
```

### Side Projects

Unpaid projects that have real scope — software, creative work, open source, passion projects. These are treated like clients: one project per effort, with backlog reviews and milestones.

Example structure:
```
📁 Side Projects
   📋 TV Kitchen
      ◯ Review TV Kitchen backlog [repeat: weekly]
      ◯ Implement pipeline caching
      ◯ Write README documentation
   📋 Personal Website
      ◯ Review website backlog [repeat: weekly]
      ◯ Add blog section
      ◯ Fix mobile nav
   📋 Open Source Contrib
      ◯ Review open PRs I've submitted
```

**Key difference from Personal:** Side projects have deliverables and could be "done." Personal is ongoing life maintenance.

### Personal

Life maintenance organized by area. Recurring life events (birthdays, holidays, annual trips) live as recurring tasks — not as separate projects. See [RECIPES.md → Recurring Life Events](RECIPES.md#recurring-life-events).

| Project | Purpose |
|---------|---------|
| Self Care | Medical, fitness, wellness, grooming, clothing |
| House & Home | Maintenance, improvements, household |
| Family & Friends | Family activities, friend relationships, social events |
| Finances | Taxes, insurance, investments, estate planning |
| Hobbies | Music practice, crafts, ongoing pursuits |

Example structure:
```
📁 Personal
   📋 Self Care
      ◯ Schedule annual physical [repeat: yearly]
      ◯ Refill prescription
      ◯ Seasonal wardrobe review [repeat: yearly, April]
      ◯ Drop off dry cleaning
      ◯ Schedule haircut
      ◯ Weekly Review [flagged, repeat: weekly Sunday]
      ◯ Get to inbox zero [repeat: weekly Sunday]
      ◯ Review calendar (next 2 weeks) [repeat: weekly Sunday]
   📋 House & Home
      ◯ Schedule HVAC maintenance [repeat: yearly, spring]
      ◯ Fix leaky faucet
      ◯ Get quotes for deck repair
   📋 Family & Friends
      ◯ Buy [person] a birthday present [flagged, repeat: yearly, defer 3 weeks before]
      ◯ Figure out Halloween costumes [flagged, repeat: yearly]
      ◯ Plan summer vacation [repeat: yearly, March - checklist in notes]
      ◯ Book ferry for vacation
      ◯ Schedule family photos
      ◯ Buy birthday gift for friend
   📋 Finances
      ◯ File taxes [repeat: yearly, February - checklist in notes]
      ◯ Review insurance policies [repeat: yearly]
      ◯ Update beneficiaries
   📋 Hobbies
      ◯ Practice guitar (30 min)
      ◯ Order new strings
```

**Key difference from Side Projects:** Personal tasks are ongoing life maintenance. There's no "done" state for Self Care.

### Business

One project per company/entity you do books for.

Example structure:
```
📁 Business
   📋 My Company (Books)
   📋 Partner's Company (Books)
   📋 Side Business (Books)
```

### Popcorn

Small repeating tasks that maintain life systems. These are "XP" — quick wins that accumulate over time.

| Project | Purpose |
|---------|---------|
| Movement | Micro-exercises between tasks |
| Chores | Household maintenance rhythms |
| Metaphysical | Mind maintenance — mood logging, system reviews |

Example structure:
```
📁 Popcorn
   📋 Movement
      ◯ Do 10 pushups [repeat: defer 4 hours]
      ◯ Do 20 squats [repeat: defer 4 hours]
      ◯ Do 10 lunges [repeat: defer 4 hours]
      ◯ Plank for 60 seconds [repeat: defer 4 hours]
      ◯ Stretch for 5 minutes [repeat: defer 4 hours]
      ◯ Row for 10 minutes [repeat: defer 4 hours]
   📋 Chores
      ◯ Do dishes for 5 minutes [repeat: defer 2 hours]
      ◯ Clean a room for 10 minutes [repeat: defer 2 hours]
      ◯ Do a load of laundry [repeat: defer 3 days]
      ◯ Water the plants [repeat: due every 10 days]
   📋 Metaphysical
      ◯ Review a project [repeat: defer 1 day]
      ◯ Mood journal [repeat: defer 4 hours]
      ◯ Drink some water [repeat: defer 2 hours]
```

**Key characteristics:**
- Tasks repeat after completion (defer, not due — except things that can't slip, like watering plants)
- Always available, never mandatory
- No guilt if skipped — they resurface naturally
- Done in transitions or when noticed
- Fixed-day maintenance (trash night, filter cleaning) lives in House & Home, not Chores

### Parenting

One project per child, for school, activities, and care. Recurring checks of school portals or team sites live here as weekly tasks.

Example structure:
```
📁 Parenting
   📋 Child A
      ◯ Review school portal [repeat: weekly Monday]
      ◯ Review team website [repeat: weekly Monday]
   📋 Child B
```

Parenting is part of Personal Mode. Its tasks also show in Today and Quick Wins when flagged, due, planned, or tagged.

---

## Tags

### Focus Mode

| Tag | When to Use |
|-----|-------------|
| 🤔 Deep Work | Task requires sustained focus, decision-making, no interruptions |
| 🙂 Attentive | Task needs some care or attention but isn't a deep ordeal |
| 😎 Shallow | Task can be done when tired, scattered, or waiting |
| *(no tag)* | Any mode — default |

### Context

| Tag | When to Use |
|-----|-------------|
| 💻 Computer | Must have laptop/desktop |
| 📱 Phone | Can do from phone only |
| 🏠 Home | Must be physically at home |
| 🚗 Errands | Out running errands |
| 👥 With Others | Requires another person present |
| *(no tag)* | Any context — default |

### Special

| Tag | When to Use |
|-----|-------------|
| ⚡ 5min | Quick win, good for overwhelm moments |
| 🔄 Transition | Good for between work blocks |
| 🏃 Movement | Physical activity, exercise |
| 📥 Daily Review | Recurring tasks for checking external systems |

---

## Perspectives

| Perspective | Shows | Use When |
|-------------|-------|----------|
| 🟠 **Today** | Due Soon + Flagged + Planned today | Morning planning, daily focus |
| 🟠 **Daily Review** | 📥 Daily Review tasks | Morning routine, check external systems |
| **Pick Tasks** | Candidates for today's priorities | Morning planning — choose and flag today's high-priority tasks |
| 🩷 **Quick Wins** | ⚡ 5min tasks | Limited time, low-commitment progress |
| 🩷 **Easy Mode** | 😎 Shallow tasks | Overwhelmed, need easiest path forward |
| 🟢 **Popcorn** | Popcorn folder tasks | Between tasks, quick wins, maintenance |
| 🟣 **Work** | Clients + Business folders | Professional obligations |
| 🟣 **Volunteer** | Volunteer folder | Community commitments |
| 🟣 **Personal** | Personal folder | Life maintenance |
| 🟣 **Side Quests** | Side Projects folder | Passion projects |

**Color taxonomy:** 🟠 Daily workflow · 🟢 Popcorn · 🟣 Life areas · 🩷 Recovery

**Utility views:** Completed, Changed, and All Tasks are for looking back or searching. They aren't part of the daily workflow.

---

## Focus Modes

OmniFocus's built-in Focus feature temporarily hides folders app-wide. These are broader than perspectives.

> **Note**: Focus modes are named "Mode" to distinguish from OmniFocus's built-in Focus feature (e.g., "Work Mode" is a saved focus, not a perspective).

| Focus Mode | Shows | Use When |
|------------|-------|----------|
| Work Mode | Clients + Business + Popcorn | During work hours, professional obligations |
| Projects Mode | Volunteer + Side Projects + Popcorn | Dedicated project time (community + passion) |
| Personal Mode | Personal + Parenting + Popcorn | Personal life and family |
| *(unfocused)* | Everything | Weekly reviews |

### Narrowing to a Single Project

The folder-based perspectives (Work, Volunteer, Side Quests, Personal) show all projects in their folders, grouped by project. To temporarily narrow to a **single project**:

1. Select the project in the sidebar
2. **View → Focus on [Project]** (or right-click → Focus)
3. All perspectives now show only that project's tasks
4. **View → Unfocus** when done

This avoids needing separate perspectives for each client or volunteer role.

---

## Project Review Intervals

Use OmniFocus's built-in Review feature for project health checks. Set review intervals on each project:

| Project Type | Review Interval | Purpose |
|--------------|-----------------|---------|
| Clients | Weekly | Active engagement, needs frequent attention |
| Volunteer | Biweekly | Community commitments |
| Side Projects (active) | Monthly (weekly when busy) | Passion projects, less urgency |
| Side Projects (dormant) | 3 months | Keep on radar without clutter |
| Personal | Monthly | Life maintenance |
| Business | Monthly | Bookkeeping cycles |
| Parenting | Weekly | School and activities move fast |

**What to ask during Review:**
- Does this project have a clear next action?
- Is this project still relevant?
- Should the review interval change?

---

## Recurring Tasks

Recurring tasks are for **syncing with external systems**, not project health (that's what Review is for).

| Task Type | Frequency | When Needed |
|-----------|-----------|-------------|
| Check [Client] backlog | Weekly (Monday) | Clients with GitHub/Jira — pull in new work |
| Check [Side Project] backlog | Weekly or biweekly | Side projects with GitHub — pull in new issues |
| Weekly Review (3 tasks) | Weekly (Sunday) | Always — system maintenance |
| Popcorn (Movement) | 4 hours after completion | Always — keep movement options available |
| Popcorn (Chores) | Varies (1-7 days) | Always — household maintenance rhythms |

**Key distinction:**
- **Built-in Review** = "Is this project healthy in OmniFocus?"
- **Recurring task** = "Go check an external system for new things"

If a project has no external system (lives only in your head/OmniFocus), it doesn't need a recurring "check backlog" task — the built-in Review is enough.

---

## Breaking Down Multi-Step Tasks

Sometimes a task has multiple steps. You have three options:

### Option 1: Sequential Subtasks (Recommended)

**Use when:** Steps happen over time, need individual tracking, have a natural order.

Create the parent task, then add subtasks inside it. In the Inspector, set the parent to **Complete when completing last action** and check **Complete actions in order** for sequential behavior.

```
◯ Set up HomeAssistant
   ◯ Complete onboarding wizard
   ◯ Connect integrations (Hue, Ecobee, blinds)
   ◯ Organize devices into rooms
   ◯ Create first automation
```

**Why it works:**
- Each step is tracked individually
- Only the current step shows as available
- Parent task completes when all subtasks done
- Keeps your project list clean

### Option 2: Checklist in Notes

**Use when:** Steps happen in a single session, just need a reminder of what to do.

```
◯ Plan Christmas [repeat: yearly, November]
   Notes:
   - [ ] Pick gift budget
   - [ ] Make gift list
   - [ ] Plan meals
   - [ ] Send invitations
```

**Why it works:**
- Lightweight, no extra tasks
- Good for routines you know well
- Checklist resets when task repeats

### Option 3: Separate Tasks

**Use when:** Steps are truly independent, don't need to be grouped.

```
◯ Close out prior year books [repeat: yearly, January]
◯ Send tax documents to accountant [repeat: yearly, February]
◯ Review return from accountant [repeat: yearly, March]
```

**Why it works:**
- Each task has its own defer/due dates
- No parent to manage
- Good for recurring multi-week processes

### Quick Decision Guide

| Situation | Use |
|-----------|-----|
| Multi-step, happens over days/weeks, want tracking | Sequential subtasks |
| Multi-step, done in one sitting, familiar routine | Checklist in notes |
| Steps are independent with different timing | Separate tasks |

---

## Quick Reference: Where Does This Go?

| Type of task | Project |
|--------------|---------|
| Wish list item (books, movies, home ideas) | **Not OmniFocus** — use Obsidian (see PHILOSOPHY.md) |
| Client deliverable work | Relevant client project |
| Client admin (invoice, contract) | Client project (or separate admin project) |
| Volunteer duty | Relevant volunteer project |
| Side project work | Relevant side project |
| Personal health task | Self Care |
| Grooming (haircut, etc.) | Self Care |
| Clothing (wardrobe, dry cleaning) | Self Care |
| House repair/maintenance | House & Home |
| Family activity/responsibility | Family & Friends |
| Friend gift or social plan | Family & Friends |
| Holiday/event planning | Family & Friends |
| Personal taxes, insurance, investments | Finances |
| Hobby practice (ongoing) | Hobbies |
| Bookkeeping (business) | Relevant business project |
| Physical exercise | Popcorn → Movement |
| Household chore (laundry, dishes, etc.) | Popcorn → Chores |
| Fixed-day home maintenance (trash, filters) | House & Home |
| Child's school, activities, care | Parenting → that child's project |
| Meeting follow-up | Project related to meeting topic |

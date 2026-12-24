# idea-cockpit-skill

![Version](https://img.shields.io/badge/version-2.2.0-blue)
![License](https://img.shields.io/badge/license-MIT-green)
![Claude Skill](https://img.shields.io/badge/claude-skill-orange)

> A Claude skill that turns Claude into a structured idea manager using the Idea Flight Deck framework with direct Notion integration.

[🇩🇪 Deutsche Version](README.de.md)

---

## Overview

The **Idea Cockpit Skill** implements the «Idea Flight Deck» framework — a lightweight,
opinionated system for managing ideas through a maturity model directly in Notion.

Instead of a chaotic notes pile, every idea moves through defined stages: from a raw
**Spark** (🌱) to a **Concept** (🧩), a **Plan** (🗺️), to **Active** (🚀) and finally
**Implemented** (✅). A small **Focus** list (max. 7 ideas, of which max. 3 strategic bets)
keeps priorities tight. Ideas that aren't ready yet are deliberately **Frozen** (❄️)
rather than deleted.

Claude handles the capture, triage, and weekly ritual — you stay focused on the work.

---

## Features

- **Fast capture** — New idea in Notion in under 30 seconds, with only 2 questions
- **Maturity model** — 6 stages from raw spark to implemented idea
- **Focus limit** — Max. 7 focused ideas, each with a next step and review date; you decide, Claude suggests
- **Weekly Ritual** — Structured 15-minute Monday routine to triage and advance ideas
- **Quarterly Review** — Pattern recognition on long-dormant sparks
- **Works with a companion skill** — Optional hand-over from [idea-synthesis](https://github.com/malkreide/idea-synthesis-skill)
- **Direct Notion integration** — No copy-paste; Claude writes directly to your database
- **Anti-elaboration principle** — Capture first, develop later

---

## Prerequisites

- [Claude.ai](https://claude.ai) account (Pro recommended for project skills)
- A Notion account with API access
- Notion MCP server connected to Claude ([setup guide](https://mcp.notion.com))
- A Notion database with the schema described below

---

## Installation

### Step 1: Set up your Notion database

Create a new Notion database (or duplicate the template — see below) with these properties:

| Property | Type | Options |
|---|---|---|
| Title | Title | — |
| Idea | Rich Text | — |
| Maturity | Select | 🌱 Spark, 🧩 Concept, 🗺️ Plan, 🚀 Active, ✅ Implemented, ❄️ Frozen |
| Next Step | Rich Text | — |
| Area | Select | Your work areas (e.g. Work, Personal) |
| Energy | Select | ⚡ High, 🔋 Medium, 🪫 Low |
| Focus | Checkbox | — |
| Review Date | Date | — |
| Created | Created time | — |
| Last Moved | Last edited time | — |

Optional: Topics, Tags, Status, URL, four scores (Strategic Value, Feasibility, Learning Value,
Evidence) with a Priority Score formula, and relations to your own databases. See the schema in
[SKILL.md](SKILL.md#database-schema).

**Upgrading from v1?** Rename `Notes` to `Idea`, add the option `✅ Implemented` to `Maturity`, and
add `Focus` and `Review Date`. From v2 on, notes about freezing or completion go into the page body.

### Step 2: Get your Notion IDs

1. Open your Notion database in the browser
2. Copy the database ID from the URL:  
   `https://www.notion.so/YOUR_DATABASE_ID`
3. Get your Data Source ID via the Notion MCP tool (use `notion-fetch` on the database URL)

### Step 3: Configure SKILL.md

Open `SKILL.md` and replace the placeholders in the **Notion Configuration** section:

```yaml
Database ID:    YOUR_DATABASE_ID      → your actual database ID
Data Source ID: YOUR_DATA_SOURCE_ID   → your actual data source ID
```

Keep the configured copy private; do not commit your real IDs to a public fork.

### Step 4: Upload to Claude

1. Open your Claude.ai project
2. Go to **Project Settings → Files**
3. Upload the configured `SKILL.md`
4. The skill activates automatically based on trigger patterns

---

## Usage / Quickstart

Once the skill is active, just speak naturally:

```
"I have a new idea: ..."
"Let's do the Weekly Ritual"
"What am I currently working on?"
"Freeze the GitHub Automation idea"
"The newsletter automation is done"
"What ideas have I been ignoring?"
```

Claude will ask the minimal necessary questions and write directly to Notion.

---

## The Maturity Model

```
🌱 Spark      Raw flash of thought. No Next Step required.
    ↓
🧩 Concept    Problem and solution direction are clear. Next Step defined.
    ↓
🗺️ Plan       Next 3 steps mapped out.
    ↓
🚀 Active     In progress. Has a deadline. No fixed limit; Focus sets priorities.
    ↓
✅ Implemented Completed. Result noted.
    
❄️ Frozen     Deliberately paused. Date and reason noted.
```

---

## Project Structure

```
idea-cockpit-skill/
├── SKILL.md        ← The skill (configure your Notion IDs here)
├── README.md       ← This file
├── README.de.md    ← German documentation
├── LICENSE         ← MIT License
└── CHANGELOG.md    ← Version history
```

---

## Workflow Overview

| Workflow | Trigger | Duration |
|---|---|---|
| Capture new idea | «I have an idea: ...» | ~30 seconds |
| Weekly Ritual | «Let's do the Weekly» | ~15 minutes |
| Promote/Freeze/Complete idea | «Freeze X» / «Move X to Active» / «X is done» | ~1 minute |
| Quarterly Review | Manual trigger | ~30 minutes |

---

## Changelog

See [CHANGELOG.md](CHANGELOG.md)

---

## License

MIT License — see [LICENSE](LICENSE)

---

## Author

**Hayal Oezkan** · [@malkreide](https://github.com/malkreide)  

---

## Acknowledgements

Inspired by:
- Tiago Forte's *Building a Second Brain* (PARA method)
- GTD (Getting Things Done) by David Allen
- The concept of deliberate idea maturation over impulsive execution

---

*Made with ❤️ in Zürich*

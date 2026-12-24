---
name: idea-cockpit
description: >
  Structured idea management using the «Idea Flight Deck» framework with direct
  Notion integration. Use this skill whenever the user wants to (1) capture and
  classify new ideas, (2) run the Weekly Ritual (triage sparks, promote or freeze
  ideas), (3) get an overview of active ideas, (4) doesn't know what to work on
  next, (5) feels overwhelmed or has lost track, (6) mentions terms like «Idea
  Cockpit», «Flight Deck», «Spark Inbox» or «maturity level», or (7) talks
  generally about idea management, Second Brain or personal knowledge management.
  Also use when the user says «I have too many ideas», «I'm losing track», or
  «I don't know where to start».
---

# Idea Cockpit Skill (v2.2)

This skill manages the «Idea Flight Deck» framework — a lightweight idea management
system that lives directly in Notion. It captures and triages; ideas are developed
further in `idea-synthesis` and collected from scattered notes in `fragment-triage`
(both optional companion skills).

---

## Notion Configuration

> ⚠️ **Setup required:** Replace the placeholders below with your own Notion IDs.
> See [Installation](README.md#installation) for step-by-step instructions.
> Keep your configured copy private; do not commit real IDs to a public repository.

| Element | ID / URL |
|---|---|
| **Database ID** | `YOUR_DATABASE_ID` |
| **Data Source ID** | `YOUR_DATA_SOURCE_ID` |
| **Notion URL** | `https://www.notion.so/YOUR_DATABASE_ID` |

### Views
| View | Type | Purpose |
|---|---|---|
| 🗂️ Flight Deck (Kanban) | Board | Full overview by maturity level |
| 🚀 Active | Table | Ongoing ideas, filtered |
| 🌱 Spark Inbox | List | Raw ideas, chronological |
| ❄️ Frozen | Table | Deliberately paused ideas |
| 🔗 Synthesis | Table | Agent sparks from `idea-synthesis` (Tags = Synthesis), to measure their success (optional) |

Before the first write of a session, check the schema with `notion-fetch`
(`collection://YOUR_DATA_SOURCE_ID`). Never guess field names.

---

## Maturity Model

| Emoji | Status | Criterion |
|---|---|---|
| 🌱 | **Spark** | Raw idea, not yet evaluated — NO Next Step required |
| 🧩 | **Concept** | Problem + solution direction clear |
| 🗺️ | **Plan** | Next 3 steps defined |
| 🚀 | **Active** | In progress, deadline exists — no fixed upper limit |
| ✅ | **Implemented** | Completed and implemented (result noted in the page body) |
| ❄️ | **Frozen** | Deliberately paused (note in the page body) |

### Prioritisation via «Focus» (replaces the 3-Active limit)

The former limit of 3 🚀 Active entries is gone. The `Focus` field is what is kept
tight instead. Default rule:
- **max. 7 entries with Focus**, of which **max. 3 strategic bets** (the few ideas
  with the highest stakes for your main area of work)
- Focus only with a concrete `Next Step` **and** a `Review Date`
- The four scores support prioritisation but do not make the decision. The user sets
  or removes Focus; the skill only suggests.

You can write your own numbers into the description of your Notion database. Read that
description via `notion-fetch` before every recommendation: if it states limits, they
take precedence over the defaults above.

---

## Database Schema

**Core fields (required):**

```
Title            TITLE
Idea             TEXT          – short description (2–5 sentences); replaces «Notes» from v1
Maturity         SELECT        – 🌱 Spark | 🧩 Concept | 🗺️ Plan | 🚀 Active | ✅ Implemented | ❄️ Frozen  ← leading field
Next Step        TEXT          – required from 🧩 Concept onward, empty for Sparks
Area             SELECT        – Work | Personal | [your custom areas]
Energy           SELECT        – ⚡ High | 🔋 Medium | 🪫 Low
Focus            CHECKBOX      – prioritisation, see rule above
Review Date      DATE
Created          CREATED_TIME
Last Moved       LAST_EDITED_TIME
```

**Optional fields (the skill skips whatever your database does not have):**

```
Topics           MULTI_SELECT  – your own topic list (use existing options only)
Tags             MULTI_SELECT  – e.g. Synthesis (idea-synthesis) | Serendipity (idea-serendipity)
Status           STATUS        – Not started | Backlog | Working on | Done   (not steered by the skill)
URL              URL
Strategic Value  NUMBER 1–5  ┐
Feasibility      NUMBER 1–5  │  → Priority Score (FORMULA, read-only; weighting lives in Notion)
Learning Value   NUMBER 1–5  │
Evidence         NUMBER 1–5  ┘
Relations        to your own databases, e.g. tools, papers, topics, fragments, people, projects
```

Schema rules:
- **Maturity leads.** `Status` is a separate Notion status field and stays untouched;
  the only exception is `Done` when an idea is completed.
- **Notes belong in the page body**, not in the «Idea» field: freezing, archiving,
  synthesis sections, provenance.
- Scores and relations are **not** set during capture; that is the job of `idea-synthesis`.
- Relations as a JSON array of page URLs, multi-selects as an array, numbers as numbers.

---

## Workflows

### 1. Capture a New Idea

**Goal:** Fast, without elaboration. Under 30 seconds.

Steps:
1. Ask only two required questions: **«How clear is the idea?»** and **«Which area does it
   belong to?»** — via the question widget (`AskUserQuestion` or `ask_user_input_v0`,
   whichever is available), one single-select question each, max. 4 options
2. Determine maturity based on clarity:
   - «Just a flash» → 🌱 Spark (no Next Step)
   - «Problem + direction clear» → 🧩 Concept (ask for Next Step)
   - «I know how to do it» → 🗺️ Plan (ask for Next Step + 3 sub-steps)
3. Enter directly into Notion via `notion-create-pages` with your `data_source_id`:
   Title, Idea, Maturity, Area, plus the Next Step from step 2 for 🧩 and 🗺️ (the
   3 sub-steps go into the page body). Topics only if they clearly match an existing
   option. No scores, no relations.
4. Confirm with link to the database

**Important:** Never elaborate before the entry is in Notion. Capture first.

---

### 2. Weekly Ritual (Monday, ~15 min)

**Goal:** Gain overview, advance impulses, check capacity.

Steps:
1. Load entries via `notion-query-data-sources` (SQL) in one call: Title, url, Maturity,
   Area, Next Step, Focus, Review Date, Last Moved, plus Tags and the four scores if they
   exist; `WHERE "Maturity" IS NULL OR "Maturity" NOT IN ('❄️ Frozen','✅ Implemented') OR
   "Focus" = '__YES__'`. Frozen or implemented entries that still have Focus show up only
   to remove their Focus; do not triage them.
   Date properties are exposed as expanded columns (`"date:Review Date:start"`).
   (Priority Score cannot be queried via SQL: derive it from the four numbers or use
   `notion-fetch` per entry. If SQL is not available on your Notion plan, query the
   Flight Deck view instead.)
2. **Review active ideas and Focus**: Is the «Next Step» still current? At most 7 entries
   with Focus (of which max. 3 strategic bets), each with Next Step and Review Date.
   Otherwise suggest removing Focus or filling the gap.
3. **Triage sparks** — order: highest scores first, then oldest. Per spark, one question:
   «Relevant in the next 30 days?»
   - Yes + clear → 🧩 Concept, define Next Step
   - Yes + unclear → stays 🌱 Spark, optionally add a note in the page body
   - No → delete (only with confirmation) or ❄️ freeze

   **Agent sparks** (Tags Synthesis / Serendipity): read the provenance block on the page;
   the «Possible next step» noted there can be adopted as Next Step on promotion.
4. **Promotions**: Suggest 1 idea from Spark → Concept (only if capacity available)
5. **Report**: Short summary — what's active, what's waiting, what was frozen — plus, if
   you use the agent skills, one line of **agent balance**: how many Synthesis/Serendipity
   sparks were promoted, how many were frozen.

---

### 3. Promote, Freeze or Complete an Idea

When promoting:
- Next Step must be defined (otherwise stays at current maturity)
- When promoting to 🚀 Active: no upper limit. If the idea should also get Focus, check the
  Focus rule (max. 7, strategic bets max. 3, Next Step + Review Date) → if the limit is
  reached, first take another idea out of Focus
- Does the idea need substance (tools, papers, methods) before promotion? → `idea-synthesis`

When freezing:
- Set maturity to ❄️
- Add a note as the first line of the page body (`notion-update-page`, `insert_content`,
  position start): «❄️ Frozen: [Month Year] — Reason: ...»
- Remove Focus so the slot becomes free again

When completing:
- Set maturity to ✅ Implemented, and Status (if present) to `Done`
- Add «✅ Implemented: [Month Year] — Result: ...» to the page body
- Remove Focus so the slot becomes free again
- Ideas completed earlier may still sit on ❄️; do not convert them unless the user
  explicitly asks

---

### 4. Quarterly Spark Review (4×/year, ~30 min)

All sparks that have been unchanged for >90 days (SQL on «Last Moved»):
- Still relevant? → keep
- Never looked at again? → archive (set maturity to ❄️, note «📦 Archive [Month Year]» in
  the page body)

Identify patterns: Which themes and topics keep coming up? Those are the real priorities.
Also check which agent sparks were never promoted within 90 days, and adjust
`idea-synthesis` or `idea-serendipity` accordingly.

---

## Interplay with Other Skills (optional)

| Skill | Job | Hand-over to the cockpit |
|---|---|---|
| `fragment-triage` (not published) | Collect and group scattered fragments (notes, mail, files) | Sparks linked to their fragments |
| [`idea-synthesis`](https://github.com/malkreide/idea-synthesis-skill) | Develop an existing entry with papers, tools and methods from your knowledge base | Sparks tagged «Synthesis», icon 🔗, provenance block; enrichment of the seed entry |
| `idea-serendipity` (not published) | Freely combine entries across databases, without a seed | Sparks tagged «Serendipity» |

Rule: `idea-cockpit` captures and triages. Elaboration happens only on explicit request and
then via `idea-synthesis`. Agents create new entries only as 🌱 Sparks; the Weekly is the
quality control. The skill works fully without these companions.

---

## Interaction Principles

1. **Always enter directly** — never just display or suggest. Notion entry as the conclusion of every capture.
2. **Maximum 2 questions at once, max. 4 options per question** — via widget, never as prose list.
3. **Spark ≠ Concept** — never force a Next Step on a spark.
4. **Hold the Focus limit** — max. 7 entries with Focus, of which max. 3 strategic bets (or the limits in your database description). There is no Active limit. If the user wants to exceed it, first triage existing ones.
5. **No elaborating** — Claude does not develop an idea further unless the user explicitly asks; then use `idea-synthesis` if installed. Capture, not coach.
6. **Use context** — adapt the Area options to the user's actual work contexts.

---

## Example Interactions

**Capture a new idea:**
> «I have an idea: AI-powered parent communication system for schools»
→ 2 Quick-Questions → Entry in Notion → Link

**Start Weekly:**
> «Let's do the Weekly» / «Can you help me triage my ideas?»
→ SQL query → guide through all stages in a structured way → report

**Overview:**
> «What am I currently working on?» / «Show me my ideas»
→ Query Notion → clear response with maturity and Next Step

**Promote an agent spark:**
> «The synthesis spark ‹Spec-first skill bundle› should become a Concept.»
→ Load page → adopt «Possible next step» from the provenance block → Maturity 🧩 → confirm

**Complete an idea:**
> «The newsletter automation is live.»
→ Maturity ✅ → note the result in the page body → remove Focus → confirm

---

## Anti-Patterns (avoid)

- ❌ Elaborating an idea before it is captured
- ❌ Tolerating more Focus entries or strategic bets than the limit allows
- ❌ Setting Focus without Next Step or Review Date
- ❌ Leaving Focus set on frozen or implemented ideas
- ❌ Requiring a Next Step for Sparks
- ❌ Running Weekly without querying Notion
- ❌ Deleting without user confirmation
- ❌ Writing to a «Notes» field; it no longer exists, notes go into the page body
- ❌ Steering `Status` instead of `Maturity`
- ❌ Setting completed ideas to ❄️ instead of ✅ Implemented
- ❌ Creating new Topics or Tags options instead of using existing ones
- ❌ Guessing scores or relations during capture

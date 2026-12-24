# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [2.2.0] - 2026-12-24

Brings the public skill up to date in one step. Versions 2.0 and 2.1 were used
privately and never published here; their changes are included below.

### Changed (breaking)
- Field `Notes` is replaced by `Idea` (short description); notes about freezing,
  archiving, completion and provenance now go into the page body
- `Maturity` has a new option `✅ Implemented`; `❄️ Frozen` now only means
  «deliberately paused»
- New required fields `Focus` (checkbox) and `Review Date` (date)

### Changed
- Weekly Ritual loads entries via `notion-query-data-sources` (SQL), hides Frozen and
  Implemented ideas, and checks the Focus list
- Quarterly review archives sparks with a note in the page body
- Freezing an idea removes Focus; the Weekly also lists frozen or implemented ideas that
  still have Focus, so the limit is counted correctly

### Added
- Focus rule: max. 7 entries, of which max. 3 strategic bets, only with Next Step and
  Review Date; own limits can be set in the Notion database description
- Workflow for completing an idea
- Optional fields: Topics, Tags, Status, URL, four scores with Priority Score, relations
- Interplay with the companion skills fragment-triage, idea-synthesis and idea-serendipity
- Schema check before the first write of a session; limits of the question widget

### Removed
- Hard limit of 3 active ideas
- Real database ID in the README example URL, replaced by a placeholder

## [1.0.0] - 2026-03-14

### Added
- Initial release of the Idea Cockpit Skill
- Maturity model with 5 stages: Spark, Concept, Plan, Active, Frozen
- Fast capture workflow (under 30 seconds, 2 questions only)
- Weekly Ritual workflow (~15 minutes)
- Promote / Freeze workflow
- Quarterly Spark Review workflow
- Direct Notion integration via MCP
- Hard 3-Active limit enforcement
- Bilingual documentation (English / German)
- Anti-elaboration principle: Capture first, develop later

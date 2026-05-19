# Student Profile

> Generated: `<YYYY-MM-DD HH:MM>`
> Source of truth for everything the AI used as input, except the course pool (see `03-course-pool.md`).

---

## Slot 1 — School & context

- **School:** `<full name>`
- **Degree level:** `<Bachelor's / Master's / PhD>`
- **Country / region:** `<...>`
- **Status:** `<in-state / out-of-state / international>`

## Slot 2 — Major / program

- **Program:** `<full official name>`
- **Track / concentration:** `<...>`
- **Department / school:** `<...>`

## Slot 3 — Current standing

- **Current year:** `<Freshman / Sophomore / ...>`
- **Current term:** `<...>`
- **Entry year:** `<...>`
- **Expected graduation:** `<...>`
- **Planning term:** `<...>`

## Slot 4 — Graduation requirements

> Source: `<URL / file path / paste / self-summary>`. The lower-quality the source, the more downstream decisions are flagged.

- **Total credits required:** `<n>`
- **Per category:**
  - Core: `<n>` credits
  - Major: `<n>` credits
  - Electives: `<n>` credits
  - Gen Ed: `<n>` credits
  - Free Elective: `<n>` credits
- **Minimum GPA:** `<x.x>` overall; `<x.x>` major
- **Non-credit requirements:** `<thesis / capstone / internship / language requirement / residency / comprehensive exam>`
- **Hard course constraints:** `<must-take CSxxx / cannot retake / etc.>`

## Slot 6 — Course history

| Term | Course ID | Name | Credits | Grade | Category satisfied | Notes |
|------|-----------|------|---------|-------|--------------------|-------|
| `<Fall 2024>` | `<CSxxx>` | `<...>` | `<n>` | `<A/B/...>` | `<Core>` | |
| ... | ... | ... | ... | ... | ... | ... |

**Credits earned to date:** `<n>` / `<total required>`
**Current cumulative GPA:** `<x.x>` (if reported)

## Slot 7 — Goals & constraints

- **Career goal:** `<industry / role / company type / geography>`
- **Time horizon:** `<full-time on graduation / grad school / gap year / founder path>`
- **GPA-vs-skill weighting:** `<protect GPA / balance / push skills>`
- **Per-term workload tolerance:** `<X credits, ~Y hours/week>`
- **Special plans:** `<internship term / study abroad / double major / minor / thesis option>`
- **Constraints:** `<job hours / family / financial aid floor / scholarship GPA floor / visa course-load minimum>`

> If Slot 7 used the **breadth-first fallback** (after 5 rounds of unclear goal), state that explicitly here: "Goal: Undecided — optimize for breadth and reversibility. Fallback strategy in effect."

## Source-quality notes

For each slot, briefly note the source quality so future re-runs can prioritize what to improve:

- Slot 4: `<source quality + what's missing>`
- Slot 5: `<source quality + what's missing>` (see `03-course-pool.md`)
- Slot 6: `<source quality + what's missing>`
- Slot 7: `<source quality + what's missing>`

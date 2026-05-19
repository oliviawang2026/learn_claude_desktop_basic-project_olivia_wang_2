# Available Course Pool

> Generated: `<YYYY-MM-DD HH:MM>`
> Source: `<URL / file path / paste — note which>`
> This file holds the full cleaned course pool. The decision report (`01`) references this file rather than inlining it, since pools are typically large.

---

## Summary

- **Term planned:** `<Term Year>`
- **Number of courses in pool:** `<n>`
- **Departments covered:** `<...>`
- **Source quality:** `<official catalog page / department PDF / student paste / advisor list>` — `<note any known gaps>`

## Full course list

For every course in the pool, include the columns below. If a field was unavailable from the source, mark it `?` and add it to `assumptions-and-uncertainties.md`.

| Course ID | Name | Credits | Term offered | Prerequisites | Day/Time | Instructor | Description (one line) |
|-----------|------|---------|--------------|---------------|----------|------------|------------------------|
| `<CSxxx>` | `<Name>` | `<n>` | `<Fall/Spring/Both>` | `<CSyyy, MATHzzz>` | `<MWF 10–11>` | `<Prof. ...>` | `<short summary>` |
| ... | ... | ... | ... | ... | ... | ... | ... |

## Grouped by category (optional but useful)

Group courses by which graduation-requirement category they could satisfy. This makes Phase 4 (schedule generation) easier.

### Core required
- `<CSxxx>` — `<Name>` — `<credits>`
- ...

### Major electives
- `<CSxxx>` — `<Name>` — `<credits>`
- ...

### Gen Ed candidates
- `<HISTxxx>` — `<Name>` — `<credits>`
- ...

### Free electives (anything goes)
- ...

## Known gaps in this pool

List any courses where:
- Prerequisites are missing or ambiguous in the source.
- Schedule (day/time) is missing.
- Credit value is unclear.
- Course is rumored to be offered but not confirmed in the source.

Each such item links to a row in `assumptions-and-uncertainties.md`.

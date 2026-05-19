# Intake Checklist — The 7 Input Slots

Use this checklist during Phase 1 of the `course-advisor` skill. For each slot, decide whether the student's input is **Complete**, **Partial**, or **Missing**. Only proceed to Phase 2 when every slot is at least Partial AND no Missing slot is a hard blocker.

For Slots 4, 5, 6, and 7 the information is usually large — **strongly prefer file-based input over chat paste**. The recommended source for Slots 4 and 5 is the school's **official catalog page** (URL fetched via subagent, raw paste, or HTML-to-markdown export dropped into `tmp/course-advisor-inputs/`).

---

## Slot 1 — School & Context

**Capture:**
- School full name (e.g., "University of Illinois Urbana-Champaign", not "UIUC" alone — if the student uses an abbreviation, confirm the full name).
- Degree level: Bachelor's, Master's, PhD.
- Country and city/region of the school's main campus (the student may study at a satellite campus — ask).
- Whether the student is in-state / international / out-of-state if relevant for tuition or program tracks.

**Complete:** School name + degree level + country/region all known and unambiguous.
**Partial:** Has school name but missing region or degree level.
**Missing:** No school info, or so vague it can't be searched.

**If Missing:** Ask once, then proceed under the assumption that the student wants generic advice (and flag this).

---

## Slot 2 — Major / Program

**Capture:**
- Exact program name (e.g., "BSc Computer Science — Artificial Intelligence Track").
- Specialization / track / concentration, if any.
- Department or school within the university (e.g., "Grainger College of Engineering").

**Complete:** Exact program name + track (if the program has tracks).
**Partial:** Only the broad major name ("Computer Science") but the program has multiple tracks.
**Missing:** No major info.

**If Partial:** Ask the student to confirm which track they're following or planning to follow. Track choice changes graduation requirements significantly.

---

## Slot 3 — Current Standing

**Capture:**
- Current year / level (Freshman / Sophomore / Junior / Senior / MS-Year-1 / PhD-Year-2, etc.).
- Current term (e.g., "Spring 2026").
- Entry year (when they started the program).
- Expected graduation term (e.g., "Spring 2028").
- Which upcoming term they are planning courses for (this skill plans for one or more upcoming terms — confirm which).

**Complete:** All five fields above are known.
**Partial:** Current year + current term known, but expected graduation unclear.
**Missing:** Current year unknown.

**If Partial:** Estimate the expected graduation from current standing + degree length, state the estimate clearly, and proceed.

---

## Slot 4 — Graduation Requirements

This is one of the **two slots that should come from an official document** (the other is Slot 5). Make this explicit in the kickstart message.

**Capture:**
- Total credit / unit count required to graduate.
- Required credits per category (e.g., Core / Major / Electives / General Education / Free Electives / Capstone / Thesis).
- Minimum GPA requirement (overall and per-category if any).
- Other graduation requirements: thesis, capstone project, internship, language requirement, residency requirement, comprehensive exam.
- Any "must-take-this-specific-course" rules.

**Preferred input methods, in order:**
1. **Official program-page URL** → delegate fetch to a subagent.
2. **Markdown export** of the official page (student converts HTML to markdown with any online tool and drops the file in `tmp/course-advisor-inputs/`).
3. **Paste of the official text** into chat.
4. **Student's own summary** — accept it, but warn that this is the weakest source and flag any decisions made from it.

**Complete:** Total credits + per-category credit breakdown + GPA threshold + any non-credit requirements (thesis, capstone, etc.) all documented.
**Partial:** Total credits known but category breakdown vague or missing.
**Missing:** Only knows "I need to graduate."

**If Partial or Missing:** Push back. This is a hard blocker for a meaningful plan. Ask the student to pull the program's official catalog page. Offer to fetch it via subagent if they give a URL.

---

## Slot 5 — Available Course Pool

The other slot that should come from an official source.

**Capture for each course:**
- Course ID (e.g., "CS 374").
- Course name.
- Credits / units.
- Brief description (catalog blurb).
- Prerequisites and corequisites.
- Term(s) offered (Fall only, Spring only, both, biennial, etc.).
- Day/time schedule (if available — important for time-conflict checks).
- Instructor (if available — useful for reputation research).

**Preferred input methods, same as Slot 4** — official catalog URL > HTML-to-markdown export > paste > student summary.

**Complete:** For every course in the pool, at minimum: ID + name + credits + prerequisites. Schedule and instructor are nice-to-have.
**Partial:** Some courses missing prerequisites or credits.
**Missing:** Student doesn't know what courses are available.

**If Missing:** Ask for the official course-schedule URL for the upcoming term. This is a hard blocker — without a course pool, there's nothing to optimize over.

**Important:** Course pools are often large (50–500+ courses). If pasted into chat, ask the student to put them in a file instead. Once received, the cleaned version goes into `03-course-pool.md` (separate file because it's bulky).

---

## Slot 6 — Course History

**Capture for each completed course:**
- Course ID and name.
- Term taken.
- Credits.
- Grade.
- Which graduation-requirement category it satisfied (Core / Elective / GE / etc.).

**Complete:** Every completed course mapped to a graduation-requirement category, with credits and grade.
**Partial:** List of courses without category mapping.
**Missing:** Student doesn't remember or can't list past courses.

**If Partial:** For each completed course, attempt to map it to a category based on the program requirements (Slot 4). State each mapping as an assumption and ask the student to confirm before finalizing the credit audit.

**If Missing:** Ask the student to download their unofficial transcript from the student portal and drop it in `tmp/course-advisor-inputs/`. This is a hard blocker for credit accounting.

---

## Slot 7 — Goals & Constraints

This is the slot where the **guided dialogue ladder** kicks in (see SKILL.md Phase 1).

**Capture:**
- Career goal: industry, role, type of company, geography for post-grad work.
- Time horizon: are they looking at full-time immediately, grad school, gap year, founder path?
- GPA-vs-skill weighting: do they want to play it safe, push themselves, or balance?
- Per-term workload tolerance (e.g., "I can handle 15–16 credits, no more").
- Special plans: internship/co-op term, study abroad, double major, minor, thesis option.
- Constraints: work job + school, family commitments, financial aid course-load minimum, scholarship GPA floor.

**Complete:** Specific career direction (e.g., "I want to work as a backend engineer at a mid-size SaaS company in Toronto after graduating") + workload tolerance + at least one weighting preference.
**Partial:** Vague direction ("tech jobs") + at least one constraint.
**Missing:** "I don't know what I want."

**If Missing:** Run the guided ladder (up to 5 rounds — see SKILL.md). After 5 rounds, if still unclear, fall back to a **breadth-first** goal: "Optimize for breadth and reversibility — keep options open across multiple career paths." Document this fallback explicitly in the report.

---

## Completeness summary table

After scanning all 7 slots, render a short table back to the student like this:

```
| Slot | Status | What's missing |
|------|--------|----------------|
| 1. School & Context | Complete | — |
| 2. Major / Program | Partial | Confirm which track |
| 3. Current Standing | Complete | — |
| 4. Graduation Requirements | Missing | Need official program page or PDF |
| 5. Available Course Pool | Partial | Need prerequisites for 6 courses |
| 6. Course History | Complete | — |
| 7. Goals & Constraints | Partial | Career direction is vague |
```

Then list all gaps in a single consolidated message. Don't ask one question at a time.

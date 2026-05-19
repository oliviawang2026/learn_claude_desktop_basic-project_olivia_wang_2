# Analysis Framework

Read this in Phase 2 of the `course-advisor` skill, before proposing any schedule.

The framework has three parts:
1. **Hard constraints** — any plan must satisfy all of them. If a plan violates one, it's invalid.
2. **Soft scoring** — used to rank candidate courses and pick the best plan among feasible ones.
3. **Plan generation strategy** — how to assemble candidates into a primary plan + alternatives + backups.

---

## 1. Hard constraints (must satisfy)

### H1. Credit totals per category
The plan + the student's history must, at graduation, satisfy every category in the program's graduation requirements (from Slot 4). For the upcoming term, the plan should make **measurable progress** toward whichever categories still have a remaining gap. If a category has zero remaining, don't pile on more credits there at the expense of other categories.

### H2. Prerequisite chain
For every course in the plan, the student must have already completed the prerequisites (or be co-enrolled where allowed). Check against Slot 6 (history). If a prereq mapping is unclear, treat it as unmet and flag it.

### H3. Time conflicts
If schedule data is available (from Slot 5), no two courses in a plan may overlap in time. Account for travel time between buildings if the student mentions it.

### H4. Course offering frequency
A course can only be selected if it's actually offered the upcoming term. Some courses are Fall-only, Spring-only, or biennial. Confirm this from Slot 5 before including.

### H5. Per-term credit cap
Honor the student's stated workload tolerance from Slot 7. Also honor any university-imposed cap. Don't recommend 21 credits to someone who said 15 is their limit.

### H6. Sequencing for future required courses
If a course is a prerequisite for a future required course, ensure it's scheduled early enough in the remaining semesters that the future course can still be taken before graduation. Sketch the prereq chain mentally before finalizing the plan.

### H7. Special degree requirements
Thesis, capstone, internship, comprehensive exam, residency — these can constrain which term courses must land in. Honor anything captured in Slot 4.

---

## 2. Soft scoring (rank within feasible plans)

For each candidate course, compute a rough score on these dimensions. Use a 1–5 scale per dimension; you don't need a precise formula — use it to inform judgment.

| Dimension | Higher = better when... |
|-----------|--------------------------|
| **Goal alignment** | Course content maps to the student's stated career goal (Slot 7). |
| **Required-track value** | Course is required, or unlocks downstream required courses. |
| **Workload fit** | Course's expected hours/week fits remaining bandwidth in the term. |
| **GPA risk** | Course is one the student can reasonably do well in. (Higher = lower risk.) |
| **AI-era value** | Course material is hard to self-study with AI (labs, peer projects, structured feedback). See `ai-era-self-study-rubric.md`. (Higher = more valuable to take in person.) |
| **Professor / course quality** | Course has strong reviews or known good instructor (if data available). |
| **Schedule-friendliness** | Course time fits the student's preferred schedule (early/late, MWF/TR). |
| **Backup-availability** | Whether the course has good fallback options if registration fails. (Lower priority dimension.) |

### Weighting

Default weighting: goal alignment, required-track value, and workload fit are **primary**. GPA risk and AI-era value are **secondary**. The rest are **tiebreakers**.

If the student stated a specific preference in Slot 7 (e.g., "I need to protect my GPA this term"), shift the weights accordingly and tell the student you did so.

---

## 3. Plan generation strategy

Once the candidate set is scored, generate plans like this:

### Step 1 — Required floor
First, fill in all required courses that the student should take this term based on sequencing. This is the non-negotiable foundation.

### Step 2 — Goal-aligned electives
Add electives that align with the goal until the credit budget is reasonably full.

### Step 3 — Balance check
Look at the resulting plan. Is workload realistic? Is there GPA-risk concentration (all hard courses)? Are there time conflicts? Adjust by swapping in lower-risk or different-time alternatives.

### Step 4 — Generate alternatives
Create 1–2 alternative plans by varying the trade-off:
- **GPA-safe Plan**: replace one hard elective with an easier one. Lower ceiling, lower floor.
- **Ambitious Plan**: add a stretch course or replace an easy one with a high-value but hard one. Higher ceiling, higher GPA risk.
- **Internship-Lite Plan**: lower total credits to leave room for a part-time job or internship.

Pick the 2 alternatives that best match the student's profile. Don't generate all three if they're redundant.

### Step 5 — Backups for each plan
For each plan, list 2–3 backup courses the student can drop in if registration for the primary list fails. Backups should:
- Satisfy a category the plan still needs progress on.
- Have lower expected demand (easier to get into).
- Have no time conflict with the rest of the plan.

### Step 6 — Audit
Before writing the report, run through:
1. Credit audit per category.
2. Prereq check for every course in every plan.
3. Time conflict scan.
4. Total credits within the student's stated cap.
5. List every assumption made (e.g., "Assumed CS 374 satisfies the Theory category"). These go into `assumptions-and-uncertainties.md` and into the report's Open Questions section.

---

## Special cases

### Case A — Student is undecided on career goal
After 5 rounds of the guided ladder still no clarity → use breadth-first strategy:
- Pick courses that keep the most future options open.
- Avoid heavy specialization in any one direction.
- Prefer foundational / methodological courses (math, stats, writing, systems) over niche electives.

### Case B — Student is in a thesis / research track
- Heavier weight on research-methods courses, advisor-aligned electives, and lighter overall load to leave research time.
- Coordinate with thesis term requirements (Slot 4).

### Case C — Last term before graduation
- Verify EVERY remaining graduation requirement is closed by the end of this term.
- This is the highest-risk planning case — be especially explicit about assumptions and ask the student to double-check with their advisor.

### Case D — Course pool is incomplete (missing prereqs / schedules)
- Flag every course with missing data.
- Make best-effort recommendations but mark them as "needs verification."
- The advisor message in Phase 5 should call out these courses explicitly.

---

## What to NOT do

- Don't recommend a plan over the student's stated credit cap.
- Don't silently assume a course satisfies a category — always state the mapping as an assumption.
- Don't recommend a course whose prereqs aren't met just because it looks aligned with the goal — say "not eligible this term, here's the prereq path."
- Don't combine all the hard advanced courses into one term to "be efficient."
- Don't ignore the AI-era self-study question for elective slots. If a course scores 🟢 on the rubric, surface that explicitly in the report so the student can make an informed choice — even though the final call is theirs.

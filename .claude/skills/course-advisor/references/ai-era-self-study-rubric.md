# AI-Era Self-Study Rubric

Read this in Phase 3 of the `course-advisor` skill, when producing the per-course reference entries (`04-course-reference.md`).

Universities are slow to adapt; many courses now cover material that a motivated student can learn very effectively with AI tutoring. Conversely, some courses provide irreplaceable value (lab equipment, peer collaboration, structured feedback, credentialing). This rubric helps you tell the student which is which — **honestly and specifically**.

## How to score each course

Rate the course on these five questions. Each is 0 (low) – 2 (high).

| # | Question | 0 (low) | 1 (medium) | 2 (high) |
|---|----------|---------|------------|----------|
| Q1 | Is the material available in good textbooks, online courses, or open syllabi? | No / locked behind paywalls | Some, scattered | Yes, multiple high-quality sources |
| Q2 | Can AI (Claude, ChatGPT, etc.) effectively tutor on this material? | No — needs hands-on equipment or human mentorship | Partially — AI helps with theory, not practice | Yes — AI is great for both theory and exercises |
| Q3 | Is hands-on lab work, expensive equipment, or special software access required? | Yes — only the school provides it | Some, but can be substituted with simulators or open tools | No, fully doable on a laptop |
| Q4 | Does the course value come from peer collaboration, group projects, or structured deadlines that the student would struggle to replicate? | Yes — peer/collab is core | Some — could substitute with study groups | No — solo study works fine |
| Q5 | Is the credential / transcript line item itself valuable for the student's goal (job, grad school, license)? | Yes — required for credential | Helpful but not critical | Not particularly |

### Mapping the total score to an emoji tag

Sum Q1–Q5 (range 0–10). Use the **lowest applicable** tag:

| Total | Tag | Meaning |
|-------|-----|---------|
| 8–10 | 🟢 **Highly self-studyable with AI** | The material can be learned effectively outside the course. Consider skipping unless the course is required or credential-critical. |
| 5–7 | 🟡 **Self-studyable but coursework provides real value** | You could learn the material on your own, but the course adds value (labs, peers, structure, credential). Defaults to taking it unless other constraints push back. |
| 0–4 | 🔴 **Take the course** | Hard to replicate independently. Take it. |

Use ⚠️ **as a separate marker** for bold recommendations — i.e., when you're actively saying "skip this course and self-study with AI instead." Don't use ⚠️ to merely flag a 🟢 — only when you're recommending the specific action of skipping.

## When to recommend skipping ⚠️

Only apply ⚠️ when **all four** are true:

1. The course scored 🟢.
2. The course is an **elective**, not a required course or prereq.
3. The student's goal can be served by self-study (e.g., they want to learn the material, not earn the specific transcript line item).
4. The student has the discipline / circumstances to actually self-study. (If they signal otherwise — e.g., "I can't stay motivated outside class deadlines" — don't recommend skipping even if the course scored 🟢.)

When you recommend skipping, you MUST also recommend a **concrete self-study plan**:
- One textbook + one online course + AI tutoring rhythm (e.g., "Work through Sutton & Barto, 1 chapter per week, with Claude/ChatGPT as tutor for problem sets").
- An expected time commitment ("~6 hr/wk for 12 weeks").
- A way to validate learning (build a project, contribute to an open-source repo, write up notes publicly).

## When NOT to recommend skipping

- Required courses, even if they scored 🟢. Don't tell students to skip required courses.
- Courses that the student needs as prereqs for future required courses.
- Courses where the credential is itself the goal (med-school prereqs, licensure prep, courses required for visa status, etc.).
- Courses where the professor or the cohort is unusually valuable (e.g., a famous researcher's course, a small selective seminar).

## Worked example

> **CS 410 – Introduction to Data Mining** (elective for the student's goal: data engineer at mid-size company in Berlin)
>
> - Q1: 2 (textbooks like Han & Kamber, plenty of online courses)
> - Q2: 2 (AI excellent at this — both theory and code along)
> - Q3: 1 (some real-world dataset access via school is nice but Kaggle covers it)
> - Q4: 1 (group projects are valuable but replicable with online study groups)
> - Q5: 1 (the line item is okay-but-not-critical for the goal)
> - **Total: 7 → 🟡 Self-studyable but coursework provides real value.** Decision: lean toward taking it, unless the student needs the slot for something more goal-critical.
>
> If the same student scored Q5 as 0 (transcript line doesn't matter) and the elective slot is contested by a 🔴 course → flip to **⚠️ Skip recommendation**: "Take the 🔴 course instead; learn data mining via Han & Kamber + Kaggle, ~5 hr/wk."

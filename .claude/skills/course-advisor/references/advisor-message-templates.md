# Advisor Message Templates

Read this in Phase 5 of the `course-advisor` skill, when drafting the message the student will send to their academic advisor (or program director, or graduate coordinator).

## Defaults

- **Language:** English by default. Only switch if the student opened the conversation with an explicit "please reply in <language>" instruction.
- **Length:** Under 200 words. Advisors are busy.
- **Tone:** Polite, professional, specific. No filler ("I hope this email finds you well..." is fine but optional — go with the student's likely style if you can infer it).
- **Action requested:** Always frame the email around 2–4 specific questions the advisor can answer. Do not ask them to "review the whole plan."

## Template A — Standard pre-registration check-in

Use when the student wants confirmation before registering.

```
Subject: Course plan check for <Term Year> — <Student Name>, <Program>

Dear <Advisor Name>,

I'm planning my courses for <Term Year> and would appreciate your input before registration opens on <date if known>.

Proposed primary plan:
- <CourseID> – <Course Name> (<credits> credits)
- <CourseID> – <Course Name> (<credits> credits)
- <CourseID> – <Course Name> (<credits> credits)
- <CourseID> – <Course Name> (<credits> credits)
Total: <X> credits

I have a few specific questions:
1. <Specific question 1 — e.g., "Does CS 374 count toward the Theory category, or only the Algorithms category?">
2. <Specific question 2>
3. <Specific question 3>

Happy to share my full reasoning if helpful. Thank you for your time.

Best regards,
<Student Name>
<Student ID>
```

## Template B — Uncertain about graduation requirements

Use when key parts of Slot 4 were unclear and several decisions hinge on the answer.

```
Subject: Quick question about <category name> requirements — <Student Name>

Dear <Advisor Name>,

As I plan courses for <Term Year>, I want to make sure I understand the <category name> requirements correctly.

My understanding is: <state the assumption — e.g., "I need 9 credits in the AI Track Electives category, and I currently have 3 from CS 446">.

Could you confirm:
1. <Specific question — e.g., "Is my count of 3 credits in this category correct?">
2. <Specific question — e.g., "Does CS 412 count toward this category or toward Free Electives?">

This will help me finalize between two plans I'm considering. Thank you!

Best regards,
<Student Name>
<Student ID>
```

## Template C — Last term before graduation

Higher stakes. Use when the student is graduating this or the next term and needs sign-off.

```
Subject: Final-term plan review — <Student Name>, expected grad <Term Year>

Dear <Advisor Name>,

I'm planning my final term (<Term Year>) and would like to confirm my plan closes all remaining graduation requirements.

Plan:
- <CourseID> – <Course Name> (<credits>)
- <CourseID> – <Course Name> (<credits>)
- ...

Per my count, after this term I will have:
- <Category 1>: <X> / <required> credits ✓
- <Category 2>: <X> / <required> credits ✓
- <Category 3>: <X> / <required> credits ✓

Questions:
1. Can you confirm my credit accounting matches the official record?
2. Are there any remaining requirements (residency, comprehensive exam, etc.) I should be aware of?
3. <Other specific question>

Thank you for your help getting me across the finish line.

Best regards,
<Student Name>
<Student ID>
```

## Template D — Substitution / petition request

Use when the AI suggested a course that needs an exception (e.g., a course from outside the department to count toward a category).

```
Subject: Substitution question for <category name> — <Student Name>

Dear <Advisor Name>,

I'm considering taking <CourseID> – <Course Name> next term and would like to know whether it can count toward my <category name> requirement.

Context:
- The course covers <one-line content summary> which aligns with the typical content of the category.
- My career goal is <one-line>, and this course directly supports that.

Could you let me know:
1. Whether this substitution is possible?
2. If so, what paperwork is required (petition form, advisor approval, department signature)?
3. The deadline for filing such a request before <Term Year> registration.

Thank you!

Best regards,
<Student Name>
<Student ID>
```

## Choosing which template to use

| Situation | Use |
|-----------|-----|
| Student just wants quick sanity check before registering | A |
| Major uncertainty was about graduation requirement categories | B |
| It's the student's final or second-to-last term | C |
| Plan requires a course substitution or exception | D |

If multiple apply, pick the highest-stakes one. If none apply cleanly, adapt Template A.

## Polishing checklist

Before writing the final message:
- Did you fill in every `<placeholder>`? Leave none.
- Are all questions specific and answerable? (Avoid "what do you think?")
- Did you remove every internal AI assumption / reasoning paragraph? The advisor only needs the bottom line + questions.
- Word count under 200? If over, cut.
- Did you sign off with the student's name and ID placeholder for them to fill?

Write the result to `05-advisor-message-draft.md` using the template at `templates/05-advisor-message-draft.template.md`.

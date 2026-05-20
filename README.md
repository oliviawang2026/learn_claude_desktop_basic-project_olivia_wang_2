# Lesson 03 - Plan Your Semester With Claude Code

> In Lesson 01 you installed Claude Desktop. In Lesson 02 you learned how to open a Code session and fire a slash command. This lesson is where we finally put Claude Code to work on something that's **actually hard** — planning a real college student's course load for next semester — while sneaking in the bigger lesson: **how to do information work with AI in general.**

---

## Overview

The first two lessons were mostly about pointing at buttons and getting comfortable with the interface. That's useful, but it doesn't make you good at this. The real point of Claude Desktop isn't "chatting with an AI in a slightly fancier window" — it's the Code tab, where Claude actually **reads files on your machine and writes new ones back**. That's the part we're going to exercise today.

So what do we have it do? We picked something that should hit close to home for anybody who's been to college: **picking your courses for next semester.**

Why this? Because it's nothing like "open the catalog and check a few boxes." Real course selection has to balance **the school's official requirements, your major's track, the classes you've already taken, your career goals, and the actual course pool open to you next term** — all at once. And to make it worse, **your own goals are usually fuzzier than you think**, **course titles routinely mislead you about what's actually taught**, and you're constantly making trade-offs between hard graduation requirements, your GPA, and what you actually want to learn. It's exactly the kind of problem — many inputs, many constraints, many decision points, and a strong risk of fooling yourself — that AI can actually help with, and where Claude Code's edge over the chat box really shows.

But here's the meta-point: **this lesson is titled "plan your semester," but what it's really teaching is a methodology for using AI to do information work.** Course planning is just the vehicle. The same four moves you'll see today work for picking a grad program, mapping out a job-search campaign, organizing research for a thesis, scoping a product launch — anything that looks like "messy inputs → reasoned decision → structured deliverables."

## Learning Objectives

No matter what information task you're doing, the real method boils down to **four steps**. We're going to walk through all four using course planning as the example:

1. **Define your information** — what *categories* of information does this decision actually need? Which ones are not optional?
2. **Prepare your information** — in **what form and what quality** should that information get to the AI? One sentence in chat vs. a tidy document is the difference between garbage and gold coming back.
3. **Specify your output** — what should the AI **produce**? A one-paragraph answer? A decision report? A whole set of structured documents you can hand off?
4. **Decision logic** — how does the AI reason from input to output? **What's the framework?** Did the AI make it up on the fly, or did you (or an actual domain expert) think it through ahead of time?

By the end of this lesson you'll:

1. Understand why **prepared inputs matter more than the prompt itself**
2. Know how to use a **pre-defined skill** (`/course-advisor`) to run a complex, multi-step analysis end to end
3. Have seen what a **professional, structured, advisor-worthy course plan** actually looks like when it comes out of a real run
4. Be able to **transfer the four-step method** to your own next information project

## Prerequisites

- You finished **Lesson 01 and Lesson 02** and are comfortable opening a Local Code session in Claude Desktop
- You've cloned this repo and switched to the `03-Plan-Your-Semester-With-Claude-Code` branch (the skill we use today only exists on this branch)
- Recommended: **Claude Opus** with extended thinking, since this is a heavy multi-step reasoning task. Sonnet works too if your quota is tight

## What You'll Build

A complete run of the `/course-advisor` skill against a real anonymized UPenn EE sophomore case study — and a full set of **structured planning documents** as the output: a decision report, a student profile, a candidate course pool, an AI-era course reference analysis, and a draft email to the academic advisor. By the time you finish, you'll know what "AI can actually do this for me" looks like in practice — not in a demo video.

---

## Exercises

### Exercise 1: Meet the `/course-advisor` skill

**Goal:** Before you run anything, understand that the skill you're about to fire **is not just a prompt**. It's a **domain expert packaged as an AI agent.**

**What this skill is:**

Sitting in [.claude/skills/course-advisor/SKILL.md](.claude/skills/course-advisor) is a skill called `course-advisor`. Its single job: **help a student make a course-selection decision.**

But it doesn't *just* "have the AI take a guess at what looks good." It's an **academic advisor's years of experience** — which inputs absolutely must be nailed down first, when to push the student to email their actual advisor, how to judge whether a course is still worth your time in the AI era, how to coax goals out of a student who hasn't quite figured out their own — all **distilled and bottled** into an AI agent. You fire `/course-advisor`, and that experience takes the wheel for the rest of the conversation, running a strict process from beginning to end.

**Its core idea: split the input into four buckets**

This is the skeleton the whole skill hangs on. It asks the student to provide (or pulls out of the conversation) these four categories of information:

1. **Profile** — school, major, enrollment and expected graduation dates, current standing, career goals, secondary goals (chasing GPA? chasing real skills?), location
2. **Degree Requirements** — the school's official major-specific course guide and hard requirements
3. **Completed Courses** — every course the student has taken so far
4. **Course Pool** — every course they could plausibly take next term (or in the near future), with descriptions

> **Key insight:** This four-way split isn't specific to course planning. It's the **general shape of any "make a plan based on where you are" decision**: who you are + what the rules are + how far you've gotten + what your next moves could be. Picking courses is just one concrete instance of that pattern.

**What the skill does with all that:**

Once it has the four buckets, the AI:

- Runs the advisor's **analysis and decision framework**, working backward from the student's **career goal** to figure out what each candidate course is actually worth
- Applies an AI-era judgment criterion most human advisors miss — **can this course be self-taught with AI** (no expensive lab gear required)? If yes, its "must take it in a classroom" weight drops
- Optimizes under real constraints (prereqs, scheduling, units, balance)
- **Flags what it's uncertain about** and even drafts an email to the academic advisor to confirm those points
- Calls out where the student might be **misreading** something — like a course whose name sounds nothing like what's actually taught in it
- Finally produces a **full bundle of structured deliverables** — a decision report plus several supporting documents

> **Key insight:** This is why "course planning is just the vehicle." The pattern — *package a domain expert → run a process → output structured deliverables* — works for any complex personal decision. Picking grad programs, scoping a job search, planning a research project — same pattern, different skill.

---

### Exercise 2: Read the real case study's inputs (four documents)

**Goal:** Before you run anything, see what a **decent input package looks like.** This is the part most people skip, and it's why most AI sessions return mush.

**About the case (anonymized):**

We've put together a real student case with the name and identifying details scrubbed. The short version: he's a **University of Pennsylvania (UPenn) Engineering, Electrical Engineering (EE) major, freshman heading into sophomore year**. Pure EE career paths are narrow (mostly semiconductor / hardware), and he wants to position himself at the EE + software + AI/ML intersection. He also has a real cleanup problem — freshman year he leaned into Mechanical Engineering coursework based on his initial interests, and now needs to course-correct back to the EE main track.

The four documents below are exactly the "four buckets" filled in:

#### Input 1: Profile

[examples/03-Plan-Your-Semester-With-Claude-Code/upenn-BS-ese/01-John-Doe-UPenn-EE-Professional-Development-Plan.md](examples/03-Plan-Your-Semester-With-Claude-Code/upenn-BS-ese/01-John-Doe-UPenn-EE-Professional-Development-Plan.md)

In a nutshell (but go read it yourself): student basics + a polished "professional development plan" framing his career goal as a three-layer structure (EE foundation + software + AI/ML), with target companies, target role types, what he's *not* interested in, and a frank self-assessment of his freshman-year miss-step.

> **Key insight:** This document **didn't exist when he started.** He had a few long conversations with an AI about his situation, and then asked the AI to **turn those conversations into a real document**. In other words, **writing a good Profile is itself an AI-assisted task** — not something you sit down and type cold.

#### Input 2: Degree Requirements

[examples/03-Plan-Your-Semester-With-Claude-Code/upenn-BS-ese/02-Degree-Concentrations.md](examples/03-Plan-Your-Semester-With-Claude-Code/upenn-BS-ese/02-Degree-Concentrations.md)

In a nutshell: the official UPenn EE Degree Concentrations document — the available tracks (nanodevices, power & energy, signal processing, etc.) and what core + elective combinations each one requires.

> **Key insight:** This was **pulled off the school's website**, then handed to an AI to clean up into a structured markdown file. The original URL is in there for traceability, but **URLs go stale all the time** — the real win is that the information itself is now safely **landed locally** and the AI doesn't have to refetch it later.

#### Input 3: Completed Courses

[examples/03-Plan-Your-Semester-With-Claude-Code/upenn-BS-ese/03-Penn-Engineering-Freshman-Year-Completed-Courses.md](examples/03-Plan-Your-Semester-With-Claude-Code/upenn-BS-ese/03-Penn-Engineering-Freshman-Year-Completed-Courses.md)

In a nutshell: every class the student finished in his freshman fall and spring — course number, title, category, and credit hours.

> **Key insight:** Same drill — pulled from Path@Penn / transcript screenshots and tidied up. The reason it's **clean and uniform** is so the AI can match it accurately against prereq chains and tell which tracks the student has already drifted toward.

#### Input 4: Course Pool

[examples/03-Plan-Your-Semester-With-Claude-Code/upenn-BS-ese/04-Course-Catalog-Electrical-Engineering-BSE.md](examples/03-Plan-Your-Semester-With-Claude-Code/upenn-BS-ese/04-Course-Catalog-Electrical-Engineering-BSE.md)

In a nutshell: the complete UPenn EE BSE course catalog — every available course with number, title, units, and a short description. A hundred-plus entries, long.

> **Key insight:** This kind of **big list** is where AI actually shines at filtering for you. **Don't make Claude scrape it live** — it'll burn through tokens and it's unreliable. Land it locally first, in one tidy file, and Claude can think about all of it at once with a clear head.

**The one sentence to take away from this exercise:**

None of those four documents fell from the sky. The student (with AI's help) prepared each one before running anything. **Preparing the input is half the job.** If you skip it and just open a chat and say "help me pick my classes for next term," you're going to get an answer that sounds smart and is actually useless.

---

### Exercise 3: Run `/course-advisor` end to end

**Goal:** Take those four inputs and actually run the skill. Watch how the AI ping-pongs with you through the full process.

**What to do:**

#### 3.1 Open the session

Same drill as Lesson 02: Code tab → New session → point at this repo → branch is `03-Plan-Your-Semester-With-Claude-Code` → Local mode → worktree off → Accept edits on the default `Ask` → model is **Opus** (this is a heavy task).

#### 3.2 Fire the command

In the input box, type:

```
/course-advisor
```

Hit Enter. No arguments needed.

#### 3.3 Read the kickoff message

Claude's first reply will lay out: what the skill does, the recommendation to run on Opus with extended thinking, how to hand information over (drop files in a folder and give the path is the cleanest way), a 7-slot intake checklist, and a "tell me when you're ready" prompt.

**Don't rush to reply yet.** Read it once. The skill is doing alignment — telling you exactly what it's about to ask for so you have a chance to get your head around it before answering.

#### 3.4 Hand over the inputs

Now hand over the four documents by **path**. Reply with something like:

```
Here's my information — please read these:

- Profile: examples/03-Plan-Your-Semester-With-Claude-Code/upenn-BS-ese/01-John-Doe-UPenn-EE-Professional-Development-Plan.md
- Degree Requirements: examples/03-Plan-Your-Semester-With-Claude-Code/upenn-BS-ese/02-Degree-Concentrations.md
- Completed Courses: examples/03-Plan-Your-Semester-With-Claude-Code/upenn-BS-ese/03-Penn-Engineering-Freshman-Year-Completed-Courses.md
- Course Pool: examples/03-Plan-Your-Semester-With-Claude-Code/upenn-BS-ese/04-Course-Catalog-Electrical-Engineering-BSE.md

Go ahead.
```

#### 3.5 The "disambiguation" phase

Now Claude is **not** going to jump straight to recommendations. It will:

- Read all four documents (you'll see `Read` tool calls fly by)
- Surface, in **one consolidated message**, everything it's unclear about — for example, "the student says EE + software + AI, but how much long-term interest does he actually have in hardware?" or "is course XYZ being offered next term according to Path@Penn?"
- Possibly come back with one more round of follow-ups once you answer

**This is the most important part of this lesson to actually observe.** Watch how the AI **deliberately drives uncertainty out of the picture** before committing — instead of guessing and hoping.

#### 3.6 The AI runs the framework

Once the gaps are closed, Claude shifts into "autopilot" — running its multi-stage analysis: pulling hard requirements, cross-referencing completed coursework, scoring the course pool against the career goal, optimizing under constraints, flagging uncertainty, drafting the advisor email.

You don't need to babysit this part. Let it cook.

#### 3.7 Receive the structured output

When it's done, Claude will **write a set of files to disk** and then summarize what's where. You'll see a stream of `Write` tool calls. This is the moment where Claude Code earns its keep over the Chat tab: **the deliverables are actual files on your hard drive**, not just text scrolling by.

---

### Exercise 4: Read the case-study output and learn "what good looks like"

**Goal:** Walk through the already-generated output bundle. Pay attention to the **structure, density, and trade-offs** — not just the course list.

A full run produces **six structured documents**. We've already shipped a reference run in the repo so you can read it cold:

[examples/03-Plan-Your-Semester-With-Claude-Code/upenn-BS-ese/output/](examples/03-Plan-Your-Semester-With-Claude-Code/upenn-BS-ese/output/)

Each document plays a different role. Quick tour:

#### [01-decision-report.md](examples/03-Plan-Your-Semester-With-Claude-Code/upenn-BS-ese/output/01-decision-report.md) — Decision Report (the main course)

In a nutshell: the **headline deliverable** for the student — recommended schedule for next term (primary plan + backup), reasoning for each course, risk callouts, and how each course maps to the career goal. **This is the one you absolutely have to read.**

#### [02-student-profile.md](examples/03-Plan-Your-Semester-With-Claude-Code/upenn-BS-ese/output/02-student-profile.md) — Student Profile

In a nutshell: after reading the inputs, the AI **restates its understanding of the student** in structured form. The point is to let the student verify "is this actually a faithful picture of me?" If the profile is off, every downstream decision is suspect.

#### [03-course-pool.md](examples/03-Plan-Your-Semester-With-Claude-Code/upenn-BS-ese/output/03-course-pool.md) — Candidate Course Pool

In a nutshell: takes the hundred-plus catalog and **filters and categorizes it down** to a few dozen candidates, each tagged with a one-line reason for making the cut. Lets you inspect the AI's "long list," not just its "final picks."

#### [04-course-reference.md](examples/03-Plan-Your-Semester-With-Claude-Code/upenn-BS-ese/output/04-course-reference.md) — Course Reference (AI-era view)

In a nutshell: for the key candidates, an **AI-era judgment** on each — what's this course actually worth in 2026? How much could you self-teach with AI? How much needs the classroom and lab? Is this one worth your tuition dollars?

#### [05-advisor-message-draft.md](examples/03-Plan-Your-Semester-With-Claude-Code/upenn-BS-ese/output/05-advisor-message-draft.md) — Email Draft to Academic Advisor

In a nutshell: a **send-ready** English email listing every question the AI couldn't resolve on its own and needs the school to confirm. Student literally just changes the salutation and hits send.

#### [assumptions-and-uncertainties.md](examples/03-Plan-Your-Semester-With-Claude-Code/upenn-BS-ese/output/assumptions-and-uncertainties.md) — Assumptions and Uncertainties

In a nutshell: an **honest "audit log"** — every assumption the recommendation rests on, and every place where the AI is genuinely guessing. This is **the AI annotating its own output's confidence**, which is the single best signal of whether an AI deliverable is trustworthy.

> **Recommendation:** At minimum, read `01-decision-report.md` and `assumptions-and-uncertainties.md` cover to cover. The first shows you what "shipped quality" looks like; the second shows you how a careful AI run **labels its own uncertainty** — which is the litmus test for whether you can trust an AI output.

---

## Reflection: What Did We Learn?

On the surface this lesson did one thing: ran `/course-advisor` and produced a course plan for a UPenn EE sophomore.

Under the hood, four bigger things happened:

- We saw what a skill that **packages domain expertise** actually looks like — not "one prompt," but a full **process with phases, frameworks, and structured deliverables**
- We saw that **preparing inputs is its own job**. None of those four documents existed before the student (with AI's help) made them. **The quality of your inputs sets the ceiling for the quality of your output**
- We watched the AI **refuse to give an answer right away** — it disambiguates first, reasons next, then ships structured outputs. That's the real cadence for serious information work
- We saw the actual difference between Code tab and Chat tab: **it writes files on your disk**. The output is something you can forward, print, archive, or re-use — not a wall of text in a chat bubble

---

## Mentor's Note

**Why this lesson matters more than the first two:**

Lessons 01 and 02 taught you **how to use the tool**. This lesson teaches you **how to do real work with the tool**. Those are very different skills, and the second one is worth ten times the first.

99% of people use Claude like this: open the chat box → type a paragraph → read the reply → if it's not great, type another paragraph → eventually close the tab. That's not much different from Googling. Nothing wrong with it, but it's not unlocking anything special.

What actually makes AI do work *for* you is the pattern this lesson showed:

1. **Figure out which categories of information the decision actually needs**
2. **Prepare that information in a form the AI can digest** (and yes, this step is itself an AI-assisted task)
3. **Decide up front what shape you want the output in** — the more specific the better. Don't say "help me out." Say "I want a decision report, plus a filtered candidate list, plus an email draft."
4. **Have the AI follow a framework you (or a real expert) thought through in advance** — instead of improvising

Can you apply that four-step process to picking courses? Yes. To picking a grad program? Yes. To planning a job search? Yes. To researching a startup idea? Yes. **Any information-heavy decision works.** Course planning is just the example we picked because it's a great teaching case — high stakes, lots of moving parts, real-world.

**Things I want you to walk away with:**

- **AI is an amplifier for expertise, not a replacement.** `/course-advisor` is useful because someone (in this case, me) distilled real advising experience into a skill ahead of time. When you use someone else's skill, you're essentially borrowing their expertise — that's the actual value.
- **Inputs > prompts.** Quit complaining about how generic Claude's answers are. Look at what you gave it first.
- **The "disambiguation" phase is a gift.** The questions Claude asks you are usually questions you hadn't honestly asked yourself. Even if the final answer is meh, you'll come out of the conversation a lot clearer about your own situation.
- **Structured output beats one long blob.** Asking for "five distinct documents" forces Claude to keep each dimension clean and gives you pieces you can re-use. Asking for "a summary" gives you one thing you'll skim once and forget.
- **Skills are something you can write.** `/course-advisor` isn't an Anthropic built-in — it's something we wrote. Once you see how it's structured, you can turn **your own expertise** into a skill and let other people use it. That's what knowledge productization actually looks like in the AI era.

**Next steps:**

When you finish this lesson, take an information project from your own life — picking a grad program, mapping out internships, planning a job-search push, scoping a research project, scoping a side business — and run it through the **same four steps** you saw today. You can use `/course-advisor` as a template, or just open a fresh Claude Code session and walk through it manually. **Don't skip any of the four steps.**

Here's the line I want you to remember: **chatting with Claude all day won't make you better than anyone else. The people who actually know how to put it to work on real information tasks are the real "AI natives" of this era.**

---

## Quick Reference

**Branch for this lesson:**

```
03-Plan-Your-Semester-With-Claude-Code
```

**Slash command:**

```
/course-advisor
```

**Recommended session config:**

- Mode: **Local**
- Branch: `03-Plan-Your-Semester-With-Claude-Code`
- Accept edits: **Ask** (default)
- Model: **Opus** with extended thinking (heavy reasoning task). Sonnet also works to save quota
- Worktree: off

**The four input categories (transferable to any info task):**

- Profile (who you are)
- Requirements (the rules)
- Completed / Done (where you've gotten)
- Pool / Options (what you could do next)

**The four-step methodology (the actual point of this lesson):**

1. Define your information
2. Prepare your information
3. Specify your output
4. Decision logic

**Case-study input documents:**

- [examples/.../01-John-Doe-UPenn-EE-Professional-Development-Plan.md](examples/03-Plan-Your-Semester-With-Claude-Code/upenn-BS-ese/01-John-Doe-UPenn-EE-Professional-Development-Plan.md)
- [examples/.../02-Degree-Concentrations.md](examples/03-Plan-Your-Semester-With-Claude-Code/upenn-BS-ese/02-Degree-Concentrations.md)
- [examples/.../03-Penn-Engineering-Freshman-Year-Completed-Courses.md](examples/03-Plan-Your-Semester-With-Claude-Code/upenn-BS-ese/03-Penn-Engineering-Freshman-Year-Completed-Courses.md)
- [examples/.../04-Course-Catalog-Electrical-Engineering-BSE.md](examples/03-Plan-Your-Semester-With-Claude-Code/upenn-BS-ese/04-Course-Catalog-Electrical-Engineering-BSE.md)

**Case-study output (recommended reading):**

- [examples/.../output/](examples/03-Plan-Your-Semester-With-Claude-Code/upenn-BS-ese/output/)

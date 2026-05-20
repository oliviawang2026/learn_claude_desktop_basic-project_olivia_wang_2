# Plan Your Semester With Claude Code

## Objective

Use Claude Code to do a real piece of information work: plan next semester's courses for an anonymized UPenn Electrical Engineering sophomore. The point isn't the course list — it's learning the four-step methodology for using AI to handle messy, multi-input decisions: define information, prepare information, specify output, and follow a decision framework. You'll run the `/course-advisor` skill end to end against four pre-built input documents and read the six structured output documents the skill produces.

Read the tutorial: [Tutorial](https://github.com/easyscale-academy/learn_claude_desktop_basic-project/tree/03-Plan-Your-Semester-With-Claude-Code/)

## Actionable Items

1. Open Claude Desktop, fire up a Code session against this repo on the `03-Plan-Your-Semester-With-Claude-Code` branch. Use **Local mode**, default **Ask** accept edits, worktree off. Pick **Opus with extended thinking** if you can; Sonnet works in a pinch.
2. Read [.claude/skills/course-advisor/SKILL.md](.claude/skills/course-advisor) and at minimum skim its description so you understand what the skill does *before* you fire it. Especially note its **four input buckets**: Profile, Degree Requirements, Completed Courses, Course Pool.
3. Open each of the four input documents and read them — at minimum the [Profile](examples/03-Plan-Your-Semester-With-Claude-Code/upenn-BS-ese/01-John-Doe-UPenn-EE-Professional-Development-Plan.md), and skim the other three. You need to understand *what good inputs look like* before you trust the output.
4. In the session input box, type `/course-advisor` and hit Enter. Read the entire kickoff message Claude returns — don't skip it.
5. Reply with the four document paths in the format the skill expects (one line per input bucket). Hand it Profile, Degree Requirements, Completed Courses, and Course Pool — all four.
6. Work through the **disambiguation phase** honestly. Answer Claude's clarifying questions in your own words. Don't rubber-stamp anything.
7. Once Claude shifts into autopilot, let it run the full analysis framework. Wait for it to finish writing all output files to disk.
8. Read at least [`01-decision-report.md`](examples/03-Plan-Your-Semester-With-Claude-Code/upenn-BS-ese/output-cn/01-decision-report.md) and [`assumptions-and-uncertainties.md`](examples/03-Plan-Your-Semester-With-Claude-Code/upenn-BS-ese/output-cn/assumptions-and-uncertainties.md) from the reference output bundle, and skim the other four files.
9. Translate the four-step methodology to a project of your own. Pick something real from your life (grad school applications, job search, a research project, etc.) and write down — even just in a notes file — what would go into each of the four steps for *that* project. You don't have to run a full session for it yet; the goal is to prove you can transfer the pattern.

**Estimated time:** 60-90 minutes

## Checklist

- [ ] **Correct branch and session config** - Session is on the `03-Plan-Your-Semester-With-Claude-Code` branch, in Local mode, worktree off, Accept edits on Ask, Opus (or Sonnet) selected.
- [ ] **Skill file inspected** - You actually opened `.claude/skills/course-advisor/SKILL.md` and can summarize, in one sentence, what the skill does and why it's structured into phases.
- [ ] **Four-bucket pattern understood** - You can name all four input buckets (Profile, Degree Requirements, Completed Courses, Course Pool) from memory.
- [ ] **Input documents read** - You read at least the Profile in full and skimmed the other three. You understand that each was AI-assisted to produce, not pre-existing.
- [ ] **`/course-advisor` fired and kickoff read** - You sent the command, received the kickoff message, and read it before replying.
- [ ] **Four inputs handed over by path** - Your reply contained all four document paths, one per bucket, in a format the skill could parse.
- [ ] **Disambiguation engaged honestly** - You answered Claude's clarifying questions thoughtfully (not "whatever you think"). At least one of your answers added new information beyond what was in the input documents.
- [ ] **Skill ran to completion** - Claude executed the full multi-stage framework and wrote a set of output files to disk. You can name where on disk those files live.
- [ ] **Reference output read** - You read `01-decision-report.md` and `assumptions-and-uncertainties.md` from the reference output bundle in full, and skimmed the other four files.
- [ ] **Four-step methodology transferred** - You produced a short notes file (anywhere — `tmp/`, a personal repo, whatever) that lists, for an information project of your own, what would go into each of the four steps: define, prepare, specify output, decision logic.

## Grading Rubric

> **For instructors and reviewers** — Students may skip this section.

- **Right branch and skill loaded:** Confirm the session was on `03-Plan-Your-Semester-With-Claude-Code` and that the `/course-advisor` skill actually surfaced in the slash menu. Wrong branch is an automatic redo.
- **Inputs handed over correctly:** The student's first substantive message to the skill should reference all four input buckets by path. If they pasted full document contents into chat or only handed over a subset, the workflow degrades — flag it.
- **Disambiguation phase shows real engagement:** Look at the chat transcript. Claude asks clarifying questions, and the student's answers should show actual thinking (paraphrasing, adding information, pushing back on assumptions). One-word answers across the board mean they treated the skill like a search engine; that defeats the lesson.
- **Output files were generated and read:** Either the student ran the skill far enough to produce the structured output files themselves, or they read the reference bundle thoroughly. Verify by asking them to name two specific recommendations from `01-decision-report.md` and one item from `assumptions-and-uncertainties.md`.
- **Transfer artifact exists:** The student should produce a short notes file applying the four-step methodology to an information project of their own. This is the actual learning outcome of the lesson. Without it, the student technically ran the skill but missed the point.
- **Understanding check (verbal):** Ask: "Why does the skill ask for those four specific input buckets, and could you make the same skill work for picking a grad program?" A correct answer maps the four buckets to the general "Profile / Rules / Completed / Pool" pattern and confirms it generalizes. A confused or hyper-specific answer ("because that's just what colleges need") means they missed the methodology layer.

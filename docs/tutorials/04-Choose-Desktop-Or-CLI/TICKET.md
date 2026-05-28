# Desktop App or CLI?

## Objective

Read the lesson and walk away with a mental map of when to use Claude Desktop versus when to reach for the CLI. This is a **reading-only** lesson — no Claude session to run, no commands to execute, no deliverables to produce. The goal is comprehension and a calibrated judgment about tooling, not hands-on output. By the end you should be able to (a) name the major AI coding agents on the market, (b) articulate the Desktop vs. CLI trade-off in plain English, (c) recognize a terminal when you see one in a screenshot, and (d) explain why files beat chat logs for real productivity work.

Read the tutorial: [Tutorial](https://github.com/easyscale-academy/learn_claude_desktop_basic-project/tree/04-Choose-Desktop-Or-CLI/)

## Actionable Items

1. Read the README end to end. Don't skim — this is a short lesson, give it the full pass.
2. After Section 1, pause and ask yourself: can you name the four vendors mentioned and their app-form / CLI-form products? If not, scroll back up.
3. Look at the terminal screenshot in Section 3 and **anchor the visual**. You don't need to understand PyCharm or what's on the screen — just internalize "okay, *that* black panel is what people mean by terminal."
4. After Section 5 (chat log vs. file), think back to Lesson 03 — recall that `/course-advisor` wrote a set of `.md` files to disk instead of just chatting at you. That's the principle in action.
5. After Section 6, picture yourself in the mobile / remote-execution scenario. If you can walk a friend through that scenario without rereading, you've got it.
6. Take 60 seconds to ask yourself: *"For the kind of work I usually do, which side of the Desktop/CLI line do I expect to live on?"* No wrong answer — the point is to start forming a preference.

**Estimated time:** 20-30 minutes

## Checklist

- [ ] **Read in full** — you read the README from top to bottom, not just scanned the headers.
- [ ] **Vendor map memorized** — you can name Anthropic, OpenAI, Google, and Cursor and roughly where their app-form vs. CLI-form products sit.
- [ ] **Desktop trade-offs internalized** — you can list two things Desktop is good at and two things it hits a ceiling on, without looking.
- [ ] **Terminal recognized visually** — when someone says "terminal" in a future lesson, you have a picture in your head and don't have to ask what it looks like.
- [ ] **"Chat is fragile, files are durable"** — you can state this principle in your own words and explain why it matters for real work.
- [ ] **Mobile / remote scenario understood** — you can walk through Desktop's mobile + remote-execution killer use case end to end (open phone app → describe task → cloud picks it up → PR appears).
- [ ] **Personal preference formed** — you've spent a minute thinking about whether your typical work leans Desktop or CLI. You don't have to commit, just notice your gut answer.

## Grading Rubric

> **For instructors and reviewers** — Students may skip this section.

- **Vendor landscape recall:** Ask the student to name the four vendors covered and their app-form / CLI-form products. Bonus if they note the pattern (every serious vendor ships both forms). Confusion here means they skimmed.
- **Trade-off articulation:** Ask "Why don't we just use Desktop for everything?" A solid answer cites at least two of: limited parallel session support, app-framing caps flexibility, no IDE-quality full-view, chat-as-fragile-storage. A weak answer ("CLI is just faster") means they didn't engage with the actual content.
- **Files vs. chat principle:** Ask "Why does it matter whether the AI writes to a file versus replies in chat?" Correct answer touches on durability, search, git integration, hand-off, longevity. Should reference Lesson 03's `/course-advisor` output bundle as a concrete example — if they can't, they didn't connect the dots.
- **Mobile scenario coherence:** Ask them to describe the phone use case in their own words. If they can explain that the task runs on Anthropic's remote machines and the result lands as a GitHub PR — not on their phone locally — they understood it. If they think the phone is doing the actual work, they missed the point.
- **Tool-map disposition:** Less a fact check, more a vibe check. The student should treat Desktop and CLI as complementary tools with distinct sweet spots, not as a "lite version vs. real version" hierarchy. If they're already declaring one "obsolete," gently push back.

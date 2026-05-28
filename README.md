# Lesson 04 - Desktop App or CLI?

> By now you can actually get real work done in Claude Desktop. But Claude Code has another life — a **command-line version (CLI)** that runs in your terminal. This lesson is **no-hands** — half an hour of reading to walk away with a clear mental map of when to use which.

---

## Overview

For the last three lessons we've lived inside **Claude Desktop, the GUI app**. But here's the thing — Claude Code is **fundamentally a command-line tool**, and Desktop is just the pretty graphical wrapper around it. There's a whole other way to use it: straight in your terminal.

This lesson is **completely no-hands**. Just read it through. The goal is to build one mental model: *when do I reach for Desktop, when do I reach for the CLI*. Once we get to the CLI lessons later, you'll know exactly why we're switching gears.

This lesson is also a turning point — **once you've finished the Claude Code CLI lessons later in the course, our default environment shifts from Desktop to CLI**. Desktop will still show up, but it won't be the main stage anymore.

## Learning Objectives

By the end of this lesson, you just need to:

1. **Know** what major AI coding agents exist out there today, and where Claude Desktop sits on that map
2. **Understand** the trade-offs between Desktop and CLI — not "which one is better," but "which one fits which job"
3. **Recognize** what a terminal actually looks like, so the upcoming CLI lessons don't blindside you
4. **Get** why we'll lean on the CLI going forward, but why Desktop still earns a spot in your toolbox

## Prerequisites

- You finished Lessons 01-03 and have a feel for the basics of Claude Desktop
- You do **not** need any CLI or terminal background — this lesson gives you a quick taste

## What You'll Build

You'll finish reading this page. **No exercises, no commands to run, no deliverables.** What you walk away with is a **mental yardstick** — when a new task lands on your plate, you'll know whether to reach for Desktop or the CLI.

---

## Reading

### 1. The Big Picture: Claude Desktop Isn't the Only Game in Town

The AI coding agent space right now roughly looks like this:

- **Anthropic** — Claude Desktop (what we've been using) + Claude Code (CLI)
- **OpenAI** — ChatGPT Codex (the app form is the closest cousin to Claude Desktop)
- **Google** — Antigravity
- **Cursor** — an IDE-shaped AI coding environment

Every company picks its own trade-offs, but there's a clear pattern: **the same company usually ships both an "app form" and a "CLI / IDE form."**

The **app forms** (Claude Desktop, ChatGPT Codex) share a vibe: polished UI, clean chat-style interface, the user just **describes what they want** — no developer tooling required. Great for newcomers.

But a polished app is still an app. The moment your task gets non-trivial, the walls start showing. That's what the next sections are about.

---

### 2. What Desktop is Good At (and Where It Hits a Ceiling)

**Where it shines:**

- **Zero barrier to entry** — no terminal, no git, no developer chops required. You open the app, click a few buttons, you're in.
- **Friendly UI** — chat, file browser, usage dashboard, all in one window. Visually clean.
- **Mobile works too** — this is Desktop's secret weapon, and we'll come back to it.

**Where it hits a ceiling:**

- **You can't see the whole picture** — sure, Desktop lets you browse files and view diffs, but at heart **it's still a chat app**, not a real dev environment. You can't keep five or six files open side-by-side watching Claude work, and you can't bounce over to another folder to verify something the second Claude finishes.
- **Flexibility is capped by the app's framing** — the app is what the app is. Running three or four sessions in parallel? Doable, but you're working against the app's design, not with it. A terminal gives you way more headroom here.
- **The chat looks great but doesn't keep well** — important enough to get its own section below.

> **Key insight:** Desktop isn't the "lite version." It's purpose-built for *lightweight, conversational, zero-friction* work, and it nails that. What it's **not** built for: complex, parallel, deliverable-heavy work.

---

### 3. What Does a Terminal Even Look Like? Here's a Picture.

![A terminal embedded inside PyCharm](./img/04-Choose-Desktop-Or-CLI/04-Choose-Desktop-Or-CLI-01.png)

That **black window that looks like an old-school command prompt** — that's a **terminal**. The full screenshot is **PyCharm** (a Python IDE), but **don't get hung up on PyCharm itself** — focus on that black panel in the middle.

Why am I showing you this? Because you haven't touched a CLI yet, and you don't have a mental image to attach the word "terminal" to. Here's the gist:

- VS Code, PyCharm, the whole JetBrains family — **basically every IDE ships with a built-in terminal**.
- It's not a separate app, it's a **command-line interface** — you type, it runs, it types back.
- Totally different paradigm from Desktop's "pretty UI + chat bubbles."

> **Key insight:** Claude Desktop actually has its own terminal-like surface too, but **running Claude Code in a real terminal inside an IDE** is a different experience entirely. You'll see for yourself in the CLI lessons. For now, just clock the visual — "okay, *that* is what people mean by terminal" — and don't get sucked into PyCharm itself.

---

### 4. What's Actually Great About the CLI?

The CLI is not some "old-school relic." On the **productivity** axis, it's a tier above Desktop:

- **You can spin up multiple terminals at once** — each one running its own Claude Code session, no stepping on each other. Three or four tasks pushing forward in parallel without breaking a sweat.
- **It lives inside your normal dev environment** — your IDE shows you the file tree, the exact diffs Claude made, build output, and the chat log all at the same time. No bouncing between windows.
- **Plays nice with git and the file system** — the terminal is also where you run `git`, so the second Claude finishes, you `git diff` to inspect everything. Don't like it? Roll it back on the spot.

But there's a cost: **you need at least a little familiarity with terminals and git.** For a lot of people, that black box is genuinely intimidating. No shame in that — that's exactly why this course starts with **Desktop first**.

---

### 5. The Underrated Comparison: Chat Log vs. File

Burn this one into your brain regardless of which tool you end up using:

**A chat log disappears when you close the window. A file on disk sticks around.**

Desktop's chat UI is gorgeous — Markdown, syntax highlighting, fold/unfold, the works. But the truth is: **chat logs are fragile by nature.** Close the session, sure you can scroll back, but searching, quoting, building on top of it later — all clunky. Delete a session by accident and there's nothing to recover.

**Files, on the other hand, are durable.** When Claude writes its analysis straight into a `.md` on your disk, that content is *yours* — you can edit it, commit it to git, send it to a coworker, come back to it three months later and still find it. That's exactly why in Lesson 03, `/course-advisor` finishes by **writing a whole set of structured documents to disk** instead of just typing them into chat.

> **Key insight:** When productivity matters, push the AI to **talk less, write more files.** The more you work with the CLI, the more you'll feel it — *"output landed in a file"* is worth more than *"AI gave a nicely formatted reply in chat."*

---

### 6. Desktop Still Has a Killer Use Case: Mobile

So with all that CLI praise — is Desktop a dead format? **Not even close.** Desktop has one thing the CLI will *never* do: **your phone.**

Picture this:

- You're out for the weekend with just your phone, no laptop in sight.
- You open Claude Desktop on your phone.
- Your repo is already wired up to GitHub.
- You message: *"Go fix that bug from yesterday, add a test, open a PR."* Then you lock your phone.
- That task gets handed off to **Anthropic's cloud machines** — they clone your repo, run Claude Code on it end-to-end, and push the changes back to GitHub.
- Half an hour later your phone buzzes: PR's up. Glance at the diff — merge it into `main` if it looks good, or kick it back for another round.

**You never touched a computer. Never typed a command.** That's Desktop's killer scenario — **dead time + remote execution**. There's nothing the CLI can do for you when you're standing in line at the coffee shop.

> **Key insight:** Don't treat this as either/or. Desktop and the CLI are **complementary**, not rivals. Once you're shipping real work, you'll use both — heavy lifting in the CLI, quick ideas and on-the-go stuff in Desktop or the mobile app.

---

## Reflection: What Did We Learn?

No hands today, but you should walk away with these calls:

- **The AI coding agent space is bigger than Claude Desktop** — Codex, Antigravity, Cursor are all in this race, and every player has both an "app" lane and a "CLI / IDE" lane.
- **Desktop is for**: lightweight, conversational, no-barrier, mobile. Easy on-ramp, doesn't ask you to know what a terminal is.
- **CLI is for**: complex tasks, parallel sessions, tight coupling with git and the file system, real productivity. Requires a bit of terminal comfort.
- **Chat logs are fragile, files are durable** — push the AI to write to files, not just talk in chat.
- **Once you've finished the Claude Code CLI lessons later in the course, our default environment switches to CLI.** Desktop isn't going away, it's just moving from main stage to supporting role.

---

## Mentor's Note

**No tool is "the best" — only "the right one for the job."** Sounds like a fortune cookie, but here's the actual mistake 90% of people make: they learn one tool and use it for everything. When all you have is a hammer, every problem looks like a nail.

I'm having you stop and just read this lesson because I want you to **draw a tool map in your head first**. Desktop occupies a spot on that map. The CLI occupies another spot. When the next lesson starts hitting the CLI, you won't ask *"wait, is Desktop dead now?"* — you'll know exactly **where the boundary between the two tools is**.

Going forward, once we shift into CLI mode, that's the default frame I'll teach from. But I'll call Desktop back when it makes sense — *"hey, by the way, this is a thing you could totally do from your phone"* — so the muscle memory stays warm.

---

## Quick Reference

**Branch for this lesson:**

```
04-Choose-Desktop-Or-CLI
```

**Major AI coding agents at a glance (keep this map in your head):**

| Vendor | App form | CLI / IDE form |
|--------|---------|----------------|
| Anthropic | Claude Desktop | Claude Code (CLI) |
| OpenAI | ChatGPT Codex | Codex CLI |
| Google | — | Antigravity |
| Cursor | — | Cursor (IDE) |

**Desktop vs. CLI in one breath:**

- **Desktop** — zero barrier, friendly UI, works on your phone; but the app's framing caps you on big parallel work.
- **CLI** — flexible, high-productivity, multi-window parallel, lives next to git and your files; but expects a bit of terminal comfort.

**Things to remember:**

- Chat logs vanish when the window closes — **files on disk are the durable output.**
- Push the AI to **talk less, write more files.**
- No tool is "the best" — **only the right tool for the job.**

# Lesson 02 - Use Claude Code in Claude Desktop

> Use this repo as your sandbox. Open it in Claude Desktop's **Code** tab, fire off the slash command `/learn-claude-code-in-claude-desktop`, and let Claude itself walk you through the official docs while you click around.

![Code tab main view](./img/02-Use-Claude-Code-In-Claude-Desktop/02-Use-Claude-Code-In-Claude-Desktop-01.png)

---

## Overview

In Lesson 01 you got Claude Desktop installed and learned to spot the Chat, Projects, and Code entry points. This lesson is where we finally crack open that third one — **Code** — the one that looks the most intimidating on the sidebar.

Don't let the name spook you. "Code" in Claude Desktop isn't narrowly "write me a Python script." It's the GUI shell for **Claude Code**, Anthropic's command-line AI coding agent. Translation: you don't open a terminal, you don't memorize commands. You point Claude at a folder on your hard drive and it can read, edit, and create files in that folder for you. That's it. Whether the folder holds Python or a pile of meeting notes is up to you.

This lesson is fully hands-on. You'll clone this repo, point Claude Desktop's Code tab at it, fire off a slash command we wrote for you, and let Claude play the role of your personal tour guide for the rest of Claude Code's features.

## Learning Objectives

A lot of folks freeze the first time they open Code tab. Not because it's actually hard — but because the setup screen throws **a handful of choices at you all at once**: Local or Remote? Which folder? Which branch? Worktree on or off? What's "Accept edits"? Each switch looks like an "advanced setting," but in reality you'll keep the defaults 90% of the time. This lesson's whole job is to demystify that setup bar so you can spin up a session in 10 seconds the next time.

By the end of this lesson, you will:

1. Open a brand-new **Local Code session** in Claude Desktop, pointed at any folder on your computer
2. Read every option on the session bar — Local vs. Remote, folder, branch, worktree, accept edits, model — and know which default to pick
3. Use **slash commands** to fire pre-canned skills instead of typing a five-sentence prompt every time
4. Read the **usage dashboard** in the lower-right so you know how much of your quota is left — no more "wait, why is Claude suddenly slow?" surprises

## Prerequisites

- You finished **Lesson 01** — Claude Desktop is installed and you can sign in
- A GitHub account (you'll clone or import this repo)
- **Git** installed locally (macOS usually ships with it; on Windows grab [Git for Windows](https://git-scm.com/download/win))
- You know how to run `git clone` in a terminal, or you're comfortable with a GUI client like GitHub Desktop

## What You'll Build

A local clone of this repo, a working Claude Code session pointed at it, and a conversation where you type `/learn-claude-code-in-claude-desktop`, Claude loads three official reference docs, lays out a learning checklist, and asks you where you want to start. By the time you finish, you'll have the full muscle memory for the core Claude Code in Claude Desktop loop.

---

## Exercises

### Exercise 1: Get this repo onto your computer

**Goal:** Get a local copy of this repo so Claude Desktop has something to point at.

**What to do:**

You've got two options. **Go with Option B** if you have any plans to save your own notes or edits.

**Option A — Just clone it (fine if you only plan to read along):**

1. Open a terminal (Terminal / iTerm on macOS, PowerShell on Windows).
2. `cd` into wherever you keep code projects, e.g. `cd ~/Documents/GitHub`.
3. Run: `git clone https://github.com/MacHu-GWU/learn_claude_desktop_basic-project.git`
4. Run: `cd learn_claude_desktop_basic-project`

**Option B — Fork it to your own GitHub first, then clone (recommended):**

1. Open the original repo in your browser and hit the **Fork** button in the top-right (or use GitHub's **Import repository** if you want a clean copy without the fork relationship).
2. On your forked repo, click the **Code** button to grab your own git URL.
3. Clone *your* copy: `git clone https://github.com/<your-username>/learn_claude_desktop_basic-project.git`

**Why Option B is worth the extra 30 seconds:** Once you start chatting with Claude, you'll probably want to scribble notes, commit a tweak here and there, or save a milestone. Having your own copy means you can push changes whenever you want — no "I don't have write access" headaches later.

**What you'll notice:**

There's a `.claude/` folder in the repo. That's the magic ingredient — it's how Claude Code knows this repo has custom skills bundled with it. The commands you'll see in a minute when you type `/` mostly come from there.

> **Key insight:** Clone it somewhere **you'll remember** — Desktop, Documents/GitHub, whatever works. You'll need to point Claude Desktop at that folder in a couple minutes, and digging through Finder looking for it kills the momentum.

---

### Exercise 2: Open the Code tab and get ready for a new session

**Goal:** Get comfortable with the Code tab layout and open the "pick a folder" dialog.

![Code tab main view](./img/02-Use-Claude-Code-In-Claude-Desktop/02-Use-Claude-Code-In-Claude-Desktop-01.png)

**Walk the screenshot with me:**

- **The `</> Code` tab in the top-center** (red box) — this is home base for the whole lesson. Don't accidentally click `Chat` or `Cowork` next to it.
- **`+ New session` in the top-left sidebar** (red box) — every fresh conversation starts here.
- Below that, the sidebar lists **Routines** (scheduled tasks — that's Lesson 03's topic), **Customize**, and **More**. Just remember where they live for now; we're not opening them today.
- **The `Open folder...` popover in the middle** (red box) — this appears after you hit `+ New session` and asks you to pick a folder on your machine. There's also a **Recent** list of folders you've used before.
- **`Local` button in the lower-left** (red box) — controls *where* the session runs. We'll dig into this in Exercise 3; just notice it's there.
- **The `Select folder...` button** (red box) — pops up the OS-native file picker so you can browse to your folder.

**What is the Code tab, really?**

Claude Code started life as a **command-line tool** — a CLI you'd run from Terminal. Claude Desktop packages that same engine inside a graphical interface and parks it on this tab. The fundamental difference between Code tab and Chat tab is this: **a Code session is bound to a specific folder on your computer.** Claude can read every file in that folder, edit them, and create new ones. That's why the very first thing it asks you is to pick a folder.

**What to do:**

1. Open Claude Desktop and click the **Code** tab at the top.
2. Click **+ New session** in the left sidebar.
3. The folder picker shows up. You'll see a **Recent** list (probably empty if this is your first time on this repo) and a **Select folder...** button at the bottom.
4. Click **Select folder...**, navigate to wherever you cloned `learn_claude_desktop_basic-project`, and pick that folder.

> **Key insight:** Every Code session is **glued to one folder**. Want to switch projects? Start a new session — there's no "change folder mid-conversation" option.

---

### Exercise 3: Configure the session and hit enter

**Goal:** Set every option in the session bar to its right value, then start the session.

![Session configuration bar](./img/02-Use-Claude-Code-In-Claude-Desktop/02-Use-Claude-Code-In-Claude-Desktop-02.png)

Once you've picked a folder, a whole row of configuration controls appears under the input box. Each one is a button that changes how the session behaves. We'll go through them one red box at a time — read the explanation, then make the setting.

#### 3.1 `Local` (lower-left red box) — Local session vs. Remote session

In the lower-left corner you'll see **Local** (you can also flip it to Remote). For a beginner, **always pick Local**:

- **Local session** — runs on **your computer**. Claude can read and write files on your hard drive. This is what we want.
- **Remote session** — runs on **Anthropic's cloud machines**. It **cannot touch your local files**. It's useful for pure-thinking work or for running headless tasks against a GitHub repo, but it's not what we're doing today.

> **Key insight:** Remote isn't the "better" version of Local — it's a different tool for a different job. If you want Claude to edit a file sitting on your desktop, you need Local. Period.

**Setting:** Confirm this reads `Local`.

#### 3.2 Folder button (red box, shows `learn_claude_desktop_...`)

This is the folder you picked in Exercise 2. Double-check it points at the right place. Click it to repick if you grabbed the wrong one.

#### 3.3 Branch button (red box, shows `02-Use-Claude-Code-In-Clau...`)

Claude Desktop notices the folder is a git repo and asks **which branch** to work against. The default is whatever you currently have checked out.

**Setting:** Open the dropdown and pick **`02-Use-Claude-Code-In-Claude-Desktop`** — the official branch for this lesson. If your clone defaulted to `main`, switch over now, or the `/learn-claude-code-in-claude-desktop` skill won't show up (it only lives on this branch).

> **Key insight:** In this course, each branch *is* a separate lesson. The materials, skills, and tickets for each lesson live on their own branch. Wrong branch = wrong classroom.

#### 3.4 `worktree` toggle (red box)

There's a small **worktree** switch next to the branch button. Quick explainer:

- A **git worktree** is an advanced git feature. Think of it as a "parallel universe" — same repo, but a second branch checked out into a separate folder, so you can have branch A active in your main directory and branch B active in the worktree at the same time without stepping on each other.
- Claude Desktop's worktree switch is meant for when you want **multiple Code sessions running side by side, possibly editing the same files**. Each session gets its own worktree so they can't clobber each other.

**Setting:** **Beginners, leave it OFF.** You're only running one session right now — there's no parallel universe to worry about. Come back to this once you're running three sessions in parallel and they start fighting.

#### 3.5 `Accept edits` (lower-left red box) — three edit modes

In the lower-left is the **Accept edits** mode switch. This is Claude Code's core safety mechanism — it controls whether Claude has to **ask you before changing a file**. The three modes:

- **Ask (the default)** — Claude pops up a confirmation every time it wants to change a file. You click Approve and only then does it write. **Strongly recommended for beginners.** This is what the course will use end-to-end.
- **Auto-accept edits** — Claude just writes the change without asking. Good for when you already trust what it's doing and don't want to be interrupted every two seconds.
- **Plan mode** — Claude only writes a *plan* of what it would do. It will **not** touch any files. Great when you want to inspect its thinking before greenlighting anything.

**Setting:** Leave this on **Ask**. Don't flip it to Auto just because it "sounds faster."

> **Key insight:** Ask mode is your safety net. Every time Claude wants to modify a file, you get an `Approve / Reject` popup. Don't disable that until you really know what you're doing.

#### 3.6 Model selector (lower-right red box, shows `Sonnet 4.6 · Medium`)

This sets which model the session uses. The default is Sonnet, and we're sticking with it — it's the daily-driver pick: smart enough for almost anything, and it doesn't burn through your quota the way Opus does. You'll see Opus and Haiku in the dropdown, but we won't switch today.

#### 3.7 Input box + Enter button (red boxes)

- **Input box** (`Describe a task or ask a question`) — **leave it empty for now**. Exercise 4 is where we'll type into it.
- **Enter button** (the arrow on the far right of the input) — we'll click this once we type a command in Exercise 4.

**One general note:**

You'll re-set this bar every time you start a brand-new session. The good news: Claude Desktop remembers your last choices, so the defaults are usually already correct the second time around.

---

### Exercise 4: Fire off a slash command

**Goal:** Use `/` to pop open the command menu and pick the skill we built for this course.

![Typing / to trigger the command menu](./img/02-Use-Claude-Code-In-Claude-Desktop/02-Use-Claude-Code-In-Claude-Desktop-03.png)

**Walk the screenshot with me:**

- **The popover in the lower-left** (red box, shows `learn-claude-code-in-claude-desktop`) — this is the **command palette**. The instant you type `/` in the input, this menu shows up listing the skills you can fire. The more characters you type, the tighter it filters.
- **`/learn-claude-code` in the input box** (red box) — note we **only typed part of the name** on purpose. The command palette does fuzzy matching, so we don't have to type the whole thing.
- **The description bubble on the right** (large red box) — hover (or arrow-key to) a command and you get its **full description**: "Interactive guided tour for learning Claude Code inside Claude Desktop..." This is how you know what a command does before you fire it.
- **The Enter arrow in the lower-right** (red box) — once the command is auto-completed, hit this to send.

**What is a slash command?**

When you type `/` in the input box, a **command palette** appears listing every skill / command available in this session. Some of those come bundled with Claude Desktop itself (`/help`, `/loop`, etc.), and some are **custom skills defined in the repo** (anything under `.claude/skills/`).

Our repo defines one: `learn-claude-code-in-claude-desktop`. When you fire it, Claude automatically loads the playbook we wrote and becomes your personal tutor — you don't have to type out a giant "please act like a teacher and walk me through Claude Code" prompt every time.

> **⚠️ First-message gotcha — read this BEFORE you hit Enter!**
>
> 🐣 When you spin up a brand-new Code session, Claude Desktop has to **scan the folder** before it knows about the repo's custom skills (everything under `.claude/skills/`). That scan kicks off **when you send your first message** — not when you open the session.
>
> 🥚 Chicken-and-egg problem: if your *very first* message is a slash command, the command palette may not list our `/learn-claude-code-in-claude-desktop` yet, because the folder hasn't been read in. You type `/` and... it's not there. Many students hit this on day one and assume the skill is broken. It isn't — the session just hasn't done its initial read yet.
>
> 🪄 **The workaround:** make your first message a tiny warm-up so Claude does the folder-read pass first. Just send:
>
> ```
> who are you? answer me in one sentence.
> ```
>
> It's a one-line reply, costs almost nothing, but it forces the load. From your **second** message onwards, every skill in `.claude/skills/` shows up in the `/` palette — including the one we're about to fire. ✅

**What to do:**

1. Click into the input box (`Describe a task or ask a question`).
2. Type a forward slash `/`. The command palette pops open immediately, listing every available skill.
3. Keep typing: `/learn-claude-code` (**don't finish it yet**). The palette fuzzy-matches and narrows the list down to commands containing `learn-claude-code`. You'll see `learn-claude-code-in-claude-desktop` in the results.
4. Hover or arrow-key onto that entry. The description bubble on the right tells you what the skill does.
5. Press **Tab** (or click the entry) and the command auto-completes into the full `/learn-claude-code-in-claude-desktop`.
6. **Now press Enter** to send.

**What you'll notice:**

- The command palette uses **fuzzy match**, not prefix match. Typing `learn-claude` or even `claude-code-in` will still surface the right skill.
- Every command shows a **description bubble** on hover/select. That's your "should I actually run this?" check.
- Commands take **arguments**. You can type the command and then a normal sentence after it — e.g. `/learn-claude-code-in-claude-desktop talk to me in english` — and the argument gets handed to Claude along with the skill.

> **Key insight:** Slash commands are how Claude Desktop turns "I'm going to type the same long prompt every Tuesday" into "I'll just hit `/` and pick it." One keystroke, full playbook.

---

### Exercise 5: Finish the command, start the interactive lesson, and read the usage dashboard

**Goal:** Actually run `/learn-claude-code-in-claude-desktop`, and along the way learn to read **the little dial in the lower-right** — possibly the most important UI element nobody talks about.

![Learning checklist after firing the command](./img/02-Use-Claude-Code-In-Claude-Desktop/02-Use-Claude-Code-In-Claude-Desktop-04.png)

**Walk the screenshot with me:**

- **The command pill at the top** (red box, shows `/learn-claude-code-in-claude-desktop talk to me in english`) — that's the command you just sent. Claude Desktop renders the slash command part as a styled "pill," with any free-text arguments attached after it.
- **The middle area (Claude's reply)** (large red box) — Claude loaded the docs (`Read 3 files`), called out that docs 01 and 02 are duplicates, and then **generated a learning checklist** broken into Stage 1 (Getting Started), Stage 2 (Core Workflow Features), and Stage 3 (Advanced).
- **The usage panel in the lower-right** (large red box) — Context window plus Plan usage (5-hour limit, Weekly · all models, Weekly · Claude Design, Sonnet only). This is the **usage dashboard**.
- **The little circle icon in the very lower-right** (red box, next to `Sonnet 4.6 · Medium`) — that's the **entry point** for the usage dashboard. By default it just shows as a small dial whose color and fill reflect your usage. **Click it** and the detail panel above expands out.

**What to do:**

1. After you hit Enter, Claude will say "Let me load the three reference docs now," then you'll see a `Read 3 files` indicator. That's it pulling in the three docs from `.claude/skills/learn-claude-code-in-claude-desktop/reference/`.
2. Next it lays out the **learning checklist**, organized by stage:
   - Stage 1 — Getting Started (what the Desktop app is, the three tabs, install + sign in, first session)
   - Stage 2 — Core Workflow Features (permission modes, diff view, adding context, parallel sessions, side chat, ...)
   - Stage 3 — Advanced (Routines / scheduled tasks, local vs. cloud, worktree, permissions, missed runs)
3. Claude asks you: which item do you want to start with? Sequential walk-through, or jump to a specific topic?
4. **Steer the conversation however you like.** You can say "Start at 1.1 and go in order," or "Jump straight to 2.5 parallel sessions," or "Just explain what worktree is." Total freedom.
5. After each item, Claude will ask "Move on, or want to try it hands-on first?" — and **if you want to try it, actually try it.** Mid-lesson it might mention "you can drag and drop files into the input" — go drag one in. It might mention "Plan mode" — actually flip the switch and send a task. Watch what happens.

**The main event: reading the usage dashboard in the lower-right**

The large red box on the right of the screenshot is **the single most overlooked thing in Claude Desktop**. Click the small dial in the very lower-right (next to the model name) and the detail panel pops up with these meters:

- **Context window** `30.7k / 200.0k (15%)` — how much of this conversation's context window you've used. You've burned 30.7k tokens in this session out of a 200k cap. When it hits ~90%, Claude auto-compacts older history. You don't have to manage this.
- **5-hour limit** `2% · resets 4h` — your usage in the last rolling 5-hour window. Hit 100% and you'll be rate-limited until the window resets (4 hours from now).
- **Weekly · all models** `16% · resets 2d` — usage across *all* models combined over the week. Resets in 2 days.
- **Weekly · Claude Design** `0%` — Anthropic carves out a separate weekly bucket for premium-tier models (exactly what shows up here depends on your plan).
- **Sonnet only** `0% · resets 2d` — a Sonnet-specific weekly bucket.

The reading rule is dead simple: **whichever meter is closest to 100% is the one that's about to bite you.**

**What you'll notice:**

- The dashboard is **shared across all your Code sessions**. Working in repo A all morning, then switching to repo B, doesn't reset anything — it's the same quota pool.
- Your specific quotas depend on your subscription (Pro / Max / Team / Enterprise). Learn to read **your** meters, don't worry about what someone on Reddit is bragging about.
- **Don't panic over the Context window meter** — that's just "how full is this one conversation." It does not eat into your subscription. The Weekly / 5-hour meters are the ones that affect your plan.

> **Key insight:** Build the habit of glancing at that dial before you start a new session. Knowing "I've got 30% of my weekly budget left" beats finding out mid-conversation that you've been throttled.

**About the icons in the upper-right of the screenshot:**

You'll spot a few unlabeled icons (notepad, sidebar toggle) in the upper-right. **We deliberately didn't break those down** — they're harmless to click, and the fastest way to learn a new tool is to poke around. Go explore them yourself after you finish the checklist. You're not going to break anything.

---

## Reflection: What Did We Learn?

Quick recap of what you just pulled off:

- Cloned (or forked + cloned) the course repo so Claude Desktop has a real folder to work in
- Started a fresh Code session end-to-end: **Local mode**, the right folder, the right **branch**, **worktree off**, default **Ask** accept edits, default **Sonnet** model
- Used a **slash command** to fire a pre-built skill, with fuzzy matching to find it fast
- Learned to read the **usage dashboard** in the lower-right — context window vs. plan usage, and what each meter actually means

That covers roughly **80% of day-to-day Claude Code in Claude Desktop**. The remaining advanced bits (parallel sessions, worktree, routines, plan mode) you can pick up on demand by running `/learn-claude-code-in-claude-desktop` whenever you want a guided tour.

---

## Mentor's Note

**Why this lesson matters:**

Lesson 01 got Claude Desktop on your machine. Honestly though — Chat tab is fine, Projects is fine, but the thing that actually makes Claude Desktop a step up from the web version is **this Code tab**. It's the moment Claude stops being "a smart chatbot in my dock" and becomes "an assistant that can actually touch the files on my computer." That jump is bigger than it looks.

Most people stall at Code tab not because it's hard, but because the **setup screen has eight knobs on it** the first time you see it: Local or Remote? Which branch? Worktree? Accept edits? Half of those sound like they require a CS degree. My whole agenda for this lesson is to settle that — show you what each knob does, tell you which default to keep, and get you to the point where you can spin up a session without thinking about any of it.

**What I want you to take away:**

- **Code tab is not just for programmers.** It's for anyone who wants an AI that can touch a folder on their computer. Organizing a giant pile of PDFs? Maintaining a personal wiki? Batch-renaming a thousand photos from your last road trip? All Code tab territory. You don't need to write a single line of code.
- **Slash commands are where the real productivity is.** Instead of typing the same 200-word prompt every week, write it down once as a skill in `.claude/skills/`, then fire it with a `/`. Use the ones other people wrote (like the one in this lesson). Eventually write your own.
- **Learn to read the usage dashboard.** Glance at it a few times this week and you'll develop an instinct for "this task is a Haiku job, this one's a Sonnet job, and I should save Opus for the hard stuff." That intuition saves you from getting throttled at the worst possible moment.
- **Always start in Ask accept-edits mode.** Auto-accept feels efficient until Claude rewrites a file you didn't want rewritten. Trust gets built over time, not handed over on day one.

**Next steps:**

After you finish all the exercises, run `/learn-claude-code-in-claude-desktop` and **actually dig into at least 3-4 of the topics on its checklist** — not all of them, but enough that you've tried each thing it talks about with your own hands at least once. Drag a file in. Flip Plan mode on. Watch a diff. Reading about a tool and using a tool are not the same.

Lesson 03 will cover **Routines / scheduled tasks** — getting Claude to run on a timer, like a coding-aware cron job. Before you get there, get the basics in this lesson locked in.

---

## Quick Reference

**Repo:**

```
https://github.com/MacHu-GWU/learn_claude_desktop_basic-project
```

**Branch for this lesson:**

```
02-Use-Claude-Code-In-Claude-Desktop
```

**Slash command this lesson uses:**

```
/learn-claude-code-in-claude-desktop
```

**Recommended defaults for a new session:**

- Mode: **Local**
- Branch: the lesson's branch
- Worktree: **off**
- Accept edits: **Ask** (default)
- Model: **Sonnet** (Medium)

**Where the usage dashboard lives:**

- The **small circular dial** in the lower-right of the input box, next to the model name. Click it to expand the Context window + Plan usage panel.

**Key files / directories:**

- `.claude/skills/learn-claude-code-in-claude-desktop/SKILL.md` — the skill that powers this lesson
- `.claude/skills/learn-claude-code-in-claude-desktop/reference/` — the three official docs the skill loads

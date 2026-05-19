# Lesson 01 - Download and Install Claude Desktop

> Get Claude Desktop installed on your computer, sign in, and learn your way around the main interface — your first step into a desktop-native AI workflow.

![Claude Desktop main interface](./img/01-Download-and-Install-Claude-Desktop/01-Download-and-Install-Claude-Desktop-01.png)

---

## Overview

Welcome aboard! Before we dive in, a quick pat on the back — if you found your way to this course, you've almost certainly spent some time on the web version of Claude (claude.ai). You've chatted with it, asked it to summarize a long PDF, maybe had it draft an email or two. This lesson is about taking the next step: pulling Claude out of the browser and onto your desktop.

We're going to assume you're already comfortable with the basic ideas from the web version — things like **Chat** and **Projects**. We're not going to re-explain those from scratch. What we **are** going to focus on is the question most people skip: *if the web version works fine, why install a desktop app at all?*

## Learning Objectives

It's a fair question. Most people's first reaction to "desktop version" is, "I'm doing fine in Chrome — why add another app to my dock?" That's a reasonable instinct, and the answer is worth getting right early: the desktop and the web aren't the same product in two packages. They're **two tools with different jobs**. Once you understand the split, you'll know which to reach for, and you won't be that person who installs an app, opens it twice, and forgets about it.

By the end of this lesson, you will:

1. Explain the real differences between Claude Desktop and the web version, and know which one fits which kind of work
2. Have Claude Desktop downloaded, installed, and signed in on your machine
3. Recognize the three key entry points in the main interface (Chat, Projects, Code) and know what each one is roughly for
4. Know how to switch models (Opus / Sonnet / Haiku) so you stop hitting usage limits by accident

## Prerequisites

- A macOS or Windows computer
- An email address you can check easily (we'll need it for a sign-in code)
- Some prior exposure to [claude.ai](https://claude.ai) — you've used Chat, you've at least seen Projects
- A working internet connection

## What You'll Build

A computer with Claude Desktop installed and logged in, with a main window that looks just like the screenshot above. You'll be able to start a fresh conversation, pick a model, and point to the three core entry points — Chat, Projects, and Code — without having to hunt for them.

---

## Key Concepts

### Desktop vs. Web — what's actually different?

This is the part we have to get right up front, because it shapes how you'll use the tool from here on.

**Things the web version does that the desktop can't really match:**

- **It's always the newest version.** No download, no install, no "update available" nag. Whatever Anthropic ships on Tuesday, you're using on Tuesday. The desktop app has to be updated (auto or manually), so it always trails the web by a little.
- **Multiple windows, in parallel.** On the web you can spin up three browser tabs — one polishing your resume, one drafting a follow-up email, one helping you plan a trip to Yellowstone — and they don't step on each other. The desktop app is one application with one main window, so juggling several conversations at once feels less natural. (Not impossible, just not as smooth as opening three Chrome tabs.)

**Things the desktop version does that the web can't:**

- **It can see your local files.** All those documents scattered across your Desktop, Downloads folder, and `~/Documents` — the web version can't reach any of that without you uploading one file at a time. The desktop app can read your local file system directly, and that single difference is a game-changer once you start doing serious document work, research notes, or any kind of cross-file lookup.
- **Smoother native integration.** Voice input works better when an app can talk to your mic directly. Same with global hotkeys, system tray access, and just generally feeling like a part of your OS rather than a tab among many.

**So which should I use?**

The honest, practical answer:

- If your AI work is mostly Q&A, writing assistance, and the occasional brainstorm — and you like keeping several conversations open at once — **the web version is plenty**.
- If your work involves a lot of local files (research, document review, organizing notes, pulling info out of PDFs sitting on your hard drive), or you want AI to feel like part of your desktop instead of a website you visit — **the desktop app is a clear upgrade**.

If you're not a hardcore software developer — meaning you're more often in Google Docs, Notion, and Finder than in a terminal — the desktop app is probably the better home base for you. That's exactly the audience this course is built for.

### The three key entry points on the main screen

When you open the desktop app, you'll see a few items in the left sidebar. For this lesson, all you need to do is **recognize them** — we'll teach you how to actually use them in later lessons.

- **Chat** — One-off conversations, same idea as starting a new chat on the web. Lightweight, not tied to any project.
- **Projects** — A workspace that bundles related chats, files, and custom instructions together. Great for ongoing work or anything you'll come back to over and over.
- **Code** — This is the heavyweight option that lets Claude operate directly on local folders and files. We're **not** going to unpack it in this lesson — there's a whole separate lesson coming up on it.

> **Heads up:** If the tab labels in your app are slightly different from the screenshot (say, you see a "Cowork" tab), don't panic. Claude Desktop updates its labels from time to time, but the three core ideas — Chat, Projects, Code — are stable.

### Picking a model: Opus, Sonnet, or Haiku?

In the bottom-right of the message input box, there's a model selector. You'll see Opus, Sonnet, and Haiku as options (with version numbers attached — Opus 4.7, Sonnet 4.6, Haiku 4.5, and so on; the numbers keep moving forward over time).

Most people's first instinct: "Obviously, pick the strongest one!" That's a classic mistake, because the models don't just differ in capability — they differ in **usage limits**. Pick wrong and you'll be two hours into your day when Claude tells you, "You've hit your limit, come back in a few hours."

- **Opus** — The flagship. Strongest at deep reasoning, complex analysis, and hard coding problems. Also the strictest usage limits. Burn it on small talk and you'll cap out quickly. **Save it for the genuinely hard stuff.**
- **Sonnet** — The sweet spot, and what we **strongly recommend as your default**. Writing, document work, research, business Q&A — Sonnet handles all of it well, with much more breathing room on usage.
- **Haiku** — The fast, lightweight option. Great for short rewrites, summaries, quick translations, and anything that doesn't need heavy thinking. Usage limits are very generous; you can hammer Haiku all day and barely move the needle.

**The simple rule:** default to Sonnet. Drop to Haiku for trivial stuff. Bump up to Opus only when the task is genuinely hard.

---

## Exercises

Let's get the app on your machine. Don't overthink this — installing Claude Desktop is less complicated than setting up Spotify.

### Exercise 1: Download the installer

**Goal:** Grab the right installer for your operating system.

**What to do:**

1. Open your browser and head to the official download page: [https://claude.com/download](https://claude.com/download)
2. The page **auto-detects** your operating system (macOS or Windows) and shows the matching download button.
3. Click the button and wait for the file to finish downloading. It's small — a few dozen megabytes — so it'll be quick on any reasonable connection.

**What you'll notice:**

The page is almost insultingly simple. There's no version picker, no language dropdown, no "configure your install" menu — just one button. That's the design philosophy: it should just work.

> **Key insight:** Always download from the official URL: [claude.com/download](https://claude.com/download). Don't trust a random "Claude Desktop free download" result from Google — fake installers for popular AI apps exist, and they can be malicious. The five seconds you save isn't worth the risk.

### Exercise 2: Install the app

**Goal:** Get the app onto your machine.

**What to do:**

1. Find the installer you just downloaded (usually in your `Downloads` folder).
2. Double-click to run it:
   - **macOS:** You'll get a `.dmg` file. Open it, then drag the Claude icon into your `Applications` folder.
   - **Windows:** You'll get an `.exe`. Double-click it and click through the wizard.
3. Once installed, open Claude — from Launchpad on macOS or from the Start menu on Windows.

**What you'll notice:**

The installer behaves like any normal desktop app you've ever installed. No weird permissions, no surprise checkboxes for browser toolbars, no questions about your usage habits. First launch may take a couple of seconds while the app initializes.

### Exercise 3: Sign in

**Goal:** Sign in with your email and land on the main screen.

**What to do:**

1. The app will open to a sign-in screen. Enter your email address. If you've used [claude.ai](https://claude.ai) before, **use the same email** — same account, same chat history, no fragmentation.
2. Click continue. Claude will email you a **one-time sign-in code**.
3. Open your inbox, find the email from Claude, and paste the code back into the desktop app.
4. If this is your first time signing in, you'll be asked for basic info like your name. Just fill it in honestly.

**What you'll notice:**

Claude Desktop **doesn't use traditional passwords**. Every sign-in goes through an email code. This pattern is called **passwordless login**, and you'll see more and more apps adopting it. The upside: nothing to remember, nothing to leak in a breach.

> **Key insight:** If the code doesn't show up within a minute, check your Spam or Promotions folder first. If it's still nowhere, click "resend" and give it another minute — sometimes mail servers just need a moment.

### Exercise 4: Get familiar with the interface and switch models

**Goal:** Spot the key UI elements, then change models once on purpose.

**What to do:**

1. Once you're signed in, you'll see the main interface — it should look a lot like the screenshot at the top of this README. Match up the following:
   - The **Chat** / **Code** tabs in the upper-left
   - The **New chat** button and **Projects** entry on the left sidebar
   - The chat input box in the middle (it says "How can I help you today?")
   - The **model selector** in the bottom-right of the input box (probably showing Opus 4.x or Sonnet 4.x by default)
2. Click the model selector and look at what's available.
3. **Switch to Sonnet** — remember, that's our recommended daily default.
4. Type a quick test message into the input box. Something like: "Hi Claude, this is my first message from Claude Desktop." See what comes back.

**What you'll notice:**

Switching models is dead simple — no confirm dialog, no restart, no reload. Just pick a different one and the next message uses it. That means you can **change models mid-conversation** — start with Haiku for casual back-and-forth, then jump to Opus when the question gets serious.

> **Key insight:** The model selector is one of the most overlooked controls in Claude Desktop. Building the habit of "what model fits this task?" before you start typing will save you a surprising amount of usage limit — and pain.

---

## Reflection: What Did We Learn?

Looking back at this lesson, here's what we covered:

- **Why a desktop app at all** — not because the web is bad, but because the two are built for different jobs.
- **The install flow end to end** — download, install, sign in.
- **The three core entry points** — Chat, Projects, and Code. Code is the one we'll spend serious time on later.
- **The three model tiers** — Opus, Sonnet, Haiku — and a simple rule for choosing between them.

If you got through all of that, congratulations: you've laid the foundation for everything that follows. From here we'll go deeper into Projects, then we'll unlock the Code entry point and connect Claude to your local files. By the end of this course, Claude Desktop won't feel like another app on your dock — it'll feel like part of how you actually work.

---

## Mentor's Note

**Why this lesson matters:**

A lot of people, when learning a new tool, skip past the "boring setup" parts to get to the cool features. I get the impulse — *who doesn't know how to install an app?* But after teaching this stuff to a lot of folks, I can tell you the things that actually slow people down later aren't the fancy features. They're the boring early decisions: which email did I use? Which model is the default? Where did I put this thing? Get those wrong and you'll feel friction for months.

**What I want you to walk away with:**

- **Web and desktop aren't either/or.** You're going to keep using both. Don't uninstall the web version after this — pros use them side by side, picking whichever fits the moment.
- **Model choice is a skill, not an annoyance.** Once you build the habit of matching the task to the model, you'll get more done in less time and burn through fewer credits than the coworker who runs everything on Opus "just to be safe."
- **Don't be intimidated by the Code tab.** If you saw "Code" and thought, "Oh, that's for engineers — not for me," I want to flip that. The Code entry is actually a bigger win for **non-engineers** than it is for developers. We'll get there in Lesson 02.

**Next steps:**

Once you've finished the exercises, just use Claude Desktop for a day or two. No advanced techniques, no goals — just get used to having it on your machine. When it starts feeling like "basically the web version, but native," you're ready for Lesson 02, where we'll show you what the desktop app can actually do that the browser can't.

---

## Quick Reference

**Official download:**

```
https://claude.com/download
```

**Default recommendations:**

- Everyday chats: **Sonnet**
- Short, simple tasks (rewrites, summaries, translation): **Haiku**
- Hard problems (deep reasoning, important decisions): **Opus**

**Key entry points:**

- `Chat` — One-off conversations
- `Projects` — Long-lived workspaces with related chats and files
- `Code` — Local-file / Claude Code entry point (covered in Lesson 02)

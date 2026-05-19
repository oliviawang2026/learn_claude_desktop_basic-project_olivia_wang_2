# Use Claude Code in Claude Desktop

## Objective

Use this repo as your practice project. Clone it to your local machine, open it in Claude Desktop's **Code** tab as a Local session, and use the `/learn-claude-code-in-claude-desktop` slash command to launch the interactive tour. By the end you'll know how to configure every option on the session bar, how to fire a slash command, and how to read the usage dashboard in the lower-right.

Read the tutorial: [Tutorial](https://github.com/easyscale-academy/learn_claude_desktop_basic-project/tree/02-Use-Claude-Code-In-Claude-Desktop/)

## Actionable Items

1. Clone this repo to your computer — preferably fork it first to your own GitHub, then clone your fork. Pick a path you'll remember.
2. Open Claude Desktop and click the **Code** tab at the top. Then click **+ New session** in the left sidebar.
3. In the folder picker, click **Select folder...** and choose your local clone of `learn_claude_desktop_basic-project`.
4. Configure the session bar in this exact order: set mode to **Local**, confirm the folder is correct, switch the branch to **`02-Use-Claude-Code-In-Claude-Desktop`**, leave **worktree OFF**, keep **Accept edits** on **Ask** (the default), and confirm the model selector reads **Sonnet** (Medium is fine).
5. Click into the input box and type `/learn-claude-code` (intentionally partial). Use the command palette to select `learn-claude-code-in-claude-desktop`, then hit Tab to auto-complete and press Enter.
6. Confirm Claude loads three reference docs (`Read 3 files`) and outputs a multi-stage learning checklist. Pick a starting point — sequential or jump — and have a real conversation with it for at least 3-4 topics.
7. Click the small circular dial in the lower-right (next to the model name) to open the **usage dashboard**. Identify each meter: Context window, 5-hour limit, Weekly · all models, and any model-specific meters.
8. Take a screenshot showing Claude's reply with the learning checklist AND the expanded usage dashboard visible.

**Estimated time:** 30-45 minutes

## Checklist

- [ ] **Repo cloned locally** - You have `learn_claude_desktop_basic-project` on your computer at a path you can navigate to in Finder/Explorer.
- [ ] **Code tab opened** - You're on the Code tab (not Chat or Cowork) inside Claude Desktop.
- [ ] **Session points at the right folder** - The folder button in the session bar shows `learn_claude_desktop_...`.
- [ ] **Branch is `02-Use-Claude-Code-In-Claude-Desktop`** - The branch button in the session bar shows this exact branch name, not `main` or anything else.
- [ ] **Mode is Local** - The `Local` button (not `Remote`) is selected in the lower-left of the session bar.
- [ ] **Worktree is OFF** - The worktree toggle next to the branch button is not enabled.
- [ ] **Accept edits is Ask** - The `Accept edits` mode (lower-left) is set to the default `Ask`, not Auto-accept and not Plan.
- [ ] **Model is Sonnet** - The model selector in the lower-right reads Sonnet (any version).
- [ ] **Slash command fired successfully** - You typed `/learn-claude-code` (partial), selected `learn-claude-code-in-claude-desktop` from the command palette, and sent it.
- [ ] **Three docs loaded** - Claude's reply shows `Read 3 files` and outlines a learning checklist organized into stages.
- [ ] **At least 3-4 topics explored** - You actually had follow-up conversation with the skill covering several items in its checklist (not just sent the command and stopped).
- [ ] **Usage dashboard opened and understood** - You clicked the dial in the lower-right, can name each meter (Context window, 5-hour, Weekly), and know which one signals "you're about to be throttled".
- [ ] **Screenshot captured** - You have a screenshot showing both the learning checklist reply AND the expanded usage dashboard.

## Grading Rubric

> **For instructors and reviewers** — Students may skip this section.

- **Right branch:** The screenshot must show the session bar with the branch reading `02-Use-Claude-Code-In-Claude-Desktop`. Wrong branch is an automatic redo — the skill they're learning only exists there.
- **Local, not Remote:** The session bar must show `Local`. A Remote session can't load skills from the local `.claude/` folder, so a Remote setup is a misconfiguration even if it appears to "work."
- **Worktree off:** Confirm the worktree toggle is disabled. A worktree-on submission isn't wrong per se, but it suggests the student didn't read the rationale — flag for a follow-up question.
- **Slash command fully fired, not just typed:** The screenshot must show Claude's *reply* (not just the command sitting in the input box). The reply should include a `Read 3 files` indicator and a multi-stage learning checklist (Stage 1 / Stage 2 / Stage 3 or equivalent).
- **Real conversation occurred:** The student should be able to summarize, in their own words, at least 2 distinct topics they discussed with the skill (e.g., "we talked about Plan mode and parallel sessions"). If they only ran the command and stopped, that's incomplete.
- **Usage dashboard expanded:** The screenshot should clearly show the expanded usage panel — Context window value and at least one Plan usage row (5-hour, Weekly, or model-specific). Just showing the collapsed dial doesn't count.
- **Understanding check (verbal):** Ask the student: "If your Weekly · all models meter hits 90%, what does that mean for the next hour, and what would you do?" A correct answer mentions impending rate-limiting and offers a sensible response — switch to Haiku for cheap tasks, batch big tasks until reset, or simply stop. This confirms they grokked the dashboard, not just clicked it.

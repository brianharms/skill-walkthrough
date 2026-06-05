# /walkthrough

> ## ⚠️ Before you start
>
> Installing a Claude Code skill is just copying one folder into `~/.claude/skills/`. Your AI agent can do all of it. **The only human step:** after install, **restart Claude Code** so it picks up the new skill, then type `/walkthrough`.


**Guided manual QA with a real-time fix loop.**

## What it does

`/walkthrough` turns your AI coding session into a hands-on QA pass. It looks at everything that changed today, builds a plain-English test checklist, then walks you through each test one at a time — telling you exactly what to click, type, or look for. You give a verdict (pass, fail, or skip) and it moves on. When something fails, it asks what you saw, diagnoses the problem, fixes it on the spot, and has you re-test the same steps before continuing. At the end you get a clean summary of what passed, what got fixed mid-session, and what's still broken.

It's the human-in-the-loop counterpart to autonomous grading: the same change-discovery engine, but *you* are the judge. No screenshots, no guessing whether a feature "looks right" — you're looking at the screen, and your word is the evidence.

## Install

`/walkthrough` is a single-file skill — just `SKILL.md`. Install it by dropping the folder into your Claude Code skills directory.

```bash
git clone https://github.com/brianharms/skill-walkthrough.git
mkdir -p ~/.claude/skills/walkthrough
cp skill-walkthrough/SKILL.md ~/.claude/skills/walkthrough/SKILL.md
```

Prefer not to clone? Download `SKILL.md` from the repo and place it at `~/.claude/skills/walkthrough/SKILL.md`.

After installing, confirm the file exists:

```bash
ls ~/.claude/skills/walkthrough/SKILL.md
```

Then start (or restart) Claude Code and invoke it by typing `/walkthrough`.

## Usage

Invoke it with no arguments to test everything that changed since midnight:

```
/walkthrough
```

Or pass an optional scope to narrow what gets tested:

```
/walkthrough sidebar
```

Here's how a session flows:

1. **Discovery.** It finds today's changes — via `git log --since="midnight"` and `git diff` in a repo, or conversation context and `find -newer` outside one — and cross-references them with what you've been working on for intent.
2. **Checklist.** It builds a human-readable test for each change: what it should do, concrete steps ("click the Save button", "type a name, press Enter"), and what success looks like. If browser testing is needed and no dev server is running, it starts one and gives you the URL.
3. **Walkthrough.** It shows you the full list, then presents one test at a time:

   ```
   ## Test 1/4: Inline title editing
   Files: src/sidebar.js

   **What to do:**
   1. Click the project title at the top of the sidebar.
   2. Type a new name and press Enter.

   **What you should see:** The title updates instantly and persists after refresh.
   ```

   It asks **"Pass, fail, or skip?"** and waits for you.
4. **Real-time fixes.** On a fail, it asks what you saw instead, fixes it, tells you what changed, and has you re-run the same steps. Two fix attempts max per test — then it records the failure and keeps moving so you never get stuck.
5. **Regression re-check + summary.** If a fix touched files behind an already-passed test, it flags and re-verifies that test at the end, then prints a summary of passed (including fixed-during-session), failed, and skipped.

## Requirements / Dependencies

- **Claude Code CLI** — this is a Claude Code skill; it runs inside Claude Code.
- **A working tree to test.** Works best in a git repo (uses `git log`/`git diff` for change discovery) but falls back to conversation context and `find -newer` for non-git projects.
- **Standard Unix shell tools** — `git`, `find` (any macOS or Linux dev environment has these). No external services, MCP servers, or language runtimes are required.
- **For browser-facing work:** a way to view your app (a browser, and a dev server the skill can start). Optional — only relevant when the changes under test are visual or interactive in a browser.

That's the whole footprint. `/walkthrough` is OS-agnostic and ships as one Markdown file with no companion scripts.

## For AI coding agents

This section is for an agent working **on** the skill itself.

**Repo layout** — this repo is intentionally minimal:

```
skill-walkthrough/
├── SKILL.md      # the entire skill (the contract Claude reads)
├── LICENSE       # MIT
├── .gitignore    # OS/runtime noise (.DS_Store, *.log, *.pid, state/, …)
└── README.md     # this file
```

There are no `scripts/`, `web/`, or `swift/` directories — `/walkthrough` is pure prompt logic. All behavior lives in `SKILL.md`.

**What `SKILL.md` is.** It has YAML frontmatter (`name`, `description`, `user-invocable: true`, `arguments`) followed by the procedure Claude executes. This file *is* the skill — Claude reads it verbatim when the user types `/walkthrough`. There's no compilation step and no runtime code; editing the prose changes the behavior. Treat the frontmatter `description` as the trigger contract — it's what surfaces the skill in Claude Code's skill list, so keep it accurate to what the body actually does.

**How to test changes.** Install your working copy into the live skills dir and invoke it:

```bash
mkdir -p ~/.claude/skills/walkthrough
cp SKILL.md ~/.claude/skills/walkthrough/SKILL.md
```

Then open Claude Code in a project with recent changes and run `/walkthrough` (and `/walkthrough <scope>` to exercise the scope filter). Verify the five phases run in order: Discovery → Build Checklist → Walk Through → Regression Re-check → Summary.

**Invariants — do not break these.** The skill's value is its discipline; the rules in the `## Rules` section are load-bearing, not decoration:

- **The user is always the judge.** Never let an edit introduce auto-pass behavior or self-evaluation. A test passes only when the user says "pass."
- **One test at a time.** Present → wait for verdict → respond → advance. Don't batch tests or proceed before the user responds.
- **The two-attempt fix limit.** On failure, at most two fix attempts, then record and move on. Don't reintroduce open-ended retry loops.
- **Real-time fixes, not a deferred pass.** Failures are fixed inline during the walkthrough, not collected for a separate cleanup phase.
- **Regression flagging.** When a fix touches files behind an already-passed test, flag it and re-check at the end — never silently assume it's fine.
- **No screenshots / no captured evidence.** This skill deliberately relies on the user's own eyes. Don't add screenshot-capture steps; that's the autonomous grading skill's job, and conflating the two defeats the point.
- **Respect "skip."** Skips are recorded without pushback.

Keep edits conversational in tone — the body is written as instructions a human reads aloud, not as a script. If you change the phase structure or rules, update both the procedure and the `## Rules` recap so they stay consistent.

## License

MIT © 2026 Brian Harms / Ritual Industries — [ritual.industries](https://ritual.industries)

Part of **vibekit**, a showcase of small tools and Claude Code skills that make coding with AI better.

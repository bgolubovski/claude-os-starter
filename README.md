# Claude OS Starter Kit

Turn Claude Code from a chat window into a personal operating system: one that knows your projects, runs your repeated workflows as commands, and gets smarter after every session.

This kit is the distilled method from a real usage audit of ~30 sessions across 8 projects. It contains no one's personal data - you generate your own OS from your own transcripts.

## The core idea

Claude Code already records everything: every session transcript sits on your machine under `~/.claude/projects/`. That history is an audit trail of how you actually work - what you repeat, where you waste turns, which corrections you make over and over. Instead of guessing what to automate, you have Claude read its own transcripts and build the automation for you.

## Quick start (30 minutes, mostly waiting)

1. Create your control-plane repo:
   ```bash
   mkdir ~/OS && cd ~/OS && git init
   ```
2. Start Claude Code in that directory and paste the prompt from [AUDIT-PROMPT.md](AUDIT-PROMPT.md).
3. Claude will fan out subagents to analyze your transcripts, write an audit report, and build the layers below for your actual projects. Review everything it creates - especially any rules it inferred from your corrections.
4. Read [PLAYBOOK.md](PLAYBOOK.md) and adopt the six habits. The tooling compounds only if the habits stick.
5. Commit the results. Re-run the audit every month or two to see whether the habits are sticking.

If you want to skip the audit and bootstrap by hand, copy the files in `templates/` and fill them in.

## The five layers

| Layer | Where it lives | What it does |
|---|---|---|
| 1. Project context | `CLAUDE.md` in each repo root | Loads automatically every session: stack map, hard rules, conventions. Rules live here; current state lives in a `HANDOVER.md` |
| 2. Slash commands | `.claude/commands/*.md` per repo | Your repeated multi-step workflows as one command (`/ship`, `/smoke`, `/publish`) |
| 3. Global skills | `~/.claude/skills/<name>/SKILL.md` | Cross-project behaviors triggered by plain phrases ("do a handoff", "check mobile") |
| 4. Memory | managed by Claude Code | Durable facts about you that load in every session. Teach it by saying "remember this" |
| 5. Permissions | `~/.claude/settings.json` | A curated allowlist for safe commands so you stop clicking approve on `git status` |

## What goes where (the litmus tests)

- Corrected Claude twice on the same thing? That rule belongs in **CLAUDE.md** (project-specific) or **memory** (everywhere).
- Typed the same multi-step request three times? That is a **slash command**.
- Same behavior wanted across all projects? That is a **global skill**.
- A workflow with discrete, high-stakes endpoints that can break silently (checkout, webhooks, auth)? That deserves a **smoke-test command**.
- Approving the same harmless command every day? Add it to the **permissions allowlist**.

## What is in this kit

```
AUDIT-PROMPT.md            The prompt that generates your OS from your transcripts
PLAYBOOK.md                The six habits + how the pieces load
templates/
  CLAUDE.md.template       Skeleton project context file
  commands/ship.md         Example: deploy pipeline command
  commands/smoke.md        Example: production smoke-test command
  skills/handoff/          Example: end-of-session state capture skill
  skills/responsive-qa/    Example: pre-ship visual QA skill
  settings/settings.json   Starter permission allowlist
```

## A note on privacy

Your generated OS (audit report, CLAUDE.md files, memory) will be full of your business data, your habits, and possibly pointers to where your secrets live. Keep your own OS repo private. Share this starter kit instead.

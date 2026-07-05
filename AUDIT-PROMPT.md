# The Audit Prompt

## Before you run it

- Run it from your OS repo (e.g. `~/OS`) so outputs land there, not inside a project.
- It reads transcripts from `~/.claude/projects/` on your machine. Nothing leaves your machine except the normal Claude API traffic.
- It spawns several parallel subagents and reads a lot of data. Expect it to run 10-20 minutes and use a meaningful chunk of tokens. Worth it.
- Review what it builds before trusting it: it infers rules from your corrections, and inference can be wrong.

## The prompt

Paste this as your first message:

```
I want you to do a full Claude (chat, work and code) usage audit. Look at
my last 50 sessions and see how I am using it, what I am doing right, what
I am doing wrong, what can be put in a skill, what can be put in a
workflow, what can be automated, etc. Build me the most efficient and
effective Claude OS.

Specifically:
1. Find my session transcripts under ~/.claude/projects/ and analyze them
   per project with parallel subagents (they are large JSONL files - use
   scripts to extract user messages, interruptions, corrections, slash
   command usage, and tool usage; never read them raw).
2. For each project report: what the project is, what I do well, what goes
   wrong repeatedly, which workflows I repeat that should become slash
   commands or skills, and which context I re-explain that belongs in a
   CLAUDE.md or memory.
3. Audit my configuration too: which projects lack CLAUDE.md, whether my
   permission approvals are curated or just accumulated one-offs, unused
   plugins, stale scheduled tasks, and whether any secrets were pasted
   into chats (list what I need to rotate - never print the values).
4. Then BUILD the OS: write a CLAUDE.md for every active project (hard
   rules I have corrected you on, stack map, conventions), create slash
   commands for my most-repeated workflows, create global skills for
   cross-project behaviors, save durable facts about me to memory, and
   add a curated safe permission allowlist to my settings.
5. Write the full audit report and a system README into this repo, plus a
   playbook of the habits I should change, ranked by how much they cost me.

Flag anything requiring my hand (secret rotation, plugin cleanup) instead
of doing it silently.
```

## After it finishes

1. Read the audit report. The "what goes wrong repeatedly" section is the payoff.
2. Open each generated CLAUDE.md and delete anything wrong. A wrong rule that loads every session is worse than no rule.
3. Rotate any secrets it flagged.
4. Commit everything, keep the repo private.
5. Put a reminder to re-run the audit in 4-8 weeks. The diff between audits tells you whether the new habits are sticking.

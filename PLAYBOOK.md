# Playbook - the habits that make the OS work

The tooling is the easy part. These habits are what the original audit found actually separate efficient sessions from expensive ones.

## How the pieces load (nothing to memorize)

- **CLAUDE.md** loads automatically the moment you start a session in that repo. You never invoke it. If Claude breaks a rule that is in there, quote the rule - that is a bug worth fixing in the file.
- **Memory** loads in every session on your machine, all projects.
- **Slash commands** you type explicitly, with arguments: `/ship`, `/feature-docs <name>`.
- **Global skills** trigger on plain phrases: "do a handoff", "check mobile".

## The six habits

1. **One task, one session.** Marathon sessions are the single most expensive habit. Every context compaction risks convention drift: Claude forgetting layout decisions, CTA copy, naming patterns it agreed to 200 messages ago. Cold starts are cheap once CLAUDE.md + HANDOVER + memory exist. Open a fresh session per task and name the task in the first line.

2. **End work days with "handoff".** Thirty seconds that makes habit 1 free. The handoff skill updates HANDOVER.md (what shipped, what is in flight, exact next steps, gotchas) so the next session starts warm.

3. **Two failed fixes = force a replan.** Say: "stop - replan from scratch, question the assumed root cause." Debug loops where Claude tries variant after variant of the same wrong theory can burn 10+ rounds. A forced fresh diagnosis routinely solves in one round what iteration could not.

4. **Never be the relay.** If Claude hands you a command, curl call, or SQL block to run and paste back: reply "you run it." It nearly always can (Bash or an MCP integration). One audited session wasted ~30 turns on the human copy-pasting results. Reserve your turns for decisions and visual verification.

5. **Correct once, persist forever.** The second time you correct the same thing, add: "put that in CLAUDE.md" (project rule) or "remember this" (all projects). This is the mechanism by which the OS learns. Without it you will re-teach the same preference in every session, forever.

6. **Commands are just markdown.** When a command's output is not quite right, do not work around it in chat. Say "update the command so it always does X." Same for skills. Treat them like code: they should improve monotonically.

## Three deeper techniques

- **Plan mode for anything non-trivial.** Press Shift+Tab (or say "plan first") so Claude must present the approach before touching files.
- **Background execution for long jobs.** Batch jobs, backfills, scrapers: say "run it in the background, report progress, and make it idempotent." Never babysit a batch job by asking "is it still running?" every few minutes. Idempotency matters: re-processing already-finished items costs real money when LLM calls are involved.
- **Verify production, not intent.** A deploy is not done when the push succeeds; it is done when the live URL serves the change. Bake that into your `/ship` command and never ask "did you push?" again.

## Anti-patterns the audit found (check yourself against these)

- Re-typing the same multi-step request many times instead of making it a command.
- A CLAUDE.md that exists but contains nothing effective (copied boilerplate from social media instead of your project's actual rules).
- Hundreds of accumulated one-off permission approvals instead of a curated allowlist.
- Pasting API keys into chat. Transcripts persist on disk indefinitely. Secrets go in .env files or platform env vars; if one lands in chat, rotate it.
- Building an automation tool and then not using it. If you make a skill or plugin, invoke it; if its output is wrong, fix it rather than reverting to manual work.

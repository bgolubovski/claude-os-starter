---
name: handoff
description: End-of-session handoff - write/update the project's HANDOVER doc and persist durable facts to memory so the next session starts warm. Use when the user says "handoff", "handover", "wrap up", "we'll continue tomorrow", or is ending a work session.
---

# Session Handoff

1. **Update the project handoff doc.** If `HANDOVER.md` (or the project's equivalent) exists, update it; otherwise create `HANDOVER.md` at the project root. It must contain:
   - Current state: what shipped this session, with dates
   - In-flight work: exact stopping point, branch names, what is half-done
   - Next actions: ordered, specific, resumable by a fresh session with zero context
   - Gotchas learned this session (things that would trip up a fresh session)
   - Key IDs/URLs/env-var names touched (never secret values)
2. **Update CLAUDE.md** if any durable rule or convention emerged this session (a correction the user made, a process decision). Rules belong in CLAUDE.md; state belongs in HANDOVER.
3. **Persist to memory** anything durable that is not project-file material (user preferences, cross-project facts).
4. **Report** a compact summary: what shipped, what is next, where the handoff lives.

Keep the handoff doc under ~150 lines - prune stale sections rather than appending forever. Stamp it with today's date.

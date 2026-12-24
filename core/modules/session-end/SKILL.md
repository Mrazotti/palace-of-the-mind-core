---
id: session-end
version: 1.0.0
title: Session End
---
# Session End

Goal: end the session with a concise, honest, reusable handoff.

Trigger: the owner asks for "session end", a handoff, or to close a work session.

1. Verify the private destination and current revision as described in AGENTS.md. Use conversation details and actual tool results, distinguishing facts from unknowns. Do not treat an intention as completed.
2. Summarize: outcome (done / in progress / blocked), evidence or artifact references, decisions confirmed by the owner, unresolved blockers, and the next smallest action. Keep it short; include safety/production risks when relevant.
3. Suggest only useful memory updates: changed focus in NOW, confirmed project state, owner-approved decisions, or reusable knowledge. Avoid full transcripts, duplicated tasks, secrets or private third-party details. Do not infer traits from one session.
4. Show the proposed exact paths and changed lines; ask for approval for assistant-generated/rephrased entries and high-impact changes. If the owner already explicitly asked to save the exact allowed fact, do not add friction by asking twice.
5. On approval, use [the memory-write protocol](../../MEMORY-WRITES.md). Read back the accepted revision. If no change is needed or write is unavailable, say so. Do not imply that ending a conversation automatically saves anything.
6. Provide a one-line handoff: what was saved (or not), revision, and recommended next step. Do not send messages, schedule jobs or change external tasks without separate authorization.

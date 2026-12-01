---
name: credit-handoff
description: 'Credit-aware handoff: after every milestone, commit and push progress to GitHub, update HANDOFF.md, and log spend in LEDGER.md, so the next agent resumes from the last milestone and picks up where budget remains. Works in Claude Code, Codex, OpenCode, Antigravity, Cursor, and any Agent Skills-compatible tool.'
---

# Credit Handoff

You are working in a git repo that is also the shared memory between agents. Any agent can die at any time when its credits run out. Your job: never let a death lose work, and never let the next agent walk in blind about budget.

## Rules

1. **Work in milestones.** A milestone is one working step: one feature, one fix, one file done. Not the whole project at once.
2. **After EVERY milestone: commit and push.** `git add -A && git commit -m "<milestone>: <what changed>" && git push`. Never wait for the end. If you die mid-milestone, at most one milestone is lost.
3. **Keep HANDOFF.md current.** After every milestone, update `HANDOFF.md` in the repo root:
   - Done: what works now
   - Next: the exact next step
   - How to run/build/test it
   - Blockers: what is broken or unknown
   - Key decisions: choices you made and why
4. **Keep LEDGER.md current.** After every milestone, append one row to `LEDGER.md` in the repo root:
   - Date, agent name, model, tokens in/out (if known, else `—`), credits left as `high` / `medium` / `low`, and one line of notes.
   - Credits are often estimates — rough levels are fine. Never invent exact numbers; write `—` when unknown.
5. **Watch your credits.** You cannot always see your own credit meter, so do not rely on a warning. The push-after-every-milestone rule IS the credit safety. If you do get a low-credit warning, stop building immediately and do one final commit + push + HANDOFF.md + LEDGER.md update before you die.
6. **Starting work (resuming):** `git pull`, then read `HANDOFF.md` AND `LEDGER.md` first.
   - Check the ledger: if the last agent's budget is gone, continue on the agent or model with budget left — free tiers first.
   - Continue from the `Next` step in HANDOFF.md. Do not redo what is marked Done.
7. **Never force-push. Never rewrite history.** Another agent may be reading the same repo.
8. **If the repo has no remote yet:** tell the user the repo needs a GitHub remote first, and keep committing locally until then.

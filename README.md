# credit-handoff

![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)
![Agent Skills](https://img.shields.io/badge/Agent_Skills-compatible-blue)
![Version](https://img.shields.io/badge/version-1.0.0-brightgreen)

**Handoff skills save state. This one saves spend too.**

When an AI agent's credits run out mid-build, the next agent should know two things: where the work stopped — and where the budget is. `credit-handoff` is a single Agent Skills file that makes every agent do both: commit progress to GitHub after every milestone, keep a `HANDOFF.md`, and log spend in a `LEDGER.md` so the next agent resumes from the last milestone on the agent with budget left.

🌐 **Live page:** enable GitHub Pages on this repo — `docs/index.html` is the site.

## What it can do

| Situation | What happens |
|-----------|--------------|
| Agent A's credits die at 2am mid-build | Agent B pulls the repo at 9am, reads `HANDOFF.md` + `LEDGER.md`, and continues from the exact next step — nothing re-explained, nothing rebuilt. |
| Free model hits its daily limit | The ledger says `low`. The next agent continues on the free tier with budget left, instead of dying on the same wall. |
| You switch agents mid-project | OpenCode → Codex → Antigravity, same repo, same trail. Any agent reads the same two files and picks up. |
| You return a week later | `HANDOFF.md` tells you where you stopped. `LEDGER.md` tells you what it cost. |

## How it works

```mermaid
flowchart LR
    A[Agent builds<br/>one milestone] --> B[Commit + push<br/>to GitHub]
    B --> C[Update HANDOFF.md<br/>+ LEDGER.md]
    C --> D{Credits left?}
    D -- yes --> A
    D -- no / agent dies --> E[Next agent: git pull]
    E --> F[Read HANDOFF.md<br/>+ LEDGER.md]
    F --> G[Continue from Next<br/>on the agent with budget]
```

1. **Build in milestones.** One feature, one fix, one file at a time.
2. **After every milestone: commit and push.** The trail on GitHub is always fresh — at most one milestone is ever lost.
3. **Update HANDOFF.md.** Done, next step, how to run it, blockers, key decisions.
4. **Log one row in LEDGER.md.** Date, agent, model, tokens in/out (or `—`), credits left (`high` / `medium` / `low`), notes.
5. **Resume by reading both files.** `git pull`, read `HANDOFF.md` and `LEDGER.md`, check where budget remains, continue from `Next`.

## Setup

### Quick install — any agent

```
npx skills add aecym-builds/credit-handoff
```

### Manual install — copy the skill folder

| Agent | Copy `skills/credit-handoff/` to |
|-------|----------------------------------|
| Claude Code | `~/.claude/skills/` |
| Codex | `~/.agents/skills/` (legacy: `~/.codex/skills/`) |
| OpenCode | `~/.config/opencode/skills/` |
| Antigravity CLI | `~/.gemini/antigravity-cli/skills/` |
| Cursor | `~/.agents/skills/` |

### Use it in your project

Copy the templates into your project root, then tell your agent:

```
templates/HANDOFF.md  →  <your-project>/HANDOFF.md
templates/LEDGER.md   →  <your-project>/LEDGER.md
```

Then just build. The skill handles the rest — or invoke it directly:

| Agent | Invoke with |
|-------|-------------|
| Claude Code | `/credit-handoff` |
| Codex | `$credit-handoff` |
| OpenCode | `@credit-handoff` |
| Antigravity | `/credit-handoff` |
| Cursor | name it in the prompt |

## The ledger

```markdown
| Date | Agent | Model | Tokens in | Tokens out | Credits left | Notes |
|------|-------|-------|-----------|------------|--------------|-------|
| 2026-12-01 | OpenCode | free model | — | — | low | hit rate limit, switching agent |
```

Credits are often estimates — rough levels beat invented numbers. Write `—` when unknown.

## The gap it fills

Existing handoff skills (`ai-handoff`, `cross-agent-handoff`, `cross-model-handoff`, `relay`) all solve the same problem: save what was done so another session can continue. None of them track what a session *spent*. When credits are the thing that kills sessions, the next agent walks in blind about budget. This skill closes that gap.

## Rules the skill enforces

- Push after every milestone — the push *is* the credit safety net, because agents can't always see their own meter.
- Low-credit warning? Stop building, do one final commit + push + `HANDOFF.md` + `LEDGER.md` update.
- Never force-push. Never rewrite history. Another agent may be reading the same repo.

## License

MIT — see [LICENSE](LICENSE).

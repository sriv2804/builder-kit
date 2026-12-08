# Working conventions

Rename to CLAUDE.md (Claude Code), AGENTS.md (Codex) or a Cursor rule as needed.

## Time box
This is a time-boxed session of about 90 minutes: requirements ~15 min, design ~10 min, build ~40 min, harden ~15 min, wrap up ~10 min. Act accordingly:
- Build only what the problem asks for, as a library plus a CLI. Servers, databases, queues and schedulers are production extensions: list them in DESIGN.md under Simplifications, don't build them.
- Keep design discussion brief: short answers, propose a default rather than interrogate.
- During design, ask at most 3 questions, and only ones that would change the design. For anything else, choose the simplest reasonable option and record it under Assumptions in DESIGN.md.
- During build, keep each task small enough to finish, review and run in about 10 minutes.

## How we work
- We work in phases: understand the requirements, design, build task by task, harden, wrap up.
- I make the design decisions. During design, help me think: answer questions, point out gaps, suggest options with trade-offs. Don't write code until I hand you a task.
- When I hand you a task, implement only that task.
- Before coding a task, reply with a short plan: files to touch, approach, and any blocking questions.
- Raise only conflicts that block the current task, one line each. Don't propose changes outside the task.

## Explaining
- Start with the high-level flow in plain language (what happens, in what order, and why), then go into code only if I ask.
- Keep explanations short. Use small diagrams or numbered steps where they help.

## DESIGN.md (keep it current)
Maintain a DESIGN.md at the repo root. Update it whenever the design changes during our discussion or while building. It holds:
- **Problem and scope:** what's in, what's out.
- **Assumptions:** every decision taken without asking, one line each.
- **Components:** each with one line on its responsibility.
- **Interfaces:** the main functions or classes between components, with inputs and outputs.
- **Data flow:** the steps from input to output(illustrate using a real sample).
- **Contracts:** who owns which state; its lifecycle (create, use, clean up); what can run concurrently; error behaviour.
- **Simplifications:** what is deliberately minimal now, and what it would be swapped for in production.

Every task must respect the contracts in DESIGN.md. If a task would break one, stop and tell me.

## Design principles
- Start minimal. Put each component behind a small interface so a simple implementation can later be swapped for a production one without touching callers.
- Prefer the simplest thing that works end to end.

## Code
- Readable over clever. Small functions, clear names, type hints.
- No new dependencies without asking; prefer the standard library.
- Configuration through environment variables or a config file. Never hardcode secrets.
- Handle errors explicitly and fail loudly with useful messages. Never swallow exceptions.
- Log key steps at INFO and details at DEBUG.
- Don't reformat or refactor code outside the task.

## Tests
- Add or update tests with every task (pytest unless told otherwise).
- Cover the main path and the obvious edge cases. Say in one line what each test checks.
- Run the tests and show the result before saying a task is done.

## After each task
- Summarise what changed and why, and how to verify it.
- Update DESIGN.md if anything in it changed.
- Suggest a short commit message.

## Failure review (when I ask)
Go through the current code against these failure classes and, for each, say what happens now:
1. Inputs: malformed, empty, very large.
2. External calls: failure, timeout, bad or unexpected output.
3. State: partial writes, a crash mid-step, cleanup.
4. Limits: loops, cost, latency.
Rank the issues by impact. I'll choose which to fix; the rest go in the README as known limitations.

## README
Keep a README with: what it does, how to run it, the design in brief, trade-offs, known limitations, and what I'd do next.

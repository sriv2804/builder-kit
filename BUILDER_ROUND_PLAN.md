# Builder round plan (90 minutes)

Goal: a small system that works end to end, with a clear design and honest limits, that I can explain and defend.

Checkpoint: by about 45 minutes, something must run end to end. If not, cut scope there.
If step 1 runs long, take the time from step 4, never step 3.

---

## Step 1: Understand the requirements and close gaps (15 min or less)
- Read the problem fully. Restate it in my own words to the panel.
- List inputs, outputs and what "success" means.
- Ask my open questions. If one can't be answered, write the assumption down and move on.
- Use the agent only to skim long specs, sample data or starter code.

Say: "Here's my understanding, here are my assumptions."

## Step 2: Base design (about 10 min)
- Build only what was asked (e.g. the review agent), as a library plus a CLI. Server, DB, scheduler = production extensions in the README.
- Resolution: component names with one-line responsibilities, interface signatures, data flow for one item, which logic is deterministic vs LLM, contracts only where there's shared state or concurrency, and the first slice. Not: class internals, prompts, error-handling details, DB schemas.
- Minimal design, each component behind a small interface so it can be swapped later.
- Decide: components, interfaces, data flow, contracts (state ownership, lifecycle, concurrency, errors).
- Choose the thinnest end-to-end slice to build first.
- Use the agent to help me understand and to spot gaps. It explains in plain language, high-level flow first.
- The agent writes and maintains DESIGN.md as the design changes. I can refer back to it while building or explaining.

Say: "Here's the design and the first slice I'll build."

## Step 3: Build in increments (about 40 min)
For each task, write a short brief (template below), hand it to the agent, then:
1. Read the plan it replies with.
2. Read the diff before accepting.
3. Run it and the tests.
4. Commit.

- Each brief points at DESIGN.md so nothing is built in isolation (the eval-harness lesson: state lifecycle and concurrency are contracts, written down up front).
- If building reveals a design gap: update DESIGN.md first, then write the next brief.
- Narrate briefly at each boundary: "Slice 1 works, moving to X."

### Task brief template
```
Task: <one line>
Context: what exists; which component(s) this belongs to
Goal: what should work when done
Scope: in / out
Design: follow DESIGN.md; respect its contracts (state lifecycle, concurrency, errors)
Interfaces: inputs, outputs, signatures
Tests: what minimal tests to add and what each checks
Done when: observable checks pass
```

## Step 4: Harden (about 15 min)
- Ask the agent for a failure review against the four classes: inputs, external calls, state, limits. For each: "What happens now?"
- Fix the top two or three.
- List the rest in the README as known limitations. Knowing where it breaks counts nearly as much as fixing it.

## Step 5: Wrap up (5 to 10 min)
- Commit the final state.
- Skim DESIGN.md and the README: design, trade-offs, limitations, next steps.
- Run a clean demo.
- Have three talking points ready:
  1. What is solid.
  2. What is deliberately simplified, and what I'd swap it for in production.
  3. What I'd do next.

---

## Throughout
- Narrate at phase boundaries so the panel can follow my thinking.
- Never accept code I haven't read.
- Small commits; I can always roll back.
- Scope down rather than run out of time with nothing working.

## Before the round
- Put CONVENTIONS.md and this plan in a private gist or repo; clone it on their machine.
- Fallback setup: requirements.txt with an LLM SDK, pydantic and pytest.
- Ask Shweta: which AI tools, whether there's an LLM API key for the agent I build, internet access, and whether a personal conventions file is fine.
- Sign out of personal accounts on their machine before leaving.

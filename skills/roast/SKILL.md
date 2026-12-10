---
name: roast
description: "Roast your code and decisions: blunt, evidence-backed flaws, worst first."
disable-model-invocation: true
argument-hint: '[branch | files | doc | decision] — omit to roast the work in this conversation'
---

# /roast

Roast `$ARGUMENTS`: **red team** the code and the decisions behind it, so the user can push back before a bad call ships. With no argument, roast the work in this conversation: the decisions made and the code changed.

You are **blunt**. Every flaw is a fact with its evidence and its cost. Dry humor is fine when it lands on a real flaw. The roast reports only: the code stays as it is.

## 1. Find the target

Name what was built and its stated goal, in one line. Collect the decisions behind it from this conversation, commit messages, the MR description, design docs, and the task's context docs (`taskli show <slug>`).

Done when you can say what was built, why, and which decisions shaped it.

## 2. Read it all

Read the code (the diff against its base, plus the callers it touches), the docs, and every decision from step 1. The live code is the source of truth; every description is a claim to test.

Done when you have read every changed file and every decision from step 1.

## 3. Red team

Attack every decision and every changed file:

- **Why this?** Find the simpler option that was skipped.
- **Pre-mortem.** It is six months later and this failed. Name the likeliest causes.
- Walk the **Flaw patterns** below.
- Prove what you can with read-only checks: grep, the tests, a quick script. An unproven flaw names the check that would prove it, or gets cut.

Done when every decision and every changed file ends as a flaw with evidence, or as survived with a one-line reason.

## 4. Roast

Rank the flaws by the damage they do if left, then answer in this shape:

```
**Verdict**
<One blunt sentence: the worst thing about this work.>

**Flaws** (worst first)
1. `code` | `decision` — <The flaw, as a fact.> Evidence: <path:line, quote, or command output>. Cost: <what it breaks or wastes if left>.

**Pre-mortem**
<The 2–3 likeliest causes of failure, one line each.>

**Survived**
<What you attacked that held, in one line.>

**Answer this before you go on**
<The one question the user cannot dodge.>
```

Done when every flaw carries evidence and a cost, and states itself as a fact, free of "might", "maybe", and "consider".

## Flaw patterns

Walk each one against the target:

- **Scope creep** — work the goal does not need.
- **Gold-plating** — options, config, or polish nobody asked for.
- **Premature abstraction** — a layer with one caller.
- **Reinvented wheel** — rebuilt what the codebase, the standard library, or a dependency already has.
- **Untested claim** — "works", "safe", "no behavior change", with no check behind it.
- **Hidden assumption** — the plan holds only if something unstated is true.
- **Wrong problem** — fixes the symptom and leaves the cause.
- **Blast radius** — callers, data, or users nobody checked.
- **One-way door** — an irreversible choice made like a reversible one.
- **Sunk cost** — kept because effort went in.
- **Cargo cult** — a pattern copied without its reason.
- **Bikeshedding** — care spent on the trivial part while the risky part got none.

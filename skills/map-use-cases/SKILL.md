---
name: map-use-cases
description: Maps an app, feature, component, API, CLI, or library's complete public behavior from code and supplied artifacts into a confirmed AAA Markdown specification. Use when the user asks to map use cases, enumerate what consumers can or cannot do, document behavior before tests, or when another skill needs an evidence-backed behavior map.
---

# Map Use Cases

Treat code as evidence for a black-box contract. Produce use-case documentation only: never implement behavior, create tests, or modify application code.

## Workflow

1. **Bound the target.** Read repository instructions, supplied artifacts, domain docs, and the referenced code before asking questions. Identify the included public interfaces and their consumers: human roles, API clients, CLI operators, or external callers. If several boundaries remain plausible, present concrete choices after exploration. Load only the matching branches from [references/inspection-lenses.md](references/inspection-lenses.md).
   - *Complete when:* every included public interface and consumer is named, and adjacent excluded behavior has an explicit boundary.

2. **Seed the frontier.** Inventory public entry points, navigation, commands, exported interfaces, domain objects and states, permissions, validation, errors, flags, transient states, and observable side effects. Treat existing tests as supporting evidence, not authority. Trace each entry point forward to outcomes and each user-visible state backward to the consumers and actions that reach it. Seed every reachable `(consumer, interface, capability, entry point)` tuple.
   - *Complete when:* every discovered public entry point is seeded or excluded with evidence.

3. **Expand to a fixed point.** For each frontier item, inspect relevant starting states, roles, configuration, allowed and denied actions, input equivalence classes, success and failure outcomes, recovery, state transitions, side effects, and newly exposed actions. Add every novel public behavior back to the frontier.
   - Merge cases whose complete observable contract is identical; split cases when an outcome, transition, denial, or visible side effect differs.
   - Map `DENIED` cases only for enforced denials or explicitly unsupported adjacent actions. Put uncertain absences under `QUESTION`; do not invent missing product features.
   - When the frontier empties, challenge the map for omitted actors, entry points, states, permissions, validation boundaries, empty/loading/partial states, dependency failures, retry/cancel paths, and side effects. Repeat if the challenge discovers anything.
   - *Complete when:* the frontier is empty, every coverage category is `COVERED`, `NOT_APPLICABLE`, or `UNKNOWN`, and a challenge pass adds no case.

4. **Audit independently.** If evidence conflicts or a material actor, permission, state, or outcome remains uncertain, delegate a read-only review immediately to the strongest available reasoning agent. Always run one final independent review before confirmation; request high reasoning effort when supported. Give the reviewer the boundary, source paths, draft map, coverage ledger, and unknowns. Require it to inspect the relevant sources independently, then report only omissions, unsupported inferences, duplicates, and coverage gaps; forbid edits and implementation. Reconcile every finding and return to step 3 after material changes.
   - If delegation is unavailable, perform a separate adversarial self-audit and disclose the fallback.
   - *Complete when:* no material review finding remains unreconciled or unexplained.

5. **Record and confirm.** Follow repository documentation conventions; otherwise write `docs/use-cases/<target-slug>.md`. If no repository is writable, return the same artifact in chat. Mark it `DRAFT`, preserve stable case IDs across revisions, and present the complete map or a file link plus its full coverage and decision blocks. Ask for one explicit confirm-or-revise decision. Re-run discovery and review after revisions; mark the same artifact `CONFIRMED` only after explicit confirmation and resolution of every material question.
   - *Complete when:* the artifact remains an honest `DRAFT`, or every material question is resolved and the user has explicitly approved the `CONFIRMED` map.

## Artifact Contract

Write a Markdown document containing this language-neutral block structure:

```text
MAP "<target>"
  STATUS DRAFT | CONFIRMED
  BOUNDARY "<included public behavior>"
  SOURCE "<path, symbol, or supplied artifact>"

  CAPABILITY "<user goal>"
    ACTOR "<public consumer role(s)>"
      CONTEXT "<shared observable starting state>"
        CASE UC-<TARGET>-NNN ALLOWED | DENIED "<imperative behavior>"
          ARRANGE "<establish observable preconditions>"
          ACT "<perform one public action or cohesive workflow>"
          ASSERT "<state observable results, transitions, and visible side effects>"

COVERAGE
  ACTORS "<COVERED | NOT_APPLICABLE | UNKNOWN: details>"
  INTERFACES "<COVERED | NOT_APPLICABLE | UNKNOWN: details>"
  STATES "<COVERED | NOT_APPLICABLE | UNKNOWN: details>"
  OUTCOMES "<COVERED | NOT_APPLICABLE | UNKNOWN: details>"
  SIDE_EFFECTS "<COVERED | NOT_APPLICABLE | UNKNOWN: details>"
  GAPS "<NONE or explicit unknowns>"

DECISIONS
  ASSUME "<evidence-backed inference requiring confirmation>"
  EXCLUDE "<behavior outside the bounded target>"
  QUESTION "<material choice evidence cannot resolve>"
```

## Mapping Rules

- Use `UC-<TARGET>-NNN` IDs in discovery order. Append new IDs; never renumber existing cases.
- Group actors in one block only when their complete AAA contract is identical.
- Start every case title and AAA line with a direct imperative verb.
- Keep one public action or cohesive workflow per case. Include every observable result in `ASSERT`.
- Use input equivalence classes instead of repeating values with the same observable outcome.
- List only sources that substantiate public behavior; use paths and symbols without implementation narration.
- Keep unknown behavior out of `ALLOWED` and `DENIED` cases until evidence or user confirmation resolves it.
- Write `NONE` for an empty `ASSUME`, `EXCLUDE`, or `QUESTION` block.

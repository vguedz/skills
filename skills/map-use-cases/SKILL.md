---
name: map-use-cases
description: Maps what people can and cannot do with an app, feature, API, CLI, or library by reading its code and supplied artifacts, then writes a concise guide for confirmation. Use when the user asks to map use cases, understand a product's behavior, document behavior before tests, or when another skill needs an evidence-backed use-case map.
---

# Map Use Cases

Treat code as evidence for what a user can experience. Produce use-case documentation only: never implement behavior, create tests, or modify application code.

## Workflow

1. **Bound the target.** Read repository instructions, supplied artifacts, domain docs, and the referenced code before asking questions. Identify the included public interfaces and their consumers: human roles, API clients, CLI operators, or external callers. If several boundaries remain plausible, present concrete choices after exploration. Load only the matching branches from [references/inspection-lenses.md](references/inspection-lenses.md).
   - *Complete when:* every included public interface and consumer is named, and adjacent excluded behavior has an explicit boundary.

2. **Seed the frontier.** Inventory public entry points, navigation, commands, exported interfaces, domain objects and states, permissions, validation, errors, flags, transient states, and observable side effects. Treat existing tests as supporting evidence, not authority. Trace each entry point forward to outcomes and each user-visible state backward to the consumers and actions that reach it. Seed every reachable combination of user, interface, goal, and entry point.
   - *Complete when:* every discovered public entry point is seeded or excluded with evidence.

3. **Expand to a fixed point.** For each frontier item, inspect relevant starting states, roles, configuration, allowed and denied actions, meaningful input groups, success and failure outcomes, recovery, state changes, side effects, and newly exposed actions. Add every novel public behavior back to the frontier.
   - Merge cases whose complete observable contract is identical; split cases when an outcome, transition, denial, or visible side effect differs.
   - Write `You cannot...` scenarios only for enforced limits or explicitly unsupported adjacent actions. Put uncertain absences under `Questions To Confirm`; do not invent missing product features.
   - When the frontier empties, challenge the map for omitted actors, entry points, states, permissions, validation boundaries, empty/loading/partial states, dependency failures, retry/cancel paths, and side effects. Repeat if the challenge discovers anything.
   - Keep a private coverage ledger for users, interfaces, states, outcomes, and side effects. Do not put this ledger in the guide.
   - *Complete when:* the frontier is empty, every ledger item is covered, not relevant, or explicitly unknown, and a challenge pass adds no case.

4. **Audit independently.** If evidence conflicts or a material user, permission, state, or outcome remains uncertain, delegate a read-only review immediately to the strongest available reasoning agent. Always run one final independent review before confirmation; request high reasoning effort when supported. Give the reviewer the boundary, source paths, draft guide, private coverage ledger, and unknowns. Require it to inspect the relevant sources independently, then report only omissions, unsupported inferences, duplicates, and coverage gaps; forbid edits and implementation. Reconcile every finding and return to step 3 after material changes.
   - If delegation is unavailable, perform a separate adversarial self-audit and disclose the fallback.
   - *Complete when:* no material review finding remains unreconciled or unexplained.

5. **Record and confirm.** Follow repository documentation conventions; otherwise write `docs/use-cases/<target-slug>.md`. If no repository is writable, return the same guide in chat. Mark it as a draft, preserve hidden case IDs across revisions, and present the guide or a file link with its questions and exclusions. Ask for one explicit confirm-or-revise decision. Re-run discovery and review after revisions. Once approved with every material question resolved, replace `Draft for review` with `Confirmed`.
   - *Complete when:* the guide remains honestly marked as a draft, or every material question is resolved and the user has explicitly approved the confirmed guide.

## Artifact Contract

Write a Markdown guide with this structure:

```markdown
# What You Can Do With <Target>

> Draft for review. Covers <plain-language boundary>.

## <Capability>

### <Do something>
<!-- use-case-id: UC-<TARGET>-NNN -->
**Who:** <role, only when this is not available to everyone>

- **Start:** <observable starting situation>
- **Action:** <one action or short workflow>
- **Result:** <what the user sees, what changes, and visible side effects>

### You cannot <do something>
<!-- use-case-id: UC-<TARGET>-NNN -->
**Who:** <affected role, only when needed>

- **Start:** <observable starting situation>
- **Action:** <attempted action>
- **Result:** <how it is prevented and what remains unchanged>

## Questions To Confirm

- <Only material questions the code cannot answer>

## Outside This Guide

- <Only adjacent behavior deliberately excluded>
```

## Mapping Rules

- Organize by what the user wants to accomplish, not by screens, routes, classes, or source files.
- Use the product's everyday nouns and verbs. Translate endpoints, flags, status codes, and internal names into what the user does or sees.
- Put common behavior first. Keep role-specific or state-specific differences beside the related action.
- Use `You cannot...` only for enforced limits or explicitly unsupported adjacent actions. Do not list imagined missing features.
- Keep each scenario to one title and exactly three terse lines: `Start`, `Action`, `Result`.
- Preserve AAA: `Start` arranges the situation, `Action` performs the behavior, and `Result` states every observable outcome.
- Omit `Who` when the scenario applies to everyone.
- Use hidden `UC-<TARGET>-NNN` IDs in discovery order. Append new IDs; never renumber existing cases.
- Combine inputs that produce the same visible result instead of repeating cases.
- Do not expose source paths, coverage labels, state-machine terms, or implementation details in the guide.
- Omit `Questions To Confirm` and `Outside This Guide` when they would be empty.
- Keep unknown behavior out of scenarios until evidence or user confirmation resolves it.

# Examples

Before/after patches for each failure mode. Each patch is the minimal diff that fixes the gate. Copy the shape, not the prose.

## Premature completion — sharpen the criterion

**Before:**
```md
## Workflow
1. Draft the skill.
2. Tighten the prose.
3. Report.
```

**After:**
```md
## Workflow
1. Draft the skill.
   - *Done when*: SKILL.md has frontmatter, one workflow section, and every step ends on a checkable condition.
2. Tighten the prose.
   - *Done when*: no line fails the no-op test and no meaning is stated twice.
3. Report.
   - *Done when*: the report lists every gate's pass/fail and every patch applied or deferred.
```

**Why:** "tighten" and "report" have no done-condition; the agent stops when it feels done. The criterion makes done observable.

## Duplication — collapse to one source

**Before** (`SKILL.md` and `references/checklist.md` both carry the same rules):
```md
# SKILL.md
## Quality Loop
- Description has concrete triggers.
- Skill has one coherent purpose.
- Examples match the prose.
```
```md
# references/checklist.md
## Authoring Checklist
- Description has concrete triggers.
- Skill has one coherent purpose.
- Examples match the prose.
```

**After:**
```md
# SKILL.md
## Quality Loop
Run the five gates in `references/audit-gates.md`.
```
```md
# references/audit-gates.md
(the single source for the gates)
```

**Why:** two files restating five checks is the duplication failure — edit one, the other rots. Collapse to one, point at it.

## Sediment — delete, don't rewrite

**Before:**
```md
## Notes
- We used to inline examples here; now they live in EXAMPLES.md.
- TODO: add a router pattern once we have more skills.
- This skill was refactored in v2 to drop the 1–10 score.
```

**After:**
```md
(deleted — no replacement section)
```

**Why:** all three lines are about the skill's history, not its current behaviour. They fail the relevance test. Removal is the cure.

## Sprawl — disclose by branch

**Before** (main file carries a branch most runs don't need):
```md
# SKILL.md
## Workflow
...common path...

## Advanced: auditing skills that ship to multiple registries
...300 lines only some users need...
```

**After:**
```md
# SKILL.md
## Workflow
...common path...

For multi-registry audits, load `references/multi-registry.md`.
```
```md
# references/multi-registry.md
(the 300 lines, now only loaded when the branch fires)
```

**Why:** the multi-registry material is a branch, not the common path. Inline, it forces every reader through it. A context pointer loads it only when the branch fires.

## No-op — delete or swap the leading word

**Before:**
```md
## Notes
- Be thorough when auditing.
- Write clear, concise prose.
- Make sure examples are correct.
```

**After:**
```md
## Notes
- Audit relentlessly: every gate run, every failure pinned to a location.
```

**Why:** "be thorough" / "write clear prose" / "make sure examples are correct" are defaults the model already obeys — paying load to say nothing. "Relentless" is a stronger leading word that actually shifts behaviour (it names a standard the model can fail). One line replaces three.

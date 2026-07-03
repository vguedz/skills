# Audit Gates

Each gate is binary pass/fail. No scores, no bands. Run all five; a skill ships only when all pass.

For every failure, record three things: **what** failed, **where** (`file:line`), **why** (one sentence citing the failure mode's test).

## Gate 1 — Premature completion

**Test:** every step ends on a completion criterion that is (a) checkable — the agent can tell done from not-done — and (b) exhaustive where it matters — "every modified model accounted for", not "produce a change list".

**Pass:** every step in `SKILL.md` has a visible, checkable done-condition.
**Fail:** any step ends on a vague verb ("tighten", "report", "improve") with no condition, or a condition that names a deliverable without naming completeness.

**Defence (apply in order):**
1. Sharpen the criterion. Cheap, local. Prefer this.
2. Only if the criterion is irreducibly fuzzy *and* you observe the agent rushing past it, split by sequence — hide the post-completion steps so the current one gets full attention.

## Gate 2 — Duplication

**Test:** each meaning lives in exactly one authoritative place across the skill's files.

**Pass:** no meaning restated in `SKILL.md` + `references/` + `EXAMPLES.md` + `scripts/`.
**Fail:** the same rule, definition, or checklist appears in two files; OR a description re-states identity the body already carries; OR synonyms rename one branch in the description.

**Defence:** collapse to a single source; replace the others with a one-line **context pointer**. The pointer's *wording* decides reach, so name what's behind it precisely.

## Gate 3 — Sediment

**Test:** every line still bears on what the skill does *now*, not what it used to do.

**Pass:** every line passes the relevance test — delete it mentally; does the skill lose behaviour? If not, it's sediment.
**Fail:** stale layers, version notes that aged, rules for a flow that no longer exists, motivational filler that was once a TODO.

**Defence:** delete the line. Do not rewrite. Sediment is cured by removal, not polishing.

## Gate 4 — Sprawl

**Test:** the main file is legible in one screenful AND only-every-branch material is in `SKILL.md`; only-some-branch material is disclosed behind pointers.

**Pass:** an agent can act from `SKILL.md` alone for the common path; references load only when a branch needs them.
**Fail:** main file forces scrolling to reach the workflow; OR a branch-specific detour sits inline; OR a reference is loaded unconditionally for material most runs don't need.

**Defence:** disclose behind a **context pointer** (by branch), or split by sequence. Do not trim a long file that is all one branch — that's a split problem, not a pruning problem.

## Gate 5 — No-op

**Test:** every line changes behaviour versus the model's default.

**Pass:** deleting the line would change what the agent does.
**Fail:** the line restates a default ("be thorough", "write clear code"), or a weak leading word that the model already obeys ("careful", "complete").

**Defence:** delete the line. If a *stronger* leading word would actually shift behaviour (e.g. "relentless" instead of "thorough"), swap the word in — that's a one-token patch, not a no-op.

## Running order

1. Gate 3 (sediment) and Gate 5 (no-op) first — they delete lines and shrink the surface the other gates must cover.
2. Gate 2 (duplication) — collapse now that the surface is pruned.
3. Gate 4 (sprawl) — disclose what remains branch-specific.
4. Gate 1 (premature completion) — sharpen criteria on what's left.
5. Re-run all five. Loop until clean.

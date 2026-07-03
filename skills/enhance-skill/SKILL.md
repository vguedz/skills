---
name: enhance-skill
description: Audit, grade, and patch a drafted skill against the five failure modes. Use when the user says "audit this skill", "grade this draft", "patch this skill", "enhance my skill", or after a skill has just been drafted and needs enforcement.
---

# Enhance Skill

This skill is the **procedure** — it enforces, it does not teach. Vocabulary, principles, and content-type model live in `writing-great-skills/SKILL.md`. **Read that first** if you have not this run. Everything below assumes its terms: *step*, *reference*, *branch*, *leading word*, *completion criterion*, *context pointer*, and the five failure modes — *premature completion*, *duplication*, *sediment*, *sprawl*, *no-op*.

## Workflow

1. **Locate the draft.** Ask for the skill path if not given. Read its `SKILL.md` and every file it discloses to.
2. **Run deterministic gates** via `scripts/validate-skill`. Fix anything it flags before the semantic loop — cheap wins first.
   - *Completion:* validator exits 0 with no findings listed.
3. **Run the five semantic gates.** For each, decide pass/fail and record *what* failed, *where* (file:line), and *why*. See `references/audit-gates.md` for the per-gate test.
   - *Completion:* all five gates scored, every failure pinned to a location.
4. **Patch.** For each failed gate, apply the named defence from writing-great-skills — do not re-explain the theory, just act:
   - premature completion → sharpen the criterion; only if irreducibly fuzzy *and* you observed the rush, split by sequence.
   - duplication → collapse to a single source; replace others with a one-line context pointer.
   - sediment → delete the stale line; do not rewrite.
   - sprawl → disclose behind a pointer (by branch) or split by sequence.
   - no-op → delete the line; if a stronger leading word would change behaviour, swap in that word instead.
   - *Completion:* every failure has a patch applied or a recorded reason it was deferred.
5. **Re-audit.** Loop back to step 2. Stop only when all gates pass.
   - *Completion:* validator clean AND all five semantic gates pass.
6. **Report.** One block: gates failed on first pass, patches applied, final pass/fail per gate, any deferrals with reasons.

## The five gates (summary)

Each is binary pass/fail. No 1–10 scores, no bands. The full test per gate lives in `references/audit-gates.md`.

- **Premature completion** — does every step end on a checkable, exhaustive completion criterion?
- **Duplication** — is each meaning in a single source of truth across all files?
- **Sediment** — does every line still bear on what the skill does?
- **Sprawl** — is only-every-branch material disclosed behind pointers; is the main file legible in one screenful?
- **No-op** — does every line change behaviour versus the model's default?

## When to stop

All gates green, validator clean. If a gate cannot pass without information you do not have (e.g. the user must decide a branch cut), defer it in the report with the question that blocks it — do not silently lower the bar.

## Boundaries

This skill does **not** author from scratch — that is `writing-great-skills`' job. It does **not** define vocabulary — borrow from `writing-great-skills`. It does **not** grade on a curve — gates are binary. If you find yourself rewriting the draft's content rather than enforcing its shape, you have left enforcement; hand back to the user.

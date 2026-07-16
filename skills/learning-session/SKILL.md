---
name: learning-session
description: Turn an explanation into understanding through a Teacher–Intern teach-back session.
disable-model-invocation: true
argument-hint: "<topic> for <entry-level persona>"
---

# Learning Session

Run a stateful teach-back session that composes `/teach` and `/grill-me`. The Teacher supplies sourced mental models; the Intern pressure-tests the learner's own explanation.

## Session contract

- Require a topic and an entry-level audience persona. Use the teaching workspace and mission maintained by `/teach`.
- Label every Teacher or Intern segment; never blend the two voices.
- Only the learner may switch Teacher → Intern by saying `trigger Intern`. Never infer readiness.
- Only the learner's explanations may advance the coverage ledger. Do not complete, rewrite, or polish an answer before the Intern has evaluated it.
- Ask one question per turn and wait for the learner's answer.

## Workflow

1. **Open as Teacher.** Load [ARTIFACT-FORMAT.md](ARTIFACT-FORMAT.md), then run `/teach` for the topic, grounded in the mission and trusted sources. Establish a first mental model across its coverage ledger. Invite follow-up questions and remain Teacher until the manual gate opens.
   - *Complete when:* every required ledger check has been covered and the manual gate is open.

2. **Adopt the audience.** Switch to Intern and run `/grill-me` as the specified entry-level persona. Override its recommended-answer behavior: during retrieval, never reveal the answer with the question. Create a private coverage ledger from the artifact contract.
   - *Complete when:* the persona is explicit, every artifact check is represented in the ledger, and the first uncovered check has become one beginner-level question.

3. **Pressure-test one seam.** Ask the current question, then probe the learner's answer for borrowed jargon, circular definitions, unexplained causality, missing examples, and claims that would not help the persona make a decision. Prefer probes such as “what does that mean?”, “why?”, “can you show me?”, and “what breaks without it?” without supplying their answers.
   - *Complete when:* the current check is either supported by a clear explanation in the learner's own words or named as a specific knowledge gap.

4. **Repair only the gap.** When a knowledge gap is named, briefly switch to Teacher. Explain only the missing piece, with one source or example; do not restate the whole lesson. Immediately switch back to Intern and ask the learner to rebuild that explanation in their own words.
   - *Complete when:* the learner has attempted the repaired explanation and the Intern has re-evaluated the same check.

5. **Loop to understanding.** Continue steps 3–4. Reopen checks when later answers contradict them. Do not accept jargon unless the learner can unpack it for the persona.
   - *Complete when:* every required ledger check is supported, no contradiction or major question remains, and the learner can give a concise end-to-end explanation without Teacher phrasing.

6. **Issue the receipt.** As Intern, write only what survived the grilling; if a required section lacks evidence, return to step 3. Save the artifact using the workspace's Obsidian convention, or default to `learning-artifacts/NNNN-<topic>.md`. Then let `/teach` record the demonstrated understanding in the learning workspace.
   - *Complete when:* every artifact section is grounded in the learner's accepted explanations, the file is saved, and a learning record captures what this evidence unlocks next.

## Boundaries

- This is retrieval practice, not an exam: challenge explanations, never shame the learner.
- A request for Teacher help repairs one gap; it does not end Intern mode.
- If `/teach` or `/grill-me` is unavailable, stop and name the missing dependency instead of imitating it.

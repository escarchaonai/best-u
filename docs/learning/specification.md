# Specification

## L-004 — Ambiguity costs the most

**Date:** 2026-11-28 · **Example:** [elicitation process](../process/elicitation.md), [D-006](../decisions/D-006-elicitation-process.md)

**Lesson:** When a specification has a gap, the AI does not ask. It fills the gap with something that sounds correct. Each gap closed before implementation is an error that does not occur later.

**Why:** A language model always produces a plausible answer. A plausible answer is not always the correct answer.

**In a team:** Ticket quality becomes the main factor of code quality. The QA engineer can own the acceptance criteria and the examples.

## L-005 — The person gives judgment; the AI gives the format

**Date:** 2026-11-30 · **Example:** [D-020](../decisions/D-020-tutor-role.md), question 3

**Lesson:** The owner describes a feature in informal Spanish. The AI changes it into EARS requirements. The owner does not need to write EARS. The owner decides what to do and checks the result.

**Why:** Writing a format is a mechanical task. Deciding what the product must do, and checking that the result is correct, needs domain knowledge and judgment.

**In a team:** Train people to specify and to review. Do not train them to write formats by hand.

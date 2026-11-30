# Decision Records

## L-010 — Recorded decisions are worth more than code

**Date:** 2026-11-28 · **Example:** [docs/decisions/](../decisions/README.md)

**Lesson:** Code shows what the system does. It does not show why. Decision records keep the why: the options, the selected option and the reason.

**Why:** A later AI session, a new team member or the owner in 6 months needs the why to change the system safely. Without it, people repeat rejected options.

**In a team:** Record each important decision in one short file. Group the questions of one topic in one decision (example: [D-020](../decisions/D-020-tutor-role.md) has 5 questions).

## L-011 — Do not repeat in one place what is in another place

**Date:** 2026-11-28 · **Example:** [D-017](../decisions/D-017-commit-message-detail.md)

**Lesson:** The first commit message copied the decision files of the same commit. A commit message refers to the IDs. It does not copy the content.

**Why:** Two copies of the same information become different when one copy changes.

**In a team:** Each piece of information has one source. Other places link to it.

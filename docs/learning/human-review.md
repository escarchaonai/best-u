# Human Review and Control

## L-006 — Control moves from writing to reviewing

**Date:** 2026-11-28 · **Example:** [journal 2026-11-28-01](../journal/en/2026-11-28-01-project-setup.md), section 3

**Lesson:** In the first session, the owner corrected the AI 4 times: rules not in EARS (D-008), one decision log that grows without limit (D-014), a commit message that repeated the diff (D-017), and no teaching (D-020). The owner controlled the project by reviewing, not by writing.

**Why:** When the AI writes, the person's control is in the rules that they define and in the review of the output against those rules.

**In a team:** The feeling "I do not control anything" is normal at the start. Make the new type of control explicit: who defines the rules, who reviews, and against which criteria.

## L-007 — The AI breaks its own rules

**Date:** 2026-11-28 · **Example:** [D-008](../decisions/D-008-assistant-rule-ids.md), [D-017](../decisions/D-017-commit-message-detail.md)

**Lesson:** The AI wrote a style guide and broke it 2 times in the same session. A written rule is an intention, not a guarantee.

**Why:** The AI does not check its output against all rules each time. It follows the rules that are most present in its context.

**In a team:** Automate the important rules: hooks that run tests and linters, a reviewer subagent, and CI. Do not depend on the AI to remember.

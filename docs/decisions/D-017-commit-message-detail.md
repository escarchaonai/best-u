# D-017 — Commit message detail

| Field | Value |
|---|---|
| Date | 2026-11-28 |
| Process | Owner question ("Is this much detail necessary?"); elicitation, single question |
| Related | D-013 (commit message format) |

**Context:** The first commit message draft had 12 action lines. All of the decisions, rejected options and lessons in those lines were already in the files of the same commit (`docs/decisions/`, journal). This broke style guide commit rule 3: "Do not repeat the diff in the action lines". The owner found it in review.

**Question:** How much detail does a commit message have?

| Option | Advantages | Disadvantages |
|---|---|---|
| A) Minimum (recommended) | Follows the rule. The message cannot become different from the files. Clean history. | The reader opens the files for the details. |
| B) Medium: minimum and the `rejected` lines | Helps a later AI session not to propose rejected options again. | The `rejected` lines are also in the decision files. |
| C) Full | All details are visible in `git log`. | Breaks the rule. The message can become different from the files when a decision changes. |

**Selected:** A — Minimum.

**Reason:** Each action line must give information that the diff does not show. If the commit contains a document with the details, refer to the document by its ID.

**Rules (added to the style guide, section 4):**

1. Write an action line only for information that is not in the commit's files.
2. If the commit adds or changes a decision, a requirement or a journal entry, refer to it by its ID. Do not copy its content.

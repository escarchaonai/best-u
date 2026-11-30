# D-021 — Interactive end-of-session test

| Field | Value |
|---|---|
| Date | 2026-11-30 |
| Process | Owner's own solution, after the first test |
| Changes | [D-020](D-020-tutor-role.md), question 3 (test format) |

**Context:** In the first end-of-session test, the assistant gave all 8 questions in one message. The owner wants an interactive test.

**Decision:** The assistant asks one question, waits for the answer, corrects it and explains it, and then asks the next question, until the end of the test.

**Reason:** Immediate feedback. An error does not affect the next answers, and the explanation comes when the doubt is fresh.

**Unchanged from D-020:** About 8 questions, mostly multiple choice, and 2 to 3 short open questions about the owner's team.

**Consequences:** AST-024 and AST-025 in `CLAUDE.md` change. D-020 status: "Partly superseded by D-021".

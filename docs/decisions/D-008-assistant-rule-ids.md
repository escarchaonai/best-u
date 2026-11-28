# D-008 — IDs for the assistant rules in CLAUDE.md

| Field | Value |
|---|---|
| Date | 2026-11-28 |
| Process | Elicitation, single question |

**Context:** The owner found that the rules in `CLAUDE.md` were not in EARS. The style guide requires EARS for rules in `CLAUDE.md`. The assistant loads `CLAUDE.md` in each session, but it reads linked documents only when it decides to open them. The key rules must be in `CLAUDE.md`, not only linked.

**Question:** How does the project identify the EARS rules in `CLAUDE.md`?

**Options:**

| Option | Advantages | Disadvantages |
|---|---|---|
| A) New area `AST`, with a link to the source rule (recommended) | `CLAUDE.md` is complete without other files. Each rule is traceable. | New IDs to maintain. |
| B) Copy the `PRJ` and `PRC` rules with their IDs | No new IDs. | The same text is in two places and can become different. Some rules have no ID. |
| C) Links to the IDs only | Short file. No copied text. | The assistant can fail to open the links and not apply the rules. |

**Selected:** A — New area `AST`.

**Reason:** The rules are always in context and each rule links to its source.

**Lesson (for the journal):** The first version of `CLAUDE.md` broke the project's own style guide. The owner found the error in review. Review AI output against the project rules, also when the AI wrote the rules.

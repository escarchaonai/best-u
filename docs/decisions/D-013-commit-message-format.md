# D-013 — Commit message format

| Field | Value |
|---|---|
| Date | 2026-11-28 |
| Process | Owner's own solution, given as a clarification to question 5 of 5 |

**Decision:** Use [Contextual Commits](https://github.com/berserkdisruptors/contextual-commits) v0.1.0 for all commit messages. Refer to the [style guide](../style-guide.md#4-commit-messages--contextual-commits).

**Research:**
- Contextual Commits extend Conventional Commits. The subject line tells what changed. Typed action lines in the body (`intent`, `decision`, `rejected`, `constraint`, `learned`) tell why. Source: [README](https://cdn.jsdelivr.net/gh/berserkdisruptors/contextual-commits@main/README.md), [SPEC](https://cdn.jsdelivr.net/gh/berserkdisruptors/contextual-commits@main/SPEC.md).
- The spec is v0.1.0 (MIT). It is new and not widely adopted.
- Related proposals: [Lore](https://arxiv.org/html/2603.15566) (git trailers for constraints and rejected alternatives) and [QAC](https://dev.to/hubtheocoelho/introducing-qac-a-commit-message-specification-for-ai-agents-4opd).

**Reason:** The commit history records why each change happened. This helps AI assistants in later sessions and shows the reasoning to recruiters. It fits the decision log and the requirement IDs.

**Not decided:** The spec ships optional agent skills (`contextual-commit`, `/recall`). The project does not install them now (P-007: add parts only when a real need exists).

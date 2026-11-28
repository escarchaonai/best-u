# D-014 — Decision record structure

| Field | Value |
|---|---|
| Date | 2026-11-28 |
| Process | Owner proposal; elicitation, single question |

**Context:** The owner found that one `decision-log.md` file grows without limit. The project had 13 decisions after the first session.

**Question:** How does the project organize the decision records?

**Research:** The most common practice is one file for each decision. Examples: Architecture Decision Records by Michael Nygard, `adr-tools`, and MADR (Markdown Any Decision Records). MADR uses `docs/decisions/` as its default folder. Source: [adr.github.io](https://adr.github.io/).

| Option | Advantages | Disadvantages |
|---|---|---|
| A) One file for each decision, with an index (recommended) | Industry standard. Stable links. Git history for each decision. No conflicts between parallel sessions. | Many small files. |
| B) One file for each phase | Small change. | Phase 3 will have most decisions and its file will be long. |
| C) One file with an index | Simplest. | Does not solve the problem. The assistant must read a large file to find one decision. |

**Selected:** A — One file for each decision, with an index.

**Reason:** The files stay small, and the format is the industry standard.

**Rules:**

1. Name each file `D-<NNN>-<short-title>.md`.
2. When you add a decision, add one row to the [index](README.md).
3. Do not renumber or delete a decision. If a decision changes, write a new decision and mark the old decision as `Superseded by D-<NNN>`.

**Not decided:** Phase 2 decides if ADRs use this folder or `docs/adr/`.

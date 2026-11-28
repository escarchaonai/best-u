# D-016 — Project status file

| Field | Value |
|---|---|
| Date | 2026-11-28 |
| Process | Owner question ("Can a new session continue?"); elicitation, single question |

**Context:** The owner asked if a new session has all the information to continue. `CLAUDE.md` gives the rules, but not the current state: work in progress, next steps and open questions. The state changes in each session.

**Question:** Where does the project keep the current state and the next steps?

| Option | Advantages | Disadvantages |
|---|---|---|
| A) `docs/status.md` and a rule in `CLAUDE.md` (recommended) | `CLAUDE.md` stays short and stable. Git history shows how the project moves. | The assistant must follow the rule to read the file. |
| B) A section in `CLAUDE.md` | Always loaded. | `CLAUDE.md` changes each session and grows. Stable rules mix with changing state. |
| C) Only the journal | No new file. | The session must find the last entry. The journal is for learning, not for project management. |

**Selected:** A — `docs/status.md` and a rule in `CLAUDE.md`.

**Reason:** Stable rules stay in `CLAUDE.md`. The changing state has its own file.

**Consequences:**

- AST-018: read `docs/status.md` at the start of each session.
- AST-019: update `docs/status.md` at the end of each session.
- AST-012 (update the phase line in `CLAUDE.md`) is deleted. The phase is in `docs/status.md`.

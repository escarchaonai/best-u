# Learning Notebook

This notebook records what the owner learns about AI-assisted development. Each lesson comes from a real event in this project. At the end of the project, this notebook is the base for the team playbook (P-009).

Refer to [D-020](../decisions/D-020-tutor-role.md) for how the tutor role works.

## Topic map

Status values:

- **Pending** — not taught yet.
- **Seen** — taught at least once.
- **Mastered** — the owner answered the test questions about this topic correctly in 2 different sessions.

| # | Topic | File | Status |
|---|---|---|---|
| 1 | Context and memory | [context.md](context.md) | Seen |
| 2 | Specification | [specification.md](specification.md) | Seen |
| 3 | Human review and control | [human-review.md](human-review.md) | Seen |
| 4 | Permissions and scope of the AI | [permissions.md](permissions.md) | Seen |
| 5 | Decision records | [decision-records.md](decision-records.md) | Seen |
| 6 | Metrics and productivity | [metrics.md](metrics.md) | Seen (introduction only) |
| 7 | Verification: tests, hooks, CI | — | Pending |
| 8 | Subagents and skills | — | Pending |
| 9 | Parallel work (sessions, worktrees) | — | Pending |
| 10 | Cost (tokens, models, effort) | — | Pending |
| 11 | Security and privacy | — | Pending |
| 12 | Team roles and rollout | [team-rollout.md](team-rollout.md) | Seen |
| 13 | AI features in the product | — | Pending |

Add a topic to this table before you add its file.

## Lesson format

```markdown
## L-<NNN> — <Lesson title>

**Date:** YYYY-MM-DD · **Example:** <link to a decision, journal entry or commit>

**Lesson:** <the idea, in 1 to 3 sentences>

**Why:** <why it is true>

**In a team:** <how to apply it in a team>
```

Lesson IDs are unique across all topic files.

## Rules

- The notebook contains lessons only. It does not contain tests or the owner's answers (D-020).
- Each lesson links to a real example in this repository.

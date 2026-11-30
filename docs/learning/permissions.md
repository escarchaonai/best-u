# Permissions and Scope of the AI

## L-008 — The AI tends to do too much

**Date:** 2026-11-28 · **Example:** [journal 2026-11-28-01](../journal/en/2026-11-28-01-project-setup.md), section 3; AST-009 and AST-016 in [CLAUDE.md](../../CLAUDE.md)

**Lesson:** At the start, the AI began to set up the project when the owner wanted advice only. Rules like "ask before a task when unsure" (AST-009) and "do not commit until the owner asks" (AST-016) limit this.

**Why:** An AI assistant is built to complete tasks. Without limits, it moves to the next step that seems logical.

**In a team:** Decide what the AI can do alone and what needs approval. This is a management decision. Configure it (permissions, rules); do not leave it to chance.

## L-009 — Check the identity before you publish

**Date:** 2026-11-28 · **Example:** [D-019](../decisions/D-019-commit-author-identity.md)

**Lesson:** Before a first push, check the commit author name and email. The global Git configuration can contain an identity that must not be public in that repository.

**Why:** After a push to a public repository, the history is very hard to remove. Forks and caches keep it.

**In a team:** For personal or open-source work, set the identity for each repository. Use the GitHub noreply email for public repositories.

# Team Roles and Rollout

## L-013 — A demo does not teach a workflow

**Date:** 2026-11-30 · **Example:** [D-020](../decisions/D-020-tutor-role.md)

**Lesson:** In the first session, the owner saw the AI work and learned nothing. People learn a workflow when they understand why each step exists and when they recall it later without help.

**Why:** Research shows high utility for two techniques: asking *why* (elaborative interrogation) and testing yourself (practice testing). Reading or watching again has low utility. Source: [Dunlosky et al. (2013)](https://journals.sagepub.com/doi/10.1177/1529100612453266).

**In a team:** When you introduce AI-assisted development, do not stop at a demo. Explain why each step exists, let people do the workflow themselves, and check later that they remember it.

## L-015 — Measure the team, not the person

**Date:** 2026-11-30 · **Example:** end-of-session test 2026-11-30, question 8

**Lesson:** "I make 3 times more pull requests with AI" does not prove a gain. Compare with the person's baseline on similar tickets, and include the cost that moves to other people: review time, waiting time and change requests.

**Why:** One person can go faster while the team goes slower, because the reviewers become the bottleneck. More pull requests can also mean smaller pull requests, not more speed.

**In a team:** Report team metrics (lead time, rework, escaped defects, review wait time), not individual output.

## L-016 — A complete handover

**Date:** 2026-11-30 · **Example:** end-of-session test 2026-11-30, question 7

**Lesson:** When a person leaves a task for the AI or for a colleague, the handover has: the branch pushed (also when the work is not finished), a draft pull request with what is done, what is next, the decisions, the test status and the open questions.

**Why:** Code that stays on a laptop does not exist for the next person. Open questions that are not written are filled by the AI with plausible guesses (L-004).

**In a team:** In a team, the state of each task goes with the task (pull request or ticket). A shared status file is for the general project state only, or people overwrite each other.

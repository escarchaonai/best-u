# Context and Memory

## L-001 — The AI has no memory between sessions

**Date:** 2026-11-28 · **Example:** [D-016](../decisions/D-016-project-status-file.md), [status.md](../status.md)

**Lesson:** Each session starts with no memory of earlier sessions. The AI knows only what is written in files that it reads, and what it can check with tools.

**Why:** The model does not keep state between conversations. If the state is not in a file, it is lost when the chat closes.

**In a team:** When a person leaves a task for the AI or for a colleague, the handover must be written: in the ticket, in a status file or in the pull request. Information in a closed chat or in a person's head is lost.

## L-002 — `CLAUDE.md` is the onboarding document of the AI

**Date:** 2026-11-28 · **Example:** [CLAUDE.md](../../CLAUDE.md), [D-008](../decisions/D-008-assistant-rule-ids.md)

**Lesson:** Claude Code loads `CLAUDE.md` automatically at the start of each session. It reads linked documents only if it decides to open them. Rules that must always apply go inside `CLAUDE.md`.

**Why:** A link is not a guarantee. The AI can skip a link that it does not consider relevant.

**In a team:** Give one person (usually the tech lead) ownership of `CLAUDE.md`. Keep it short. Each time the AI makes the same mistake twice, add one rule.

## L-003 — An out-of-date status is worse than no status

**Date:** 2026-11-28 · **Example:** commit `2743cb4` (status fixed before the push)

**Lesson:** The status file must be true at the moment of each commit. A false status makes the next session confident about something wrong.

**Why:** The AI trusts the documents that it reads. It cannot know that a document is old unless it checks the real state (Git, tools).

**In a team:** Update the status as part of the work, not after it. The AI should also check the real state (Git, CI) and not only the documents.

## L-014 — Long sessions weaken the rules; one task, one session

**Date:** 2026-11-30 · **Example:** end-of-session test 2026-11-30, question 4 (the owner gave this idea)

**Lesson:** The context window is the text that the AI can keep in view at one time. In a long session, early instructions have less weight, and when the conversation is full, it is summarized and details are lost. Short sessions reduce this risk. Automated checks remove it.

**Why:** A new session starts with a clean context: `CLAUDE.md`, the status file and the task. But a clean context does not guarantee that the AI follows every rule. The first rule error in this project occurred early in a session.

**In a team:** Use "one task, one session", and write the state before you close each session. Use hooks and CI for the rules that must never fail.

# 2026-11-28 — Project setup

**Phase:** Before Phase 1 · **Related:** D-001 to D-019, PRJ-001 to PRJ-020, PRC-001 to PRC-017, AST-001 to AST-021

## 1. Session goal

- Understand how an AI-driven development workflow operates.
- Define the project: goals, product concept, phases and working rules.
- Record everything in the repository so that no later session repeats it.

## 2. What the AI did well

- Changed a long conversation into a charter, a style guide, a process document and a decision log.
- Gave options with advantages and disadvantages for each decision, and a recommendation.
- Checked the computer before it recommended options (OneDrive, VS Code, installed tools).
- Found an inconsistency: PRJ-004 required a journal before the owner decided to keep one (P-002).
- Researched Contextual Commits before it wrote the commit rules.

## 3. Where the AI failed and how it was found

- **Started work too early.** After the owner said "mobile", the AI started to check tools to build the project. The owner wanted advice only and stopped it. → Added AST-009: ask before starting a task when unsure.
- **Broke its own style guide.** The first `CLAUDE.md` had rules in plain imperatives, not EARS, although the style guide requires EARS. The owner found it in review. → D-008: rules in EARS with `AST` IDs.
- **Broken heading links.** The first decision log used a link syntax that GitHub does not support. The AI found and fixed it.
- **Repeated the diff in the commit message.** The first commit message draft had 12 action lines that copied the decision files of the same commit. This broke the project's own commit rule. The owner asked if so much detail was necessary. → D-017: minimum commit messages that refer to IDs.

- **Did the work but did not teach.** The AI produced documents and decisions, but it did not explain why each step exists or how to apply it to a team. The owner said at the end of the session that they did not learn anything. This fails goal G1. → First task of the next session: define the tutor role of the assistant.

## 4. What changes

- All decisions follow the elicitation process: one question at a time, researched options, owner selects.
- `CLAUDE.md` rules are in EARS and link to their source requirements.
- One journal entry for each session: the AI writes the facts, the owner writes the reflection.
- Commits use Contextual Commits.
- One file for each decision, with an index (D-014). The owner saw that one decision log file grows without limit.
- A new session can continue the project: `docs/status.md` keeps the state (D-016), and the charter keeps the owner context, the Phase 1 plan and the portfolio strategy. The owner asked if a new session had all the information; the answer was "not yet".

## 5. Reflection (owner)

A large amount of documentation was created only to stabilize the start of the project. On one hand, I think this is good, because everything is documented. On the other hand, I think that at the end of the project there will be an overwhelming amount of documentation that nobody will read. Because I come from a "traditional" development process, I am a bit scared, because I have the impression that I do not control anything. But the goal is to learn in an ordered and practical way, so I am moving forward.

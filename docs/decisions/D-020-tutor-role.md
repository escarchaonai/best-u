# D-020 — Tutor role of the assistant

| Field | Value |
|---|---|
| Date | 2026-11-30 |
| Process | Elicitation, 5 questions (and 1 follow-up question) |
| Related | Goal G1, P-009 (team playbook) |

**Context:** At the end of the first session, the owner said: "I did not learn anything. You did not explain anything." The assistant did the work but did not explain why. This failed goal G1. The owner wants the assistant to also act as a personal tutor.

**Research:** Two learning techniques have high utility: elaborative interrogation (ask *why* something is true) and practice testing (recall without looking). Distributed practice (review over time) also has high utility. Source: [Dunlosky et al. (2013), *Improving Students' Learning With Effective Learning Techniques*](https://journals.sagepub.com/doi/10.1177/1529100612453266).

## Question 1: When does the assistant explain?

| Option | Advantages | Disadvantages |
|---|---|---|
| A) At each step (recommended) | Context is fresh. The owner sees the reasoning in real time. | Longer sessions. |
| B) At the end of each block | Fewer interruptions. | The explanation is separate from the action. |
| C) Only when the owner asks | Fastest. | The owner does not know what to ask at the start. This failed in the first session. |

**Selected:** A — At each step.

## Question 2: What format and depth?

| Option | Advantages | Disadvantages |
|---|---|---|
| A) Short block, and more detail on request (recommended) | The owner always reads it. More depth only where it is useful. | Depth is not automatic. |
| B) Full explanation each time | Most learning for each step. | Too much text. The owner starts to skip it. |
| C) Adaptive (full the first time, a reference later) | Less repetition. | Needs a record of what the owner saw. |

**Selected:** A — Short block: "Why" (1 to 2 lines) and "In your team" (1 to 2 lines). When the owner says "amplía", the assistant gives the full explanation with examples, alternatives and sources.

## Question 3: How does the owner keep what they learn?

| Option | Advantages | Disadvantages |
|---|---|---|
| A) Summary and 3 questions, and a review at the start of the next session (recommended) | Uses recall and spaced review. About 5 minutes. | Few questions. |
| B) Summary only | Less effort. | Reading a summary gives a false feeling of knowledge. |
| C) Practical exercise | Strongest learning. | 15 to 30 extra minutes for each block. |

**Selected:** Owner's own solution: option A with a longer test. No practical exercises for mechanical tasks (for example, writing EARS). The AI changes the owner's informal Spanish into EARS. The owner's role is judgment: decide what to do and check the result.

### Follow-up question: What is the test format?

| Option | Advantages | Disadvantages |
|---|---|---|
| A) 8 mixed questions (recommended) | Mostly multiple choice (fast), and 2 to 3 short open questions about the owner's team. About 10 minutes. | — |
| B) 10 multiple-choice questions | Very fast. | Recognition is easier than recall. Less learning. |
| C) 5 open questions | Strongest recall. Closest to the owner's daily work. | More effort each session. |

**Selected:** A — About 8 mixed questions. The assistant corrects each answer and explains each error.

## Question 4: Where are the lessons kept?

| Option | Advantages | Disadvantages |
|---|---|---|
| A) Notebook by topic in `docs/learning/` (recommended) | One file for each topic. Each lesson links to a real example. Becomes the team playbook. | More files. |
| B) A section in each journal entry | No new files. | Lessons are split by date. The playbook needs a reorganization. |
| C) Outside the repository | Private. | Recruiters do not see the learning. Later sessions cannot read it. |

**Selected:** A — Notebook by topic in `docs/learning/`. The repository contains the lessons only. It does not contain the tests or the owner's answers.

## Question 5: Syllabus or learn as we go?

| Option | Advantages | Disadvantages |
|---|---|---|
| A) Hybrid, with a topic map (recommended) | Real lessons from the project, and full coverage. The assistant causes a topic on purpose if it does not occur. | The map needs maintenance. |
| B) Learn as we go only | All practical. | Gaps (metrics, cost, team rollout) can stay. |
| C) Structured course | Ordered and complete. | More theory. Slows the project. |

**Selected:** A — Hybrid, with a topic map in `docs/learning/README.md`.

## Consequences

- New assistant rules AST-022 to AST-029 in `CLAUDE.md` (section "Tutor rules").
- New project requirement PRJ-021.
- New folder `docs/learning/` with the topic map and the first lessons from the first session.

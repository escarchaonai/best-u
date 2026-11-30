# Style Guide — STE and EARS

This guide tells you how to write in this project. It applies to people and to AI assistants.

## 1. Where each style applies

| Document | STE | EARS |
|---|---|---|
| `CLAUDE.md`, subagents, skills | Yes | For rules |
| Feature specifications (`docs/features/`) | Yes | Yes |
| Ticket acceptance criteria | Yes | Yes |
| ADRs and the decision log | Yes | No |
| Process documents (`docs/process/`) | Yes | For rules |
| Pull request descriptions | Yes | No |
| Market study (`docs/research/`) | Clear and analytical, not strict STE | No |
| Learning journal, blog posts | No. Use your own voice. | No |
| Original feature descriptions (Spanish) | No. Keep them as the owner wrote them. | No |

## 2. STE (Simplified Technical English) — flexible version

This project uses the **writing rules** of ASD-STE100. It does **not** limit words to the STE approved dictionary, because that dictionary is too small for software topics.

### Rules

1. Write short sentences. Procedures: 20 words or fewer. Descriptions: 25 words or fewer.
2. Write one instruction in each sentence.
3. Use the active voice.
4. Use the imperative for instructions ("Run the tests.").
5. Use one word for one meaning. Do not use synonyms for the same thing.
6. Use the terms in the project glossary. If a term is new, add it to the glossary.
7. Do not use phrasal verbs when a simple verb exists ("start", not "kick off").
8. Do not use vague words ("some", "stuff", "nice", "properly").
9. Write numbers and units clearly ("2.5 kg", not "a bit more weight").
10. Put conditions before instructions ("If the test fails, fix the code.").

### Example

> ❌ It would be nice if you could try to make sure tests are run before considering stuff done.
>
> ✅ Run all tests before you mark a task as done. If a test fails, fix the code. Do not change the test.

## 3. EARS (Easy Approach to Requirements Syntax)

Write each requirement with one of these patterns.

| Pattern | Template | Example |
|---|---|---|
| Ubiquitous | The `<system>` shall `<response>`. | The app shall store all user data on the device. |
| Event-driven | **When** `<trigger>`, the `<system>` shall `<response>`. | When the user completes a session, the app shall ask for pump, soreness and joint pain for each trained muscle group. |
| State-driven | **While** `<state>`, the `<system>` shall `<response>`. | While the user is in a deload week, the app shall reduce the planned sets by 50%. |
| Unwanted behavior | **If** `<condition>`, **then** the `<system>` shall `<response>`. | If the user reports joint pain for the same exercise in 2 consecutive sessions, then the app shall suggest a replacement exercise. |
| Optional feature | **Where** `<feature>`, the `<system>` shall `<response>`. | Where the health integration is on, the app shall import the daily body weight. |
| Complex | Combine the keywords in the order **Where → While → When / If**. | While the user is in a calorie deficit, when the strength trend drops for 2 weeks, the app shall show a plateau warning. |

### Rules for requirements

1. Use "shall" for a requirement. Do not use "should", "may" or "will".
2. Write one response in each requirement.
3. Make each requirement testable. Give numbers, limits and units.
4. Give each requirement a unique ID: `REQ-<AREA>-<NNN>`.
5. Do not reuse or renumber an ID. If you remove a requirement, mark it as `Deleted`.
6. Give at least one acceptance example with concrete values for each requirement.

### Requirement areas

| Area code | Area |
|---|---|
| `PRJ` | Project-level rules (charter) |
| `PRC` | Process rules (how we work) |
| `AST` | Assistant rules (`CLAUDE.md`). Each rule links to its source requirement. |
| `TRN` | Training |
| `NUT` | Nutrition |
| `BOD` | Body metrics (weight, measurements) |
| `RCP` | Recomposition dashboard and cross-data insights |
| `APP` | General app behavior (offline, settings, data) |

Add new area codes to this table before you use them.

### Traceability

Each requirement links to its tests and to the pull request that implements it.

```
REQ-TRN-004 → test "suggests replacement after 2 sessions with joint pain" → PR #12
```

## 4. Commit messages — Contextual Commits

This project uses [Contextual Commits](https://github.com/berserkdisruptors/contextual-commits) v0.1.0 (D-013). Contextual Commits extend [Conventional Commits](https://www.conventionalcommits.org/). The subject line tells **what** changed. The action lines in the body tell **why**.

### Format

```
<type>(<scope>): <description>

<action>(<scope>): <description>
<action>(<scope>): <description>

<footers>
```

### Action types

| Action | Use it for |
|---|---|
| `intent` | What the owner wanted, and why. |
| `decision` | The approach that was selected when alternatives existed. |
| `rejected` | An alternative that was not selected. Always give the reason. |
| `constraint` | A hard limit that shaped the approach. |
| `learned` | A fact or a problem that was found. It prevents future mistakes. |

### Rules

1. Write the subject line in the Conventional Commits format. Do not put action lines in the subject line.
2. Write each action line on one line.
3. Do not repeat the diff in the action lines. Write only information that the diff does not show.
4. Do not invent `intent`, `rejected`, `constraint` or `learned` lines. Write them only when the session gives evidence.
5. Do not add action lines to trivial commits (typo, formatting, dependency update).
6. When a commit implements a decision or a requirement, write its ID in the action line (for example, `decision(journal): one folder for each language (D-011)`).
7. Use scopes from the scope table. Before you use a new scope, add it to the table.
8. Keep the message to the minimum (D-017). Write an action line only for information that is not in the commit's files.
9. If the commit adds or changes a decision, a requirement or a journal entry, refer to it by its ID. Do not copy its content into the message.

### Example

```
docs(repo): set up project foundation

intent(repo): record the project setup so that a new session can continue without the planning conversation

Decisions D-001 to D-017: docs/decisions/README.md
```

### Scopes

| Scope | Area |
|---|---|
| `charter` | Project charter |
| `style` | Style guide |
| `process` | Process documents |
| `decisions` | Decision records (`docs/decisions/`) |
| `journal` | Learning journal |
| `learning` | Learning notebook (`docs/learning/`) |
| `assistant` | `CLAUDE.md` and assistant configuration |
| `repo` | Repository setup (`README.md`, `.gitignore`) |

## 5. Glossary

| Term | Meaning |
|---|---|
| Owner | The person who runs this project and makes all decisions. |
| Assistant | The AI assistant (Claude) that works on this project. |
| Recomposition | A phase where the user loses fat and gains muscle at the same time, with calories near maintenance. |
| RIR | Reps in reserve: the number of reps the user can still do before failure. |
| MV / MEV / MAV / MRV | Volume landmarks: maintenance volume, minimum effective volume, maximum adaptive volume, maximum recoverable volume. Unit: hard sets per muscle group per week. |
| Mesocycle | A training block of 4 to 6 weeks that ends with a deload. |
| Deload | A week with reduced training volume and intensity, for recovery. |
| Autoregulation | Changing the training plan from user feedback (pump, soreness, joint pain, workload). |
| Gap | Missing or unclear information in a feature description. |

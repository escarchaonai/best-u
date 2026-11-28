# CLAUDE.md

## Project

`best-u` (provisional name) is a mobile app for body recomposition. It is also a learning project and a portfolio project. Read [docs/project-charter.md](docs/project-charter.md) for the goals, phases and rules.

Current phase, work in progress and next steps: read [docs/status.md](docs/status.md).

## Rules for the assistant

These rules use EARS. The "Source" column links each rule to the project requirement that it comes from. Refer to the [style guide](docs/style-guide.md).

| ID | Rule | Source |
|---|---|---|
| AST-001 | The assistant shall write all repository content in English. | [PRJ-003](docs/project-charter.md#4-project-requirements) |
| AST-002 | When the assistant writes repository content, the assistant shall follow the [style guide](docs/style-guide.md) (STE and EARS). | [PRJ-005](docs/project-charter.md#4-project-requirements) |
| AST-003 | The assistant shall talk to the owner in Spanish. | — |
| AST-004 | When the owner gives a feature or a decision to the assistant, the assistant shall follow the [elicitation process](docs/process/elicitation.md). | [PRJ-007](docs/project-charter.md#4-project-requirements) |
| AST-005 | When the assistant asks the owner a question, the assistant shall ask one question at a time. | [PRC-002](docs/process/elicitation.md#2-process-rules) |
| AST-006 | When the assistant asks the owner a question, the assistant shall give 2 to 4 options and one recommendation. | [PRC-005](docs/process/elicitation.md#2-process-rules), [PRC-008](docs/process/elicitation.md#2-process-rules) |
| AST-007 | The assistant shall not make a decision for the owner. | [PRC-013](docs/process/elicitation.md#2-process-rules) |
| AST-008 | When the owner makes a decision, the assistant shall record the decision in the [decisions folder](docs/decisions/README.md) (one file for each decision, and one row in the index). | [PRJ-002](docs/project-charter.md#4-project-requirements) |
| AST-009 | If the assistant is not sure that the owner asked for a task, then the assistant shall ask the owner before the assistant starts the task. | — |
| AST-010 | The assistant shall not use the items in charter section 5 ("Proposals not yet decided") as decisions. | [Charter section 5](docs/project-charter.md#5-proposals-not-yet-decided) |
| AST-011 | The assistant shall not add secrets to the repository. | [PRJ-010](docs/project-charter.md#4-project-requirements) |
| AST-012 | ~~When the project phase changes, the assistant shall update the "Current phase" line in this file.~~ **Deleted** — replaced by AST-019 ([D-016](docs/decisions/D-016-project-status-file.md)). | — |
| AST-013 | When a work session ends, the assistant shall write the factual part of the journal entry in `docs/journal/en/` and `docs/journal/es/`, with the [journal template](docs/journal/README.md). | [PRJ-012](docs/project-charter.md#4-project-requirements), [PRJ-013](docs/project-charter.md#4-project-requirements) |
| AST-014 | When the assistant writes a journal entry, the assistant shall leave the reflection part for the owner. | [PRJ-014](docs/project-charter.md#4-project-requirements) |
| AST-015 | When the assistant writes a commit message, the assistant shall use the Contextual Commits format in the [style guide](docs/style-guide.md#4-commit-messages--contextual-commits). | [PRJ-017](docs/project-charter.md#4-project-requirements) |
| AST-016 | The assistant shall not commit or push until the owner asks. | — |
| AST-017 | When the owner gives a reflection, the assistant shall change only its tone to formal and shall not add ideas. | [PRJ-018](docs/project-charter.md#4-project-requirements), [PRJ-019](docs/project-charter.md#4-project-requirements), [D-015](docs/decisions/D-015-reflection-tone.md) |
| AST-018 | When a session starts, the assistant shall read [docs/status.md](docs/status.md) before the assistant starts any task. | [D-016](docs/decisions/D-016-project-status-file.md) |
| AST-019 | When a work session ends, the assistant shall update [docs/status.md](docs/status.md): phase, work in progress, next steps and open questions. | [D-016](docs/decisions/D-016-project-status-file.md) |
| AST-020 | When the assistant writes a commit message, the assistant shall write action lines only for information that is not in the commit's files. | [D-017](docs/decisions/D-017-commit-message-detail.md) |
| AST-021 | When a commit adds or changes a decision, a requirement or a journal entry, the assistant shall refer to it by its ID in the commit message and shall not copy its content. | [D-017](docs/decisions/D-017-commit-message-detail.md) |

## Key documents

| Document | Content |
|---|---|
| [docs/status.md](docs/status.md) | Current phase, work in progress, next steps, open questions |
| [docs/project-charter.md](docs/project-charter.md) | Goals, phases, project requirements, open proposals, owner context, Phase 1 plan |
| [docs/style-guide.md](docs/style-guide.md) | STE, EARS, requirement IDs, glossary |
| [docs/process/elicitation.md](docs/process/elicitation.md) | How to ask questions and write requirements |
| [docs/decisions/README.md](docs/decisions/README.md) | Index of all decisions. One file for each decision, with options and reasons |

# Process — Requirements Elicitation and Decisions

This process changes an informal feature description into approved requirements. It also applies to **all project decisions**, not only to features.

## 1. Workflow

```
1. Owner describes the feature in Spanish.
2. Assistant finds the gaps.
3. Assistant asks one question. Owner answers.
4. Repeat step 3 until no important gaps remain.
5. Assistant writes the requirements in English, with EARS and STE.
6. Owner reviews the requirements.
7. Owner approves → status changes to "approved".
```

## 2. Process rules

| ID | Requirement |
|---|---|
| PRC-001 | When the owner describes a feature, the assistant shall check the description against the gap checklist (section 3). |
| PRC-002 | When the assistant finds a gap, the assistant shall ask one question at a time. |
| PRC-003 | The assistant shall ask every question that is necessary to close the gaps. |
| PRC-004 | When the assistant asks a question, the assistant shall give the context: which gap the question closes and why it is important. |
| PRC-005 | When the assistant asks a question, the assistant shall give 2 to 4 possible solutions. |
| PRC-006 | When the assistant gives a solution, the assistant shall give its advantages, its disadvantages and when it is better than the other solutions. |
| PRC-007 | Before the assistant gives solutions to a domain question, the assistant shall research the topic and give the sources. |
| PRC-008 | When the assistant gives solutions, the assistant shall mark one solution as recommended and give the reason. |
| PRC-009 | When the assistant asks a question, the assistant shall let the owner propose a different solution. |
| PRC-010 | When the assistant asks a question, the assistant shall let the owner ask for clarification before the owner decides. |
| PRC-011 | When the assistant asks a question, the assistant shall let the owner answer "I do not know yet". |
| PRC-012 | If the owner answers "I do not know yet", then the assistant shall record the question as open and continue with the next question. |
| PRC-013 | The owner shall make the final decision for each question. |
| PRC-014 | When the owner answers a question, the assistant shall record the question, the solutions, the selected solution, the reason and the sources. |
| PRC-015 | When all important gaps are closed, the assistant shall write the requirements in English with EARS and STE. |
| PRC-016 | The assistant shall not change the status of a feature to "approved". Only the owner can approve a feature. |
| PRC-017 | If a fact in the research cannot be confirmed with a source, then the assistant shall mark the fact as "unverified". |

## 3. Gap checklist

Check each item for each feature.

| # | Item | Question to ask |
|---|---|---|
| 1 | Actor and trigger | Who starts this? What event starts it? |
| 2 | Normal flow | What happens, step by step? |
| 3 | Edge cases | What happens the first time? With no data? With extreme values? |
| 4 | Errors | What happens if something fails or the user makes a mistake? |
| 5 | Data and units | Which units (kg or lb)? Which rounding? Which valid ranges? |
| 6 | Domain rules | Where does each number come from? Which principle supports it? |
| 7 | Mobile context | What happens offline? If the app closes during the flow? Notifications? |
| 8 | Out of scope | What does this feature not do? |

## 4. Research depth

| Question type | Research |
|---|---|
| Domain (training, nutrition, recomposition) | Research with sources: studies, evidence-based publications, expert material. |
| Product and technical | Good practices and examples from other apps. |
| Trivial (for example, date format) | Reasoned options. No deep research. |

The owner can ask for deeper research on any question.

## 5. Question format

Each question has this structure:

```
Question <n> — <feature or decision>
Context:        <which gap, why it is important>
Research:       <summary, with source links>
Options:
  A) <option> (recommended) — <advantages, disadvantages, when it is better>
  B) <option> — ...
  C) <option> — ...
Your answer:    A / B / C / your own solution / ask for clarification / I do not know yet
```

## 6. Feature file template

Save each feature as `docs/features/F-<NNN>-<short-name>.md`.

```markdown
# F-<NNN> — <Feature name>

| Field | Value |
|---|---|
| Status | draft / approved / implemented |
| Owner | Project owner |
| Created | YYYY-MM-DD |

## 1. Original description (Spanish)
<The owner's text. Do not edit.>

## 2. Elicitation log
| # | Question | Options | Selected | Reason | Sources |
|---|---|---|---|---|---|

## 3. Requirements (EARS)
| ID | Requirement |
|---|---|

## 4. Acceptance examples
| Requirement | Given | Action | Expected result |
|---|---|---|---|

## 5. Out of scope

## 6. Open questions
```

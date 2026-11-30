# Project Charter — best-u

| Field | Value |
|---|---|
| Status | Active — Phase 1 (market study) not started |
| Owner | Project owner (engineering manager) |
| Created | 2026-11-28 |
| Name | `best-u` (provisional, see [D-003](decisions/D-003-app-name.md)) |

## 1. Purpose

This project has three goals. The goals are in priority order.

| ID | Goal |
|---|---|
| G1 | **Learn.** The owner learns how AI-driven development workflows operate, with Claude and Claude Code. |
| G2 | **Show.** Recruiters and hiring managers can see that the owner uses AI with control, judgment and measurement. |
| G3 | **Build.** The project builds a mobile app for body recomposition that the owner uses. |

If the market study finds that the product is not viable as a business, the project continues. G1 and G2 do not depend on G3 being a business.

## 2. Product concept (provisional)

The market study (Phase 1) will confirm or change this concept.

- A mobile app for iOS and Android.
- The app combines strength-training tracking and nutrition tracking.
- The app targets users in **body recomposition**: users who lose fat and gain muscle at the same time.
- The main value is the **link between training data and nutrition data**. Examples:
  - Detect a strength plateau during a long calorie deficit.
  - Show progress when body weight does not change but strength and waist measurement improve.
- The training logic follows evidence-based hypertrophy principles: volume landmarks (MV, MEV, MAV, MRV), mesocycles with deloads, RIR progression, and autoregulation from session feedback.
- The nutrition logic follows a priority order: calorie balance, then macronutrients, then timing, then food composition, then supplements.

## 3. Phases

The project has three phases. Each phase starts only when the previous phase is complete.

| Phase | Name | Output |
|---|---|---|
| 1 | Market study | `docs/research/`, with a go / pivot / no-go decision |
| 2 | Tools and workflow | `docs/adr/` and `docs/ai-workflow.md` |
| 3 | Implementation | The app, built ticket by ticket with the AI workflow |

## 4. Project requirements

These requirements use EARS. Refer to the [style guide](style-guide.md).

| ID | Requirement |
|---|---|
| PRJ-001 | The project shall keep all project documents in this repository. |
| PRJ-002 | The project shall record each decision in the [decisions folder](decisions/README.md) or in an ADR. |
| PRJ-003 | The project shall write code, documents, requirements, ADRs and pull requests in English. |
| PRJ-004 | The project shall write the learning journal in Spanish and in English. |
| PRJ-005 | The project shall write requirements in EARS and documents in STE, as the [style guide](style-guide.md) defines. |
| PRJ-006 | When the owner describes a feature, the owner shall describe it in Spanish. |
| PRJ-007 | When a feature description has gaps, the assistant shall follow the [elicitation process](process/elicitation.md). |
| PRJ-008 | The project shall not use third-party brand names (for example, other fitness apps or training companies) in the app name, the user interface or the marketing text. |
| PRJ-009 | The project shall not contain code, data or time from the owner's employer. |
| PRJ-010 | The project shall not contain secrets (API keys, tokens, passwords). |
| PRJ-011 | If Phase 1 finds that the product is not viable as a business, then the project shall continue for goals G1 and G2. |
| PRJ-012 | When a work session ends, the project shall have one learning journal entry for that session. |
| PRJ-013 | The assistant shall write the factual part of each journal entry: the session goal, what the AI did well, where the AI failed, how the failure was found, and what changes. |
| PRJ-014 | The owner shall write the reflection part of each journal entry in Spanish. |
| PRJ-015 | When a journal entry changes, the assistant shall update the Spanish version and the English version. |
| PRJ-016 | The GitHub repository shall be public from the first push. |
| PRJ-017 | The project shall write commit messages in the Contextual Commits format, as the [style guide](style-guide.md#4-commit-messages--contextual-commits) defines. |
| PRJ-018 | When the owner gives a reflection, the assistant shall change only its tone to formal, as [D-015](decisions/D-015-reflection-tone.md) defines. |
| PRJ-019 | When the assistant makes a reflection formal, the assistant shall not add ideas. |
| PRJ-020 | The assistant shall not commit a reflection until the owner approves the Spanish text and the English text. |
| PRJ-021 | The assistant shall act as the owner's personal tutor, as [D-020](decisions/D-020-tutor-role.md) defines. |

## 5. Proposals not yet decided

These items came from the first planning session. They are **not** decisions. Each item needs a decision with the elicitation process before the project uses it.

| ID | Proposal | Decide in |
|---|---|---|
| P-001 | ~~Make the GitHub repository public from the first commit.~~ **Decided:** [D-012](decisions/D-012-public-repository.md), PRJ-016. | — |
| P-002 | ~~Keep a learning journal entry for each work session in `docs/journal/`.~~ **Decided:** [D-009](decisions/D-009-learning-journal-and-frequency.md) to [D-011](decisions/D-011-journal-file-structure.md), PRJ-012 to PRJ-015. | — |
| P-003 | Record metrics for each ticket (time to merge, rework count, error type) in `docs/metrics.md`. | Phase 2 |
| P-004 | Use Expo (React Native) and TypeScript for the app. | Phase 2 |
| P-005 | Use a local-first architecture (data on the device, backend later). | Phase 2 |
| P-006 | Keep domain logic in a pure TypeScript module, separate from the UI. | Phase 2 |
| P-007 | Add Claude Code parts (hooks, subagents, skills) only when a real problem needs them. | Phase 2 |
| P-008 | Add AI features in the product (for example, meal logging in natural language). | Phase 1 result |
| P-009 | Write a team playbook at the end: how to apply this workflow to a team of 8. | Phase 3 |

## 6. Proposed implementation roadmap

This roadmap is a proposal for Phase 3. Phase 2 will review it. Each milestone teaches one AI technique and gives one piece of evidence.

| # | Product milestone | AI technique to learn | Evidence |
|---|---|---|---|
| 1 | Repository skeleton, README, basic CI | Minimal `CLAUDE.md`, guided session | Clean repository with passing CI |
| 2 | Domain document and first ADRs | AI-assisted research with human validation | Clear specification with examples |
| 3 | Training progression engine (pure logic) | Plan mode, TDD with AI, test hooks | First full pull request with plan and tests |
| 4 | Session logging on the phone | UI work with AI and its limits | Demo on the owner's phone |
| 5 | Post-session autoregulation | First subagent (domain reviewer) | Automated domain review |
| 6 | Body weight and trend | First skill (`/implement-ticket`) | Repeatable, documented workflow |
| 7 | Calories and protein | AI pull-request review in GitHub Actions | AI review on each pull request |
| 8 | Recomposition dashboard | Parallel sessions with worktrees | Parallel features without conflicts |
| 9 | AI feature in the product | Claude API and a proxy backend | Product AI feature |
| 10 | TestFlight and Google Play internal test | AI-assisted build and release | Installable app and demo video |

## 7. Owner context

- The owner is an engineering manager. The owner's team has 8 people: 3 frontend engineers, 3 backend engineers, 1 tech lead and 1 QA engineer.
- The team wants a workflow where AI does most of the development work, mainly with Claude and its tools. This project is the owner's personal test of that workflow, outside the employer (PRJ-009).
- The owner has a technical background but is new to AI-driven workflows. The assistant guides each step (PRC process).
- The owner is in body recomposition and is the first user of the app. The owner is the domain expert who validates the training and nutrition rules.
- The final output for the team is the team playbook (P-009).

## 8. Phase 1 plan (proposed)

This plan came from the first planning session. Each step uses the elicitation process.

| Step | Content | Who |
|---|---|---|
| 1 | **Decision criteria.** Define the go / pivot / no-go criteria before the research starts. | Owner, with assistant options |
| 2 | **Problem and user.** Who does body recomposition, what frustrates them, how they solve it today. | Assistant researches, owner validates |
| 3 | **Competition.** A feature matrix of training trackers, nutrition trackers and combined apps: features, price, platforms, link between training and nutrition. | Assistant researches, owner validates |
| 4 | **User voice.** Analysis of app store reviews and community discussions: complaints and missing features. | Assistant researches, owner validates |
| 5 | **Market size and business model.** A rough and honest estimate. | Assistant researches, owner validates |
| 6 | **Risks.** Food database cost and quality, trademarks, health claims, health data privacy, maintenance effort. | Assistant researches, owner validates |
| 7 | **Name check.** Validate the provisional name (D-003): trademarks, app stores, fit in English and Spanish. | Assistant researches, owner decides |
| 8 | **Validation with real people.** A short survey or 5 to 10 conversations. | Owner runs it, assistant prepares and analyzes |
| 9 | **Decision.** A one-page document: go / pivot / no-go as a product (PRJ-011 applies). | Owner |

Rules for the research:

- Each fact has a source link. If a fact has no source, mark it as "unverified" (PRC-017).
- The research documents can name competitor products. The app name, the user interface and the marketing text cannot (PRJ-008).

Early hypotheses from the planning session (to test, not facts):

- The market for training trackers and nutrition trackers is crowded. A general combined app has a low chance.
- The best opportunity is the **link between training and nutrition data**, for a niche: body recomposition.
- Body recomposition is badly served today: body weight stays flat, so users think they do not make progress.
- The food database is the most expensive part and the least different. Do not start with it.

## 9. Portfolio strategy (proposed)

Goal G2 needs visible evidence. The main message: **the product gets attention; the visible process, the recorded judgment and the measured data convince.**

| Area | Action |
|---|---|
| Visible process | Keep all AI configuration in the repository (`CLAUDE.md`, subagents, skills, hooks) and explain the workflow in `docs/ai-workflow.md`. |
| Traceability | Use issues with acceptance criteria, pull requests with the approved plan, AI review and human review, and CI with tests. Link each requirement to its tests and pull request. |
| Judgment | Record decisions (`docs/decisions/`), AI errors and how they were found (journal), and how `CLAUDE.md` changes. |
| Metrics | Record metrics for each ticket (P-003). Publish a report at the end. |
| AI in the product | Add a product AI feature through a proxy backend. Never put an API key in the mobile app (P-008). |
| Shipping | Publish to TestFlight and Google Play internal test, or at least a 60 to 90 second demo video in the README. |
| Communication | Write short posts for each milestone (LinkedIn or a blog), in English and Spanish. End with the team playbook (P-009). |

Avoid:

- A generic README written by AI. The owner writes the story.
- Secrets in the repository (PRJ-010).
- Third-party brand names (PRJ-008).
- Exaggeration. Say "the AI wrote most of the code and the owner reviewed all of it", not "the AI did everything".
- Employer code, data or time (PRJ-009).

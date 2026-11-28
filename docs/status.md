# Project Status

The assistant reads this file at the start of each session and updates it at the end of each session ([D-016](decisions/D-016-project-status-file.md)).

| Field | Value |
|---|---|
| Last update | 2026-11-28 |
| Phase | Before Phase 1 — setup complete and published |
| Repository | [github.com/escarchaonai/best-u](https://github.com/escarchaonai/best-u) (public, D-018) |
| Last journal entry | [2026-11-28-01 Project setup](journal/en/2026-11-28-01-project-setup.md) |
| Last decision | [D-019](decisions/D-019-commit-author-identity.md) |

## In progress

Nothing in progress. All changes are committed and on GitHub.

## Next steps

1. **First task of the next session — tutor role (goal G1).** At the end of the first session, the owner said: "I did not learn anything. You did not explain anything." The owner wants the assistant to also act as a personal tutor, so that the owner understands the workflow, why each decision exists, how to measure the productivity gain of AI, and how to apply it to the team. Use the elicitation process to define how the tutor role works. Do this before Phase 1.
2. Verify "Keep my email addresses private" (D-019). The owner turned on both settings. The assistant needs the `user:email` scope (`gh auth refresh -h github.com -s user:email`) to verify the first one. The second one is not visible in the API.
3. Start Phase 1: the owner defines the decision criteria for the market study, before the research starts. Refer to [charter section 8](project-charter.md#8-phase-1-plan-proposed).

## Open questions

| Question | Decide in |
|---|---|
| How does the tutor role work? | Next session, before Phase 1 |
| How do we measure the productivity gain of AI? (P-003) | Tutor role and Phase 2 |
| Line endings: add `.gitattributes`? | Phase 2 |
| Do ADRs use `docs/decisions/` or `docs/adr/`? (D-014) | Phase 2 |
| Final app name (D-003) | Phase 1 |
| Open proposals P-003 to P-009 | Refer to [charter section 5](project-charter.md#5-proposals-not-yet-decided) |

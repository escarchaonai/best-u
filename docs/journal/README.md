# Learning Journal

This journal records what the owner learns about AI-driven development, one entry for each work session.

- English entries: [`en/`](en/)
- Spanish entries (Entradas en español): [`es/`](es/)

## Rules

| Rule | Source |
|---|---|
| Write one entry for each work session. | PRJ-012 |
| The assistant writes the factual part (sections 1 to 4). | PRJ-013 |
| The owner writes the reflection (section 5) in Spanish. The assistant translates it to English. The owner reviews the translation. | PRJ-014, D-002 |
| The owner can write the reflection in an informal tone. The assistant changes only the tone to formal: it keeps the ideas, opinions, examples and order, and it does not add ideas. The owner approves both versions before the commit. | PRJ-018 to PRJ-020, D-015 |
| Keep the same file name in `en/` and `es/`. When an entry changes, update both versions. | PRJ-015, D-011 |
| Keep each section short: 1 to 5 bullet points. | D-009 |

The journal does not use STE. Write in a natural voice.

## File name

```
YYYY-MM-DD-NN-short-title.md
```

`NN` is the session number on that day (`01`, `02`, ...). Example: `2026-11-28-01-project-setup.md`.

## Template (English)

```markdown
# YYYY-MM-DD — <Session title>

**Phase:** <1 / 2 / 3> · **Related:** <decision IDs, requirement IDs, PRs>

## 1. Session goal

## 2. What the AI did well

## 3. Where the AI failed and how it was found

## 4. What changes

## 5. Reflection (owner)
<Written by the owner in Spanish, translated by the assistant.>
```

## Plantilla (español)

```markdown
# AAAA-MM-DD — <Título de la sesión>

**Fase:** <1 / 2 / 3> · **Relacionado:** <IDs de decisiones, requisitos, PRs>

## 1. Objetivo de la sesión

## 2. Qué hizo bien la IA

## 3. Dónde falló la IA y cómo se detectó

## 4. Qué cambia

## 5. Reflexión (owner)
<Escrita por el owner.>
```

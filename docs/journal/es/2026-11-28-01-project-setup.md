# 2026-11-28 — Puesta en marcha del proyecto

**Fase:** Antes de la fase 1 · **Relacionado:** D-001 a D-019, PRJ-001 a PRJ-020, PRC-001 a PRC-017, AST-001 a AST-021

## 1. Objetivo de la sesión

- Entender cómo funciona un flujo de desarrollo en el que la IA hace el trabajo.
- Definir el proyecto: objetivos, concepto de producto, fases y reglas de trabajo.
- Dejarlo todo registrado en el repositorio para no repetirlo en futuras sesiones.

## 2. Qué hizo bien la IA

- Convirtió una conversación larga en un acta, una guía de estilo, un documento de proceso y un registro de decisiones.
- Dio opciones con ventajas y desventajas en cada decisión, y una recomendación.
- Comprobó el PC antes de recomendar opciones (OneDrive, VS Code, herramientas instaladas).
- Detectó una incoherencia: PRJ-004 exigía un diario antes de que se decidiera llevarlo (P-002).
- Investigó Contextual Commits antes de escribir las reglas de commits.

## 3. Dónde falló la IA y cómo se detectó

- **Empezó a trabajar antes de tiempo.** Cuando dije "móvil", la IA empezó a comprobar herramientas para montar el proyecto. Yo solo quería consejos y la paré. → Se añade AST-009: preguntar antes de empezar una tarea si hay dudas.
- **Se saltó su propia guía de estilo.** La primera versión de `CLAUDE.md` tenía las reglas como imperativos, no en EARS, aunque la guía lo exige. Lo detecté al revisar. → D-008: reglas en EARS con IDs `AST`.
- **Enlaces rotos a apartados.** El primer registro de decisiones usaba una sintaxis de enlaces que GitHub no admite. La IA lo detectó y lo corrigió.
- **Repitió el diff en el mensaje del commit.** El primer borrador del mensaje tenía 12 líneas que copiaban los archivos de decisiones del mismo commit. Eso incumplía la regla de commits del propio proyecto. Pregunté si hacía falta tanto detalle. → D-017: mensajes de commit mínimos que hacen referencia a los IDs.

- **Hizo el trabajo, pero no enseñó.** La IA generó documentos y decisiones, pero no explicó por qué existe cada paso ni cómo aplicarlo a un equipo. Al final de la sesión dije que no había aprendido nada. Esto incumple el objetivo G1. → Primera tarea de la próxima sesión: definir el rol de profesor de la IA.

## 4. Qué cambia

- Todas las decisiones siguen el proceso de preguntas: una cada vez, opciones investigadas y elijo yo.
- Las reglas de `CLAUDE.md` están en EARS y enlazan a su requisito de origen.
- Una entrada de diario por sesión: la IA escribe los hechos y yo la reflexión.
- Los commits usan Contextual Commits.
- Un archivo por decisión, con un índice (D-014). Vi que un único registro de decisiones crecería sin límite.
- Una sesión nueva puede continuar el proyecto: `docs/status.md` guarda el estado (D-016), y el acta guarda mi contexto, el plan de la fase 1 y la estrategia para recruiters. Pregunté si una sesión nueva tendría toda la información; la respuesta fue "todavía no".

## 5. Reflexión (owner)

Se ha generado muchísima documentación solo para estabilizar el comienzo del proyecto. Por un lado, me parece bien, porque todo queda documentado. Por otro, creo que al final del proyecto habrá una cantidad abrumadora de documentación que nadie va a leer. Como vengo del proceso de desarrollo «tradicional», estoy un poco asustado, porque tengo la impresión de que no controlo nada. Pero la idea es aprender de forma ordenada y práctica, así que sigo adelante.

# Auditoría de documentación del proyecto

> **Repositorio auditado:** `full-stack-adonisjs-s5-base-202606-sr-2`  
> **Fecha de auditoría:** 6 de julio de 2026  
> **Alcance:** copia local del starter kit

---

## Paso 4 — Formato del artefacto

**Formato elegido:** tabla en Markdown con columnas *tipo de documentación*, *estado*, *observación* y *ubicación*, seguida de secciones de cierre (Top 3) y exploración de formatos (Paso 7).

**Por qué este formato:** permite consultar el estado de cada tipo de un vistazo, localizar rápidamente dónde está (o no) cada pieza, y profundizar en las observaciones sin perder estructura. Es exportable, versionable en git y suficiente para alimentar la discusión del directo.

---

## Paso 5 — Auditoría por tipo de documentación

| Tipo de documentación | Estado | Observación | Ubicación |
|---|---|---|---|
| **README de proyecto** | Parcial o pobre | Cubre requisitos (Node 24+, npm), instalación de `backend/` y `frontend/`, copia de `.env.example`, generación de `APP_KEY`, migraciones y arranque en dev. Incluye tabla de endpoints y flujo OpenSpec. Pero en un clone limpio el arranque falla: la BD SQLite apunta a `backend/tmp/db.sqlite3` (`config/database.ts`) y esa carpeta no existe en el repo (está en `.gitignore`); el README no indica crearla antes de `migration:run`. Tampoco documenta `npm run build` ni tests en la raíz. | [`README.md`](../README.md), [`backend/config/database.ts`](../backend/config/database.ts) |
| **Descripción de arquitectura general** | Inexistente | No hay documento que explique la organización del monorepo, la relación backend↔frontend, el flujo de auth ni los límites de cada capa. El árbol del README y `backend/README.md` describen carpetas, no arquitectura. `docs/README.md` indica explícitamente que ADRs y diagramas se añaden en sesiones posteriores. El PRD (`docs/PRD.md`) describe el producto FlowSync, no la arquitectura técnica del starter. | (pendiente según [`docs/README.md`](README.md)) |
| **Documentación de la API / endpoints** | Parcial o pobre | Existe una tabla resumen en el README (método, ruta, auth, descripción breve) y specs OpenSpec con escenarios Given/When/Then para auth y users. Falta contrato formal (OpenAPI/Swagger), esquemas de request/response, códigos de error documentados de forma centralizada y ejemplos curl/Postman. Para integrarse sin leer código hay que combinar README + specs + controllers. | [`README.md`](../README.md) (tabla L45–57), [`openspec/specs/authentication/spec.md`](../openspec/specs/authentication/spec.md), [`openspec/specs/users/spec.md`](../openspec/specs/users/spec.md) |
| **Docstrings y comentarios significativos (TSDoc/JSDoc)** | Parcial o pobre | Los controllers del backend tienen bloques `/** … */` con ruta HTTP y una línea de propósito (`health_controller`, `users_controller`, `access_tokens_controller`, etc.). No hay `@param`, `@returns` ni tipado documentado. `UserTransformer` sí tiene comentario de intención útil. El modelo `User` y el frontend (`frontend/src/`) no tienen documentación inline. Comentarios de middleware son genéricos (plantilla AdonisJS). | `backend/app/controllers/`, `backend/app/transformers/user_transformer.ts` |
| **Decisiones técnicas registradas (ADRs)** | Inexistente | No hay carpeta `docs/adr/` ni registros de decisiones arquitectónicas. `docs/README.md` declara que los ADRs llegarán más adelante. Decisiones implícitas (access tokens vs sesión, SQLite, transformers, VineJS) no están justificadas ni con alternativas descartadas. | — |
| **Guía operacional** | Inexistente | No hay instrucciones de despliegue (staging/producción), runbooks ni guía de incidencias típicas. Ni siquiera documenta fallos de arranque en dev: p. ej. la ausencia de `backend/tmp` al migrar (error al crear `db.sqlite3` en clone fresco). Solo comandos de desarrollo en README y `CLAUDE.md`. | — |
| **Convenciones de código del proyecto** | Parcial o pobre | `CLAUDE.md` documenta stack, comandos y convenciones del backend (controllers, validators, transformers, rutas `/api/v1`, subpath imports, anti-patrones). `backend/README.md` repite estructura y convenciones. No existe `AGENTS.md` (el propio `CLAUDE.md` indica que se formalizará en S3). No hay convenciones del frontend (estructura de componentes, hooks, estilos). | [`CLAUDE.md`](../CLAUDE.md), [`backend/README.md`](../backend/README.md) |
| **Especificación OpenSpec y trazabilidad con el código** | Parcial o pobre | Specs de `authentication` y `users` están alineadas con lo implementado en auth, listado y detalle de usuarios. Divergencia detectada: `openspec/specs/users/spec.md` documenta `GET /api/v1/users/active` como implementado, pero no hay ruta en `backend/start/routes.ts` ni método `active` en `users_controller.ts` (solo un comentario de nota para formador). El README reconoce que ese endpoint se implementa en vivo en S3. Otra laguna: `GET /api/v1/health` existe en código y README pero no tiene spec en `openspec/specs/`. No hay carpeta `openspec/changes/` con cambios archivados. | [`openspec/specs/`](../openspec/specs/), [`backend/start/routes.ts`](../backend/start/routes.ts) |

### Tipos adicionales detectados

| Tipo adicional | Estado | Observación | Ubicación |
|---|---|---|---|
| **PRD de producto (FlowSync)** | Parcial o pobre | PRD v1.0 completo y bien estructurado (visión, requisitos, NFR, riesgos), pero describe el **producto objetivo FlowSync** (tareas + Google Calendar), no el estado actual del starter (solo auth + users). Útil como norte de producto; no sustituye arquitectura ni API docs del repo actual. | [`docs/PRD.md`](PRD.md) |
| **README del backend** | Parcial o pobre | Complementa el README raíz con scripts, estructura de carpetas y convenciones. No duplica el arranque paso a paso (asume el README raíz) y tampoco menciona la necesidad de `backend/tmp` para SQLite. | [`backend/README.md`](../backend/README.md) |
| **README del frontend** | Inexistente | No existe `frontend/README.md`. El arranque del frontend solo está en el README raíz (install, `.env`, `npm run dev`); no hay documentación local de scripts (`build`, `preview`), estructura de `src/`, routing, convenciones de componentes ni variables de entorno (`VITE_API_URL`). Contrasta con `backend/README.md`, que sí documenta su app por separado. | — |
| **Notas internas para formador** | Completa *(no aplica al alumno)* | Documenta la divergencia intencional spec↔código (`users/active`) y trampas del PRD. Material de mentoría, no documentación de producto para el equipo. | [`docs/NOTAS-FORMADOR.md`](NOTAS-FORMADOR.md) |

---

## Paso 6 — Top 3 carencias y fortalezas

### Top 3 carencias que más duelen

1. **README de onboarding incompleto: falta `backend/tmp`.** Tras un clone limpio, `npm run migration:run` falla porque SQLite escribe en `backend/tmp/db.sqlite3` y esa carpeta no está en el repo ni se documenta cómo crearla. El README da la impresión de arranque sin fricción, pero en la práctica obliga a adivinar o depurar.

2. **Divergencia OpenSpec ↔ código en `GET /api/v1/users/active`.** La spec afirma que el endpoint existe y describe escenarios; el código no lo expone. Esto erosiona la confianza en OpenSpec como fuente de verdad y es exactamente el tipo de inconsistencia que un integrador o un agente de IA no detectaría sin contrastar con `routes.ts`.

3. **Ausencia de documentación de arquitectura y ADRs.** No hay diagrama C4, ni vista de contenedores (backend, frontend, SQLite, auth), ni registro de por qué se eligió access tokens, SQLite o el patrón transformer. Un desarrollador nuevo no entiende cómo encaja el sistema aunque supiera levantarlo.

### Top 3 cosas que ya están bien

1. **Estructura del README raíz clara y accionable.** Pasos numerados de backend y frontend, requisitos de Node/npm, `.env`, `generate:key` y tabla de endpoints en un solo sitio. La base de onboarding es buena; solo le falta cerrar huecos como `backend/tmp`.

2. **OpenSpec con escenarios detallados para auth y users (lo implementado).** Los requirements con formato Given/When/Then en `authentication` y `users` (excepto `active`) describen comportamiento, códigos HTTP y reglas de negocio mejor que comentarios sueltos en controllers.

3. **`CLAUDE.md` + convenciones del backend.** Memoria clara para humanos y copilotos: dónde va la lógica, cómo validar, cómo serializar y qué no hacer. Reduce deriva en un repo pensado para trabajo con IA.

---

## Paso 7 — Exploración rápida de tres formatos

| Formato | Qué aporta a primera vista que no aportan notas sueltas en Markdown |
|---|---|
| **Diagrama C4** | Jerarquía visual explícita (sistema → contenedores → componentes) que muestra de un golpe quién habla con quién, sin recorrer párrafos de texto. |
| **ADR (Architecture Decision Record)** | Plantilla fija (contexto, decisión, consecuencias) que obliga a registrar por qué se eligió una opción y qué alternativas se descartaron, no solo qué hace el código hoy. |
| **Especificación OpenAPI** | Contrato ejecutable y navegable (schemas, tipos, códigos de respuesta) que herramientas y clientes pueden consumir automáticamente, no interpretar a mano. |

---

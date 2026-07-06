# Retrospectiva del backlog — Parte A (post S4)

Revisión de mi entrega (`output.md`) contrastada con el backlog del mentor (`backlog-flowsync.md`) y el PRD de FlowSync, después de la sesión en directo.

---

## ¿Siguen teniendo sentido las historias tal como las generaste?

En líneas generales, sí. Las 13 historias cubren los cinco bloques del PRD (auth, CRUD, organización, exportación y sync con Google Calendar) y no metí nada que esté en la lista explícita de *out of scope*: sin equipos, sin otras plataformas de calendario, sin push, sin app nativa, sin etiquetas/proyectos/subtareas.

Lo que sí veo diferente es el tamaño de algunas, no el contenido. La IA agrupó bien por épicas y el lenguaje de las stories es coherente con el PRD. Pero varias historias mezclan varios comportamientos que en un backlog de sprint conviene separar.

El caso más claro es la US12 (sync con Google Calendar): en una sola historia metí conectar OAuth, crear eventos, actualizarlos al editar fecha, eliminarlos al completar/borrar y el manejo de errores con reintento. Todo eso está en el PRD, pero una sola story es demasiado grande para estimar, testear y cerrar.

Tampoco es que la IA “inventó” features fuera del MVP. Lo único que podría parecer extra es la pantalla de bienvenida en el registro pero en realidad está en el PRD (sección 3.1). Y la US3 (cerrar sesión) también está en el PRD; el backlog del mentor no la tiene como story independiente, aunque implícitamente hace falta.

En resumen: el alcance sigue ceñido al MVP. El problema no es scope fantasma, sino granularidad: algunas historias son mini-épicas disfrazadas.

---

## ¿Hay historias cuyos criterios de aceptación ahora ves incompletos o poco verificables?

Sí, varias. Algunas ya las había mencionado en `poke-holes.md`; otras aparecieron al comparar con el backlog del mentor.

**User Story 1 (registro)**  
Faltan criterios que el PRD sí exige como requerimientos no funcionales: email con formato inválido, campos vacíos, mensaje genérico ante error de servidor. El poke-holes lo detectó; los AC siguen centrados en el happy path y en contraseña corta.

**User Story 2 (login)**  
No dice que el error ante credenciales incorrectas debe ser genérico (sin revelar si falló el email o la contraseña). Es un detalle de seguridad verificable que el mentor sí dejó explícito.

**User Story 5 (listado)**  
Mezcla tres cosas con AC distintos: ver todas las tareas, ordenar por relevancia para “hoy” y mostrar estado vacío. El criterio de ordenación (“más relevantes para hoy”) es poco verificable tal como está: no define qué pasa con tareas vencidas, sin fecha o archivadas. El mentor lo separó en US-O2 y dejó una nota de refinamiento.

Tampoco incluí el requisito no funcional de rendimiento (< 1 segundo con hasta 200 tareas), que el mentor ancló en la story de listado.

**User Story 7 (borrar)**  
No pide confirmación antes de borrar ni cubre el 403 si alguien intenta borrar tarea ajena vía API. El efecto en Calendar dice “elimina o marca según corresponda”, frase que no se puede testear hasta que producto cierre la decisión.

**User Story 10 (exportar CSV)**  
Faltan casos concretos: usuario sin tareas (CSV con cabeceras vacías), caracteres especiales escapados correctamente, comportamiento en Excel/Sheets. Sin eso, “obtengo un archivo descargable” es demasiado vago.

**User Story 12 (sync Calendar)**  
Demasiados AC en una sola story, varios con “según corresponda” o “reintenta más tarde” sin definir umbral ni observable (logs, cola, número de reintentos). El PRD pide observabilidad en sync; mis AC no lo mencionan.

---

## ¿Hay historias que han cambiado de naturaleza desde entonces?

Sí, sobre todo por dependencias y por entender mejor el dominio tras el directo.

**User Story 5** hoy la vería como tres historias: listado básico, ordenación por defecto y empty state. En su momento parecía natural agruparlas porque todas ocurren en la pantalla principal, pero tienen distinta complejidad (la ordenación en SQL/Lucid no es trivial) y distinto criterio de “hecho”.

**User Story 12** cambió de naturaleza claramente: ya no la veo como feature, sino como contenedor que debería explotarse en al menos cuatro partes (OAuth (US-S1), crear eventos (US-S2), actualizar/eliminar eventos (US-S3) y desconectar (US-S4)). Además, los AC de crear/editar/borrar tareas (US 4, 6, 7, 8) tienen efectos colaterales en Calendar que en mi backlog quedaron repartidos entre varias stories; en el del mentor esos AC remiten a la Epic 5, lo cual hace más visible la dependencia.

**Epic de sincronización** en general: al releer la nota del PRD sobre sync inversa (Calendar → FlowSync), entiendo que antes de comprometer nada de la Epic 5 hace falta un spike (US-S5 del mentor). Mi backlog asumió que “FlowSync → Calendar” era implementable sin fase de investigación previa. Eso cambia la naturaleza de la epic de “features a construir” a “riesgo a despejar primero”.

**User Story 1** con la pantalla de bienvenida: sigue siendo registro, pero ahora veo que el onboarding tiene decisiones propias (¿se muestra una sola vez?, ¿qué pasa al refrescar?) que competen con una story de UX separada o con AC más detallados, algo que el poke-holes ya insinuaba.

---

## ¿Hay historias nuevas que no aparecieron cuando lo generaste y que ahora sí deberían estar?

**US-S5 — Spike de sincronización inversa**  
Es la omisión más importante. El PRD lo dice explícitamente: validar viabilidad de Calendar → FlowSync antes de comprometerlo. No es código de producto, pero sí es trabajo del backlog del MVP. Sin esta story, el equipo podría subestimar la epic de sync.

**US-O2 — Ordenación por relevancia** (y **US-O3 — Empty state** como story propia)  
Están embebidas en mi US5. Separarlas haría visible un hueco de refinamiento que hoy está escondido detrás de un AC vago.

**Criterios de requerimientos no funcionales como stories o AC explícitos**  
No haría una story solo para “cargar en < 1 segundo”, pero sí lo añadiría al listado. Lo mismo con logging de operaciones de sync: el PRD lo pide en la sección 4 y mi US12 no lo refleja.

**Logout como story de primer nivel**  
Yo la tengo (US3); el mentor no. La mantendría: el PRD lo lista y es verificable de forma independiente del login.

No veo necesidad de historias nuevas fuera del PRD. Lo que falta es descomponer y añadir el spike, no inventar scope.

---

## Al contrastar con el backlog del mentor: ¿qué priorizaste distinto? ¿Quién acertó y por qué?

| Aspecto | Yo | Mentor | Lectura |
|--------|-----|--------|---------|
| **Cantidad de stories** | 13, más grandes | 16, más chicas | El mentor priorizó estimación y testeo; yo prioricé legibilidad y el rango 8–12 del ejercicio. |
| **Epic de sync** | Una story grande (US12) + OAuth y disconnect separados | Epic bloqueado, needs-splitting, spike US-S5 primero | **Acertó el mentor** en gestión de riesgo: sync es el mayor riesgo del PRD y merece spike antes de comprometer sprint. |
| **Listado / UX** | Todo en US5 | US-T2 + US-O2 + US-O3 | Acertó el mentor en separar ordenación y empty state; yo gané simplicidad pero perdí claridad en refinamiento. |
| **Logout** | Story propia (US3) | No aparece | Acerté yo respecto al PRD; el mentor probablemente lo absorbió en auth sin nombrarlo. |
| **Bienvenida post-registro** | AC dentro de US1 | Implícito en US-A1 (redirige a bienvenida) | Empate; ambos alineados al PRD. |
| **Detalle de AC** | Happy path + algunos edge cases | Más edge cases (email inválido, 401/403, CSV escapado, confirmación de borrado) | Acertó el mentor en verificabilidad; yo confié demasiado en “el desarrollador ya lo sabe”, justo lo que poke-holes critica. |
| **Orden de implementación** | Implícito por orden de épicas | Sprints sugeridos + Epic 5 bloqueado hasta spike | Acertó el mentor para un equipo real; mi backlog es buen inventario pero peor plan de ejecución. |

En conclusión: el mentor acertó más en backlog “operativo” (riesgo, splitting, AC testeables, orden de sprints). Yo acerté en no perder logout y en no incrementar el número de stories sin necesidad en auth y export. La lección no es que uno tenga razón y el otro no, sino que el mismo PRD genera backlogs distintos según priorices leer bien el documento versus poder ejecutar en sprint, y para un MVP con sync de Google, lo segundo pesa más.

---

## Paso 3 — Ajustes concretos

### Ajuste 1: Partir la User Story 12 en cuatro historias de sync + un spike previo

**Motivo:** Tras el directo y al leer el backlog del mentor, queda claro que mezclé OAuth, creación de eventos, actualización/borrado y resiliencia ante errores en una sola story. Eso impide estimar, bloquea dependencias con el CRUD y oculta el riesgo técnico. El PRD ya avisa de un spike para sync inversa; sin US-S5 el equipo podría comprometer scope de Calendar sin datos.

### Ajuste 2: Separar de la User Story 5 el listado, la ordenación y el empty state

**Motivo:** El criterio “más relevantes para hoy” necesita refinamiento con producto (vencidas vs hoy vs futuras vs sin fecha). Al estar todo junto, parecía un detalle menor y en realidad es lógica de negocio con complejidad en backend. Separarlo habría forzado el debate antes de implementar.

### Ajuste 3: Endurecer AC de auth y export con los huecos que ya detectó poke-holes

**Motivo:** En S4 hice poke-holes solo sobre US1 y vi los gaps (email inválido, doble envío, errores 5xx), pero no los trasladé al backlog. El mentor sí los puso como AC verificables. Un plan vivo debería incorporar lo que ya descubriste en crítica, no dejarlo en un archivo aparte. De todas maneras, fue a intencional no hacerlo ya que el enunciado del pre-s4 lo pedía explícitamente.

### Ajuste 4: Añadir a las stories de tareas los efectos en Calendar por referencia explícita a la Epic 5

**Motivo:** Hoy tengo AC de Calendar repartidos en borrar (US7), cambiar estado (US8) y sync (US12). El mentor enlaza “si Google conectado → ver Epic 5” desde US-T1/T3/T4/T5. Ese patrón hace visible que el CRUD simple no es independiente del sync y evita sorpresas al integrar.

---

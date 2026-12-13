# AGENTS.md

Guía para cualquier agente de IA (y persona) que trabaje en este repositorio. Es la fuente única: los archivos específicos de cada agente (por ejemplo `CLAUDE.md`) solo la importan.

## Proyecto

Takify es una aplicación web de música con licencia libre: búsqueda, reproductor, playlists, búsqueda en lenguaje natural y recomendaciones con IA. Monorepo con Angular, un BFF en Spring Boot, PostgreSQL con pgvector y Terraform en Azure.

**Estado:** diseño terminado; en curso el M0 · Fundaciones. Todavía no hay código: los comandos de build y test se agregan aquí cuando existan.

## Documentación (fuente de verdad)

| Documento | Define |
| --- | --- |
| `docs/prd.md` | **Qué** y **por qué**: requisitos (RF-xx), criterios de aceptación, milestones y gates |
| `docs/design-doc.md` | **Cómo**: arquitectura, modelo de datos, API, seguridad, IA, CI/CD e infraestructura |
| `docs/adr/` | Decisiones de arquitectura, con su contexto y alternativas |
| Issues y milestones de GitHub | Backlog y avance |

- Antes de implementar algo, leer el RF del PRD y la sección del Design Doc correspondientes.
- Si algo no está definido en los documentos, preguntar en vez de asumir.
- Antes de proponer un cambio en un documento, comprobar si otro documento ya lo define o lo contradice.
- Si un cambio afecta a varios documentos (PRD, Design Doc, ADRs, README), mantenerlos alineados en el mismo cambio.

## ADRs

- Un ADR **Aceptado** no se edita: si la decisión cambia, se escribe uno nuevo que lo reemplaza.
- Los ADR **Propuesto** o **En evaluación** sí se pueden editar.
- La tabla de ADRs del Design Doc (§14) debe reflejar el estado real de cada archivo.
- Nuevos ADRs con la plantilla del Design Doc §14, en `docs/adr/NNNN-titulo-en-imperativo.md`.

## Convenciones

- La documentación se escribe en **español**, con un párrafo por línea (sin cortes manuales de línea).
- Los identificadores de código, tablas y endpoints van en inglés (`track_reference`, `/play-events`).
- Al cambiar un documento, actualizar su versión y fecha en la cabecera.
- El README es la portada del proyecto: no duplicar en él detalles del PRD (por ejemplo, estimaciones de tiempo).

## Flujo de trabajo

- **Una issue, una rama, un PR.** La rama se nombra `<tipo>/<issue>-<descripcion>` (por ejemplo, `feat/5-walking-skeleton`). El PR incluye `Closes #N` y cita los RF o secciones del Design Doc que implementa.
- **Un agente por rama.** Para trabajar en paralelo, usar ramas distintas (o `git worktree`) sobre issues distintas.
- **El CI decide.** Un trabajo no está terminado si el CI no está en verde (tests, Spring Modulith, Quality Gate de SonarQube, budgets de Angular). No se desactivan ni se saltan checks para que pase.
- **Revisión humana.** Ningún agente mergea. El autor revisa y mergea cada PR.
- **Planificar antes de programar** en issues grandes: proponer un plan y esperar aprobación.
- **Trazabilidad:** los commits hechos por un agente lo indican con un trailer `Co-Authored-By`.
- **Secretos:** no leer, mostrar ni commitear `.env` ni credenciales. Los valores de ejemplo van en `.env.example`.
- Los commits, pushes y la creación de repos los hace el autor, salvo que pida otra cosa.
- Si se pide analizar o revisar, se responde con recomendaciones sin aplicar cambios; se aplican cuando se confirman.
- Si un agente repite un error, se agrega aquí la regla que lo evita.

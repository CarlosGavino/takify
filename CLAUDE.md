# CLAUDE.md

Guía para trabajar en este repositorio.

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

## Forma de trabajo

- Los commits, pushes y la creación de repos los hace el autor, salvo que pida otra cosa.
- Si se pide analizar o revisar, se responde con recomendaciones sin aplicar cambios; se aplican cuando se confirman.

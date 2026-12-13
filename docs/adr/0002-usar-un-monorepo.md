# ADR-0002: Usar un monorepo para frontend, backend, infraestructura y documentación

- Estado: Aceptado
- Fecha: 2026-12-09

## Contexto

Takify tiene un frontend en Angular, un backend en Spring Boot, infraestructura en Terraform y documentación técnica. Lo desarrolla una sola persona, y muchos cambios afectan a varias partes a la vez: por ejemplo, un endpoint nuevo implica cambios en el contrato, el backend y el frontend.

## Decisión

Usar un **único repositorio** con las carpetas `frontend/`, `backend/`, `infrastructure/` y `docs/`. Cada aplicación conserva su propio build, sus tests y su pipeline de despliegue.

## Alternativas consideradas

- **Un repositorio por aplicación (polyrepo)**
  - Pros: permisos y pipelines totalmente aislados; historiales separados.
  - Contras: los cambios que cruzan frontend y backend se reparten en varios PR; la documentación queda lejos del código; más mantenimiento para una sola persona.

## Consecuencias

- Un solo PR puede cambiar el contrato, el backend y el frontend de forma atómica.
- La documentación (PRD, Design Doc, ADRs) se versiona junto al código (*Docs as Code*).
- Los pipelines de GitHub Actions deben filtrar por rutas (`paths`) para no construir y desplegar todo en cada cambio.
- Hay un único `.gitignore`, `.gitattributes` y `.editorconfig` en la raíz que deben cubrir Java y Angular.

# Takify

*Music meets intelligence.*

**Intelligent Music Platform**

Takify es una plataforma musical orientada al descubrimiento de música, la gestión de playlists y las recomendaciones personalizadas mediante inteligencia artificial.

Su nombre combina **Taki**, del quechua, que significa canto o canción, con el sufijo inglés **-ify**, integrando identidad andina, innovación tecnológica y música.

El proyecto busca construir una solución full-stack moderna, aplicando buenas prácticas de arquitectura de software, desarrollo, seguridad, DevOps, Cloud Computing e ingeniería de inteligencia artificial.

## Estado del proyecto

🚧 En desarrollo — Fase de diseño e implementación inicial.

## Objetivos

- Construir una plataforma musical extensible y mantenible.
- Aplicar buenas prácticas de ingeniería y arquitectura de software.
- Integrar proveedores externos de contenido musical.
- Implementar un motor de recomendaciones basado en inteligencia artificial.
- Automatizar los procesos de integración y despliegue continuo.
- Utilizar servicios cloud e infraestructura como código.

## Funcionalidades

- Autenticación y gestión de usuarios.
- Exploración de catálogos musicales externos.
- Búsqueda de canciones, artistas y álbumes.
- Creación y gestión de playlists.
- Gestión de canciones favoritas.
- Historial y estadísticas de reproducción.
- Recomendaciones musicales personalizadas.
- Búsqueda semántica mediante embeddings.

Estas funcionalidades forman parte del alcance planificado del proyecto y estarán sujetas a las capacidades y condiciones de uso de los proveedores musicales.

## Stack tecnológico

| Capa | Tecnología |
|---|---|
| Frontend | Angular 22 |
| Lenguaje frontend | TypeScript |
| Backend | Java 21 LTS + Spring Boot |
| Seguridad | Spring Security |
| Gestor de dependencias frontend | npm |
| Gestor de dependencias backend | Maven |
| Base de datos | PostgreSQL |
| Almacenamiento vectorial | pgvector |
| Migraciones de base de datos | Flyway |
| Inteligencia artificial | Embeddings y búsqueda vectorial |
| Contratos API | OpenAPI / Swagger |
| Contenedores | Docker |
| Orquestación local | Docker Compose |
| Control de versiones | Git + GitHub |
| CI/CD | GitHub Actions |
| Cloud Computing | Microsoft Azure (propuesto) |
| Infrastructure as Code | Terraform |
| Testing frontend | Vitest + Playwright |
| Testing backend | JUnit + Testcontainers |
| Calidad de código | SonarQube |
| Documentación | Markdown + Mermaid + ADR |

El stack representa la base tecnológica seleccionada y las herramientas previstas para las siguientes fases de implementación.

## Arquitectura

Takify adopta una estructura **monorepo** que permite mantener el frontend, backend, infraestructura y documentación en un único repositorio, conservando ciclos de construcción, pruebas y despliegue independientes.

El backend se plantea inicialmente como un **monolito modular**, con separación de responsabilidades, bajo acoplamiento y capacidad de evolución.

### Principios de diseño

- Separation of Concerns.
- SOLID Principles.
- Single Source of Truth.
- Dependency Inversion.
- API Contract First.
- Independent Deployment.
- Security by Design.
- Infrastructure as Code.
- Docs as Code.

### Catálogo musical

Takify consume información musical de proveedores externos, sin replicar ni mantener un catálogo musical completo en su propia base de datos.

Las canciones utilizadas por la aplicación se identifican mediante una entidad central de referencias musicales (`track_reference`), que permite relacionarlas con playlists, favoritos, eventos de reproducción y representaciones vectoriales.

### Inteligencia artificial

El motor de recomendaciones combinará información del comportamiento del usuario con representaciones vectoriales de canciones.

- `play_event`: registra las interacciones de reproducción del usuario.
- `track_embedding`: almacena las representaciones vectoriales de las canciones.
- `pgvector`: permite almacenar y realizar búsquedas por similitud vectorial.

La generación de embeddings y el procesamiento de información musical estarán sujetos a las condiciones de uso de los proveedores externos.

## Estructura del monorepo

```text
takify/
├── backend/            # API REST con Java 21 y Spring Boot
├── frontend/           # Aplicación web con Angular 22
├── infrastructure/     # Infraestructura y despliegue
├── docs/               # Documentación técnica
│   ├── design-doc.md   # Software Design Document
│   ├── architecture/   # Arquitectura del sistema
│   ├── adr/            # Architecture Decision Records
│   ├── ai/             # Inteligencia artificial
│   ├── api/            # Contratos de API
│   ├── deployment/     # Documentación de despliegue
│   └── assets/         # Recursos y diagramas
├── .github/
│   └── workflows/      # Pipelines de CI/CD
├── compose.yaml        # Orquestación del entorno local
├── .env.example        # Plantilla de variables de entorno
├── .editorconfig       # Configuración de estilo
├── .gitattributes      # Normalización de finales de línea
├── .gitignore
└── README.md
```

> La estructura refleja la organización prevista; algunos directorios y archivos se irán incorporando en las siguientes fases.

## Documentación

La documentación técnica se mantiene bajo el enfoque **Docs as Code**, utilizando Markdown, Mermaid y control de versiones con Git.

- Software Design Document (`docs/design-doc.md`, pendiente).
- Arquitectura del sistema.
- Modelo de datos.
- Architecture Decision Records (ADR).
- Contratos de API.
- Seguridad y autenticación.
- Motor de recomendaciones.
- Infraestructura y despliegue.

Las decisiones arquitectónicas relevantes serán documentadas mediante ADR, incluyendo su contexto, alternativas, justificación y consecuencias.

## Requisitos

| Herramienta | Versión |
|---|---|
| Java | 21 LTS |
| Angular CLI | 22.x |
| Node.js | Pendiente de definir según compatibilidad |
| TypeScript | Pendiente de definir según compatibilidad |
| Spring Boot | Pendiente de definir |
| Maven | Maven Wrapper |
| PostgreSQL | Pendiente de definir |
| Docker | Pendiente de definir |
| Docker Compose | V2 |
| Git | Requerido |

## Cómo levantar el proyecto

El entorno de desarrollo local estará gestionado mediante Docker Compose.

> Pendiente: configuración de los servicios, imágenes Docker, dependencias y comandos de ejecución.

## Variables de entorno

Una vez configurado el entorno local, copia `.env.example` a `.env`:

```bash
cp .env.example .env
```

Completa los valores correspondientes al entorno de desarrollo.

El archivo `.env` contiene información sensible y no debe incluirse en el repositorio.

> Pendiente: definición y documentación de las variables de entorno.

## Seguridad

Las credenciales, tokens, API Keys y demás información sensible se gestionarán fuera del código fuente.

- Variables de entorno para desarrollo local.
- GitHub Actions Secrets para automatización, cuando corresponda.
- Azure Key Vault para secretos en producción, si se adopta Azure.
- Autenticación federada mediante OIDC para despliegues cloud.
- Autenticación y autorización mediante Spring Security.

## CI/CD

Los procesos de integración y despliegue continuo estarán gestionados mediante GitHub Actions.

El frontend y backend contarán con pipelines independientes que permitirán automatizar:

- Compilación.
- Pruebas automatizadas.
- Análisis de calidad de código.
- Construcción de imágenes Docker.
- Publicación de artefactos.
- Despliegue en la nube.

## Roadmap

### Fase 0 — Software Design

- [ ] Definición de arquitectura.
- [ ] Elaboración del Design Doc.
- [ ] Diseño del modelo de datos.
- [ ] Documentación de decisiones arquitectónicas (ADR).

### Fase 1 — Full-Stack Development

- [ ] Inicialización del frontend con Angular 22.
- [ ] Inicialización del backend con Java 21 y Spring Boot.
- [ ] Configuración de PostgreSQL local con Docker Compose y Flyway.
- [ ] Implementación de autenticación y autorización.
- [ ] Integración del catálogo musical externo.
- [ ] Gestión de playlists y favoritos.
- [ ] Integración frontend y backend.

### Fase 2 — Testing & Quality

- [ ] Pruebas unitarias.
- [ ] Pruebas de integración.
- [ ] Pruebas End-to-End.
- [ ] Análisis de calidad de código.

### Fase 3 — DevOps & Cloud

- [ ] Dockerización de aplicaciones.
- [ ] Entorno completo con Docker Compose (frontend, backend y base de datos).
- [ ] Automatización de CI/CD.
- [ ] Infraestructura como código con Terraform.
- [ ] Despliegue independiente de frontend y backend.
- [ ] Gestión de secretos.

### Fase 4 — AI Engineering

- [ ] Registro de eventos de reproducción.
- [ ] Generación de embeddings.
- [ ] Configuración de pgvector.
- [ ] Implementación de búsqueda vectorial.
- [ ] Motor de recomendaciones personalizadas.

### Fase 5 — Observability & Optimization

- [ ] Gestión centralizada de logs.
- [ ] Monitorización de métricas.
- [ ] Trazabilidad de peticiones.
- [ ] Optimización de rendimiento.
- [ ] Optimización de costes cloud.

## Aviso

Takify es un proyecto personal e independiente con fines educativos y de aprendizaje.

No está afiliado, patrocinado ni respaldado por Spotify u otros proveedores musicales.

El acceso a contenido musical, metadata y servicios externos estará sujeto a sus respectivas condiciones de uso y licencias.

## Licencia

Pendiente de definir.

---

**Takify — Music meets intelligence.**

*Andean identity. Music. Technology. Artificial Intelligence.*
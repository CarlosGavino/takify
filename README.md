# Takify

*Music meets intelligence.*

**Intelligent Music Platform**

Takify es una plataforma musical orientada al descubrimiento de música, la gestión de playlists y las recomendaciones personalizadas mediante inteligencia artificial.

Su nombre combina **Taki**, del quechua, que significa canto o canción, con el sufijo inglés **-ify**, integrando identidad andina, innovación tecnológica y música.

El proyecto busca construir una solución full-stack moderna, aplicando buenas prácticas de arquitectura de software, desarrollo, seguridad, DevOps, Cloud Computing e ingeniería de inteligencia artificial.

## Estado del proyecto

🚧 En desarrollo — Diseño terminado (PRD, Design Doc y ADRs). Comienza el **M0 · Fundaciones**.

## Objetivos

- Construir una plataforma musical extensible y mantenible.
- Aplicar buenas prácticas de ingeniería y arquitectura de software.
- Integrar proveedores externos de contenido musical.
- Implementar búsqueda en lenguaje natural y recomendaciones con inteligencia artificial.
- Automatizar los procesos de integración y despliegue continuo.
- Utilizar servicios cloud e infraestructura como código.

## Funcionalidades

- Búsqueda de canciones por texto y por etiquetas (género, estado de ánimo, instrumental).
- Reproductor con cola, controles del sistema operativo y canciones completas con licencia Creative Commons.
- Registro e inicio de sesión.
- Creación y gestión de playlists.
- Historial de escucha.
- Búsqueda en lenguaje natural asistida por un LLM.
- Recomendaciones personalizadas mediante embeddings.

El detalle de cada funcionalidad, con sus criterios de aceptación, está en el [PRD](docs/prd.md). Todas están sujetas a las capacidades y condiciones de uso de los proveedores musicales.

## Stack tecnológico

| Capa | Tecnología |
|---|---|
| Frontend | Angular (zoneless + signals) |
| Lenguaje frontend | TypeScript |
| Backend | Java 21 LTS + Spring Boot |
| Seguridad | Spring Security |
| Gestor de dependencias frontend | npm |
| Gestor de dependencias backend | Maven |
| Base de datos | PostgreSQL 18 |
| Almacenamiento vectorial | pgvector |
| Migraciones de base de datos | Flyway |
| Inteligencia artificial | LLM + embeddings y búsqueda vectorial (proveedor en evaluación) |
| Contratos API | OpenAPI / Swagger |
| Servidor web y reverse proxy | nginx |
| Contenedores | Docker |
| Orquestación local | Docker Compose |
| Control de versiones | Git + GitHub |
| Gestión del proyecto | GitHub Projects |
| CI/CD | GitHub Actions |
| Cloud Computing | Microsoft Azure (Container Apps, PostgreSQL Flexible Server, Key Vault) |
| Infrastructure as Code | Terraform |
| Testing frontend | Vitest + Playwright |
| Testing backend | JUnit + Testcontainers + WireMock |
| Calidad de código | SonarQube Cloud |
| Documentación | Markdown + Mermaid + ADR |

## Arquitectura

Takify adopta una estructura **monorepo** que permite mantener el frontend, backend, infraestructura y documentación en un único repositorio, conservando ciclos de construcción, pruebas y despliegue independientes.

El backend es un **monolito modular** (`catalog`, `auth`, `playlists`, `history`, `ai`), con separación de responsabilidades, bajo acoplamiento y capacidad de evolución. Un **nginx** sirve el frontend y hace de reverse proxy hacia la API, de modo que el navegador ve un único origen.

El detalle está en el [Design Doc](docs/design-doc.md).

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

Takify consume información musical de proveedores externos (Jamendo, con Audius como plan B), sin replicar ni mantener un catálogo musical completo en su propia base de datos.

Las canciones utilizadas por la aplicación se identifican mediante una entidad central de referencias musicales (`track_reference`), que permite relacionarlas con playlists, eventos de reproducción y representaciones vectoriales.

### Inteligencia artificial

El LLM solo interpreta la intención del usuario; las canciones siempre salen del catálogo real. El motor de recomendaciones combina el comportamiento del usuario con representaciones vectoriales de canciones.

- `play_event`: registra las interacciones de reproducción del usuario.
- `track_embedding`: almacena las representaciones vectoriales de las canciones.
- `pgvector`: permite almacenar y realizar búsquedas por similitud vectorial.

La generación de embeddings y el procesamiento de información musical estarán sujetos a las condiciones de uso de los proveedores externos.

## Estructura del monorepo

```text
takify/
├── backend/            # API REST con Java 21 y Spring Boot
├── frontend/           # Aplicación web con Angular, Dockerfile y nginx.conf
├── infrastructure/     # Terraform (Azure)
├── docs/               # Documentación técnica
│   ├── prd.md          # Product Requirements Document
│   ├── design-doc.md   # Software Design Document
│   └── adr/            # Architecture Decision Records
├── .github/
│   └── workflows/      # Pipelines de CI/CD
├── compose.yaml        # Orquestación del entorno local
├── .env.example        # Plantilla de variables de entorno
├── .editorconfig       # Configuración de estilo
├── .gitattributes      # Normalización de finales de línea
├── .gitignore
└── README.md
```

> La estructura refleja la organización prevista; algunos directorios y archivos se irán incorporando en los siguientes milestones.

## Documentación

La documentación técnica se mantiene bajo el enfoque **Docs as Code**, utilizando Markdown, Mermaid y control de versiones con Git.

| Documento | Contenido |
|---|---|
| [PRD](docs/prd.md) | Qué se construye y por qué: usuarios, historias, criterios de aceptación, alcance y métricas |
| [Design Doc](docs/design-doc.md) | Cómo se construye: arquitectura, modelo de datos, API, seguridad, IA e infraestructura |
| [ADRs](docs/adr/) | Decisiones arquitectónicas con su contexto, alternativas y consecuencias |

## Gestión del proyecto

El backlog se gestiona en **GitHub Projects**, a partir del PRD y el Design Doc:

- **Épicas:** las épicas E0–E7 del PRD.
- **Historias:** los requisitos funcionales (RF-xx) con sus criterios de aceptación.
- **Tareas técnicas:** derivadas del Design Doc.
- **Milestones:** M0–M4, cada uno cerrado por su gate.

El avance se puede seguir en las [issues](../../issues) y los [milestones](../../milestones) del repositorio.

## Requisitos

| Herramienta | Versión |
|---|---|
| Java | 21 LTS |
| Angular CLI | Versión estable actual (a fijar al crear el proyecto) |
| Node.js | La compatible con la versión de Angular elegida |
| Spring Boot | Versión estable actual (a fijar al crear el proyecto) |
| Maven | Maven Wrapper |
| PostgreSQL | 18 + pgvector |
| Docker | Docker Engine con Compose V2 |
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
- Azure Key Vault para secretos en producción.
- Autenticación federada mediante OIDC para despliegues cloud.
- Autenticación y autorización mediante Spring Security, con JWT de vida corta y refresh token en cookie `httpOnly`.
- Backend sin exposición pública: solo es accesible a través de nginx.

## CI/CD

Los procesos de integración y despliegue continuo estarán gestionados mediante GitHub Actions.

El frontend y backend contarán con pipelines independientes que permitirán automatizar:

- Compilación.
- Pruebas automatizadas.
- Análisis de calidad de código y cobertura con SonarQube Cloud (Quality Gate obligatorio en los PR).
- Construcción de imágenes Docker.
- Publicación de imágenes en GitHub Container Registry.
- Despliegue en Azure Container Apps.

## Roadmap

Cada milestone es un incremento vertical demostrable y termina en un **gate** verificable. El alcance y los gates de cada uno están en el [PRD](docs/prd.md#6-alcance-por-milestone); el avance, en las [issues](../../issues) y los [milestones](../../milestones) del repositorio.

| Milestone | Estado |
| --- | --- |
| Diseño: PRD, Design Doc y ADRs | ✅ |
| M0 · Fundaciones | 🚧 |
| M1 · Player | ⏳ |
| M2 · Cuentas y playlists | ⏳ |
| M3 · Búsqueda con IA | ⏳ |
| M4 · Para ti | ⏳ |

## Aviso

Takify es un proyecto personal e independiente con fines educativos y de aprendizaje.

No es una aplicación oficial de Jamendo ni está afiliado, patrocinado o respaldado por Jamendo, Spotify u otros proveedores musicales. La música se obtiene de [Jamendo](https://www.jamendo.com) bajo licencias Creative Commons.

El acceso a contenido musical, metadata y servicios externos estará sujeto a sus respectivas condiciones de uso y licencias.

## Licencia

Pendiente de definir.

---

**Takify — Music meets intelligence.**

*Andean identity. Music. Technology. Artificial Intelligence.*

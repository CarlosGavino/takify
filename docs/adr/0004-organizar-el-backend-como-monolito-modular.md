# ADR-0004: Organizar el backend como un monolito modular por features

- Estado: Aceptado
- Fecha: 2026-12-12

## Contexto

El backend cubre dominios distintos: catálogo, autenticación, playlists, historial e IA. Lo desarrolla una sola persona y se despliega en planes gratuitos de Azure, donde cada servicio adicional suma costo y complejidad operativa.

## Decisión

Construir un **único despliegue de Spring Boot**, organizado en módulos por feature: `catalog`, `auth`, `playlists`, `history` y `ai`. Cada módulo expone una interfaz pública y oculta su implementación. Un módulo no accede a las clases internas ni a las tablas de otro.

Los límites se verifican con **Spring Modulith**: cada paquete de primer nivel es un módulo, y un test con `ApplicationModules.of(...).verify()` falla si un módulo usa clases internas de otro.

## Alternativas consideradas

- **Microservicios**
  - Pros: despliegue y escalado independientes.
  - Contras: complejidad de red, observabilidad distribuida y más costo, sin beneficio real para un solo desarrollador.
- **Monolito organizado por capas técnicas (`controller`, `service`, `repository`)**
  - Pros: estructura conocida y simple.
  - Contras: mezcla dominios en cada capa y dificulta ver los límites entre features.
- **ArchUnit en lugar de Spring Modulith**
  - Pros: genérico; sirve para cualquier regla de arquitectura.
  - Contras: las reglas de módulos se escriben a mano. Spring Modulith ya entiende los módulos de Spring Boot.

## Consecuencias

- Un solo artefacto que construir, probar y desplegar.
- Límites claros entre features que permitirían extraer un módulo como servicio en el futuro.
- Cada módulo es dueño de sus tablas:

  | Módulo | Tablas |
  | --- | --- |
  | `catalog` | `track_reference` |
  | `auth` | `app_user`, `refresh_token` |
  | `playlists` | `playlist`, `playlist_track` |
  | `history` | `play_event` |
  | `ai` | `track_embedding` |

- Un módulo solo usa la interfaz pública de otro. Por ejemplo, `ai` obtiene IDs de tracks con la búsqueda vectorial y pide los metadatos a `catalog`; el historial lo lee de `history`. Las FKs entre tablas de distintos módulos se mantienen en la base de datos; la regla aplica al código.
- La estructura de paquetes debe seguir la convención de Spring Modulith para que la verificación funcione.

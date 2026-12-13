# Design Doc — Takify

| Campo | Valor |
| --- | --- |
| Tipo | RFC / Design Doc |
| Estado | Borrador para revisión |
| Versión | 0.14 |
| Autor | Carlos Gavino |
| Fecha | 2026-12-12 |
| Revisores | Pendiente |
| Requisitos | [PRD](prd.md) |

> Este documento define **cómo** se construye Takify. El **qué** y el **por qué** (usuarios, historias, alcance y métricas) están en el [PRD](prd.md).

## 1. Resumen técnico

Aplicación web con Angular, un BFF en Spring Boot y PostgreSQL con pgvector. Reproduce tracks completos con licencia Creative Commons de Jamendo, gestiona usuarios, playlists e historial, ofrece búsqueda en lenguaje natural asistida por un LLM y recomendaciones con embeddings.

Se despliega en Azure Container Apps con infraestructura como código. Un nginx sirve el frontend y hace de reverse proxy hacia la API, de modo que el navegador ve un único origen.

## 2. Elección del proveedor de música

- **Spotify no es viable.** Desde febrero de 2026, su Development Mode exige Premium, permite un solo Client ID y máximo cinco usuarios, y limita los endpoints ([anuncio](https://developer.spotify.com/blog/2026-02-06-update-on-developer-access-and-platform-security)). Además, no entrega el audio completo para un reproductor propio.
- **Jamendo encaja.** Catálogo con licencia Creative Commons, streaming del track completo y autenticación con `client_id`. Cada track incluye un campo `audio` con su URL de streaming ([docs](https://developer.jamendo.com/v3.0/tracks)). El uso no comercial es gratuito. Jamendo no publica una cuota: pide contactarlos por encima de 500 000 llamadas y puede limitar (error 6) o suspender (error 11) una aplicación ([términos](https://devportal.jamendo.com/api_terms_of_use), [autenticación](https://developer.jamendo.com/v3.0/authentication)).
- **Obligaciones de los términos:** atribuir al artista y a Jamendo como proveedor, con un enlace directo a la página de cada canción en Jamendo (cláusula 4.1); usar caché solo en la medida necesaria y sin acceso offline (cláusula 3.3); no presentarse como una app oficial de Jamendo (cláusula 4.2).
- **Verificado en el spike del M0** (1 000 tracks reales): `duration`, `license_ccurl`, `audio`, `image` y `shareurl` vienen en el 100 %; `musicinfo.vocalinstrumental` y `musicinfo.speed` faltan en el 4–11 %; los tags de estado de ánimo son escasos. Los errores llegan con HTTP 200: hay que leer `headers.status` y `headers.code`.
- **Audius es el plan B.** Su [REST API](https://docs.audius.org/developers/guides/rest-api) es gratuita y permite streaming.

La arquitectura debe permitir cambiar de proveedor sin tocar el dominio. Decisión registrada en el [ADR-0001](adr/0001-usar-jamendo-detras-de-un-port-musicprovider.md).

## 3. Arquitectura

Tres piezas desplegables: nginx, BFF y PostgreSQL. El BFF es un monolito modular. El navegador solo habla con nginx, que sirve el frontend y reenvía `/api/*` al BFF. El BFF es el único que conoce los secretos y los proveedores externos, y no está expuesto a internet.

```mermaid
flowchart TB
  U["Usuario (navegador)"] -- "HTTPS · un solo origen" --> NGX
  U -. "audio (tras 302)" .-> JAM

  subgraph ACA["Azure Container Apps · entorno compartido"]
    NGX["<b>nginx</b> · ingress público<br/>/ → Angular SPA (estáticos)<br/>/api/* → reverse proxy"]
    subgraph BFF["Spring Boot BFF · ingress interno · monolito modular"]
      CAT["<b>catalog</b><br/>Port MusicProvider + adapters<br/>Caché en memoria (Caffeine)"]
      AUTH["<b>auth</b><br/>Usuarios, JWT, refresh tokens"]
      PL["<b>playlists</b><br/>Playlists y sus entradas"]
      HIST["<b>history</b><br/>Escuchas (regla RF-07)"]
      AI["<b>ai</b><br/>Intención → filtros validados<br/>Embeddings y recomendaciones"]
    end
    NGX -- "/api/v1" --> BFF
  end

  CAT --> JAM["Jamendo API<br/>Audio CC completo"]
  CAT -.-> AUD["Audius API<br/>Plan B"]
  BFF --> DB[("Azure PostgreSQL 18<br/>+ pgvector, Flyway")]
  AI --> LLM["LLM API<br/>Intención + embeddings"]
  KV["Azure Key Vault"] -- "secretos como env vars<br/>(managed identity)" --> ACA
```

- **Un solo origen:** como frontend y API comparten dominio, la cookie de refresh funciona con `SameSite=Strict` y no hace falta CORS. Ver [ADR-0008](adr/0008-servir-frontend-y-api-bajo-un-mismo-origen-con-nginx.md).
- **Audius:** la línea punteada indica un adapter alternativo del mismo port. Cambiar de proveedor no toca ni el dominio ni el frontend.
- **Audio:** no pasa por nginx ni por el BFF. El navegador lo descarga directamente del proveedor tras un 302.
- **Secretos:** la app no consulta Key Vault en tiempo de ejecución. Container Apps los inyecta como variables de entorno mediante managed identity.
- **Caché de `catalog`:** en memoria (Caffeine), por instancia. Se pierde al escalar a cero; se acepta porque solo afecta a la primera búsqueda tras un cold start.

### Reglas entre módulos

- Cada módulo es dueño de sus tablas:

  | Módulo | Tablas |
  | --- | --- |
  | `catalog` | `track_reference` |
  | `auth` | `app_user`, `refresh_token` |
  | `playlists` | `playlist`, `playlist_track` |
  | `history` | `play_event` |
  | `ai` | `track_embedding` |

- Un módulo solo usa la **interfaz pública** de otro, nunca sus repositorios ni sus tablas. Por ejemplo, `ai` resuelve la búsqueda vectorial sobre `track_embedding`, obtiene IDs de tracks y pide los metadatos a `catalog`; el historial lo lee de la interfaz de `history`.
- Las FKs entre tablas de distintos módulos se mantienen en la base de datos; la regla aplica al código.
- Las reglas se verifican con Spring Modulith en los tests. Ver [ADR-0004](adr/0004-organizar-el-backend-como-monolito-modular.md).

### Estructura del monorepo

```text
takify/
├── backend/          # Spring Boot, paquetes por feature: catalog, auth, playlists, history, ai
│                     #   (prompts y allowed-tags.json en src/main/resources/prompts/)
├── frontend/         # Angular + Dockerfile y nginx.conf
├── infrastructure/   # Terraform (Azure)
├── evals/            # Golden set y script de evals de IA
├── docs/             # PRD, design doc, adr/
├── .github/workflows/
└── compose.yaml      # Entorno local (PostgreSQL + pgvector)
```

## 4. Modelo de datos

Cada track que usa el sistema se registra una sola vez en `track_reference`, con una clave interna y una copia mínima de sus metadatos para poder mostrarlo. No se sincroniza el catálogo de Jamendo: solo se guardan los tracks que algún usuario agregó, escuchó o que fueron embebidos.

| Tabla | Columnas | Notas |
| --- | --- | --- |
| `app_user` | `id uuid PK`, `email citext unique`, `password_hash`, `created_at` | Hash con Argon2id; `citext` evita duplicados por mayúsculas |
| `refresh_token` | `id uuid PK`, `user_id FK`, `token_hash unique`, `family_id`, `expires_at`, `revoked_at`, `created_at` | Se guarda el hash, nunca el token; `family_id` detecta reutilización |
| `playlist` | `id uuid PK`, `owner_id FK`, `name`, `created_at`, `updated_at` | Índice por `owner_id`; `ON DELETE CASCADE` desde `app_user`; `name` de 1 a 100 caracteres |
| `track_reference` | `id uuid PK`, `provider`, `external_track_id`, `title`, `artist_name`, `album_name`, `tags text[]`, `duration_sec`, `image_url`, `license_url`, `share_url`, `metadata_fetched_at`, `created_at` | `UNIQUE (provider, external_track_id)`; los metadatos son caché con TTL; `duration_sec` obligatorio (lo usa la regla del RF-07); `license_url` y `share_url` obligatorios (RF-10). La URL de audio no se guarda |
| `playlist_track` | `id uuid PK`, `playlist_id FK`, `track_id FK`, `position`, `added_at` | Cada entrada tiene ID propio; `UNIQUE (playlist_id, position) DEFERRABLE`; se permiten huecos en `position` |
| `play_event` | `id bigint identity PK`, `user_id FK`, `track_id FK`, `played_at`, `seconds_listened` | Append-only; índice (`user_id`, `played_at DESC`) |
| `track_embedding` | `track_id FK`, `model`, `embedding vector`, `source_text`, `updated_at` | PK (`track_id`, `model`); un índice HNSW parcial por modelo |

- **Por qué existe `track_reference`:** da integridad referencial, guarda una sola fila por track, usa FKs compactas y es el lugar de la caché de metadatos. Sin esa caché, abrir una playlist de 50 tracks costaría 50 llamadas a Jamendo.
- **Metadatos como caché:** se refrescan cuando `metadata_fetched_at` supera el TTL (7 días, a ajustar). La fuente de verdad sigue siendo el proveedor.
- **Tags:** incluyen género, estado de ánimo e instrumentos. Alimentan el DTO, los filtros de búsqueda y el texto que se embebe.
- **Alta de un track:** si el track no existe en `track_reference`, `catalog` obtiene sus metadatos del proveedor (o de su caché) antes del upsert.
- **Alta concurrente:** si dos usuarios agregan el mismo track al mismo tiempo, el `INSERT … ON CONFLICT (provider, external_track_id) DO UPDATE … RETURNING id` evita filas duplicadas y errores.
- **Entradas de playlist con ID propio:** un mismo track puede aparecer varias veces en una playlist, y cada aparición se mueve o se borra por su `id`.
- **Reordenar:** la restricción `UNIQUE … DEFERRABLE` permite desplazar posiciones dentro de una transacción con `SET CONSTRAINTS … DEFERRED`. Para playlists grandes, evaluar posiciones fraccionarias.
- **Huecos en `position`:** al quitar una entrada no se compactan las posiciones; el orden se lee con `ORDER BY position`. Evita reescribir filas en cada borrado.
- **Refresh tokens:** en cada uso se revoca el token actual y se emite otro de la misma familia. Si llega un token ya revocado, se revoca toda la familia (posible robo).
- **Limpieza de refresh tokens:** un Container Apps Job con cron diario borra los tokens vencidos o revocados hace más de 7 días; sin él, la tabla crece con cada refresh. No se usa `@Scheduled` dentro del backend porque escala a cero y el job no correría sin tráfico.
- **Embeddings con varios modelos:** pgvector solo indexa vectores de dimensión fija. Por eso la columna es `vector` sin dimensión, con un índice parcial por modelo que hace el cast. Las consultas deben repetir el mismo cast y el mismo `WHERE model = …` para usar el índice.
- **IDs:** `uuidv7()` es nativo en PostgreSQL 18, disponible en Azure Database for PostgreSQL Flexible Server. Está ordenado por tiempo, así que inserta con mejor localidad en el B-tree que un UUID v4.
- **Migraciones:** se versionan con Flyway, nunca con `ddl-auto=update`.

Migración inicial (`V1__init.sql`):

```sql
CREATE EXTENSION IF NOT EXISTS citext;
CREATE EXTENSION IF NOT EXISTS vector;

CREATE TABLE app_user (
  id            uuid PRIMARY KEY DEFAULT uuidv7(),
  email         citext NOT NULL UNIQUE,
  password_hash text NOT NULL,
  created_at    timestamptz NOT NULL DEFAULT now()
);

CREATE TABLE refresh_token (
  id         uuid PRIMARY KEY DEFAULT uuidv7(),
  user_id    uuid NOT NULL REFERENCES app_user(id) ON DELETE CASCADE,
  token_hash text NOT NULL UNIQUE,
  family_id  uuid NOT NULL,
  expires_at timestamptz NOT NULL,
  revoked_at timestamptz,
  created_at timestamptz NOT NULL DEFAULT now()
);
CREATE INDEX idx_refresh_token_user ON refresh_token(user_id);
CREATE INDEX idx_refresh_token_family ON refresh_token(family_id);

CREATE TABLE playlist (
  id         uuid PRIMARY KEY DEFAULT uuidv7(),
  owner_id   uuid NOT NULL REFERENCES app_user(id) ON DELETE CASCADE,
  name       text NOT NULL CHECK (char_length(name) BETWEEN 1 AND 100),
  created_at timestamptz NOT NULL DEFAULT now(),
  updated_at timestamptz NOT NULL DEFAULT now()
);
CREATE INDEX idx_playlist_owner ON playlist(owner_id);

CREATE TABLE track_reference (
  id                  uuid PRIMARY KEY DEFAULT uuidv7(),
  provider            text NOT NULL,
  external_track_id   text NOT NULL,
  title               text NOT NULL,
  artist_name         text NOT NULL,
  album_name          text,
  tags                text[] NOT NULL DEFAULT '{}',
  duration_sec        int NOT NULL CHECK (duration_sec > 0),
  image_url           text,
  license_url         text NOT NULL,
  share_url           text NOT NULL,
  metadata_fetched_at timestamptz NOT NULL DEFAULT now(),
  created_at          timestamptz NOT NULL DEFAULT now(),
  UNIQUE (provider, external_track_id)
);

CREATE TABLE playlist_track (
  id          uuid PRIMARY KEY DEFAULT uuidv7(),
  playlist_id uuid NOT NULL REFERENCES playlist(id) ON DELETE CASCADE,
  track_id    uuid NOT NULL REFERENCES track_reference(id) ON DELETE RESTRICT,
  position    int  NOT NULL CHECK (position >= 0),
  added_at    timestamptz NOT NULL DEFAULT now(),
  CONSTRAINT uq_playlist_track_position UNIQUE (playlist_id, position)
    DEFERRABLE INITIALLY IMMEDIATE
);
CREATE INDEX idx_playlist_track_track ON playlist_track(track_id);

CREATE TABLE play_event (
  id               bigint GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
  user_id          uuid NOT NULL REFERENCES app_user(id) ON DELETE CASCADE,
  track_id         uuid NOT NULL REFERENCES track_reference(id),
  played_at        timestamptz NOT NULL DEFAULT now(),
  seconds_listened int NOT NULL CHECK (seconds_listened >= 0)
);
CREATE INDEX idx_play_event_user_time ON play_event(user_id, played_at DESC);

CREATE TABLE track_embedding (
  track_id    uuid NOT NULL REFERENCES track_reference(id) ON DELETE CASCADE,
  model       text NOT NULL,
  embedding   vector NOT NULL,
  source_text text NOT NULL,
  updated_at  timestamptz NOT NULL DEFAULT now(),
  PRIMARY KEY (track_id, model)
);

-- Un índice parcial por modelo, con la dimensión fija de ese modelo.
-- El modelo definitivo se decide en el ADR-0006; este es un ejemplo con 384 dimensiones.
CREATE INDEX idx_track_embedding_minilm ON track_embedding
  USING hnsw ((embedding::vector(384)) vector_cosine_ops)
  WHERE model = 'all-MiniLM-L6-v2';
```

> `track_embedding` y su índice pueden moverse a una migración posterior (M4), cuando el modelo de embeddings esté decidido.

## 5. Contrato de la API del BFF

El contrato sigue el enfoque **API-first**: se escribe primero en OpenAPI y se publica con springdoc. El frontend consume solo los DTOs propios, nunca el formato de Jamendo. Los errores usan Problem Details (RFC 9457) y todas las rutas cuelgan de `/api/v1`.

**Identificador público de un track:** la API usa un ID compuesto `{provider}:{externalId}` (por ejemplo, `jamendo:1532771`). Los resultados de búsqueda vienen del proveedor y aún no existen en la base de datos, así que no tienen UUID interno. El UUID de `track_reference` nunca sale del backend. Al agregar un track a una playlist o registrar una escucha, el BFF crea su fila en `track_reference` si no existe.

| Método | Ruta | Descripción | Auth | Requisito | Milestone |
| --- | --- | --- | --- | --- | --- |
| GET | `/tracks?q=&tags=&limit=&cursor=` | Búsqueda por texto o tags, paginada | No | RF-01 | M1 |
| GET | `/tracks/{trackId}` | Detalle normalizado de un track | No | RF-01 | M1 |
| GET | `/tracks/{trackId}/stream` | 302 hacia la URL de audio del proveedor | No | RF-02 | M1 |
| POST | `/auth/register` | Crear cuenta | No | RF-05 | M2 |
| POST | `/auth/login` | Iniciar sesión; emite access token y cookie de refresh | No | RF-05 | M2 |
| POST | `/auth/refresh` | Rotar el refresh token y emitir un nuevo access token | Cookie | RF-05 | M2 |
| POST | `/auth/logout` | Revocar el refresh token y borrar la cookie | Cookie | RF-05 | M2 |
| GET / POST | `/playlists` | Listar y crear playlists del usuario | Sí | RF-06 | M2 |
| GET | `/playlists/{id}` | Detalle de una playlist con sus entradas | Sí | RF-06 | M2 |
| PATCH / DELETE | `/playlists/{id}` | Renombrar o borrar | Sí | RF-06 | M2 |
| POST | `/playlists/{id}/tracks` | Body `{ trackId, allowDuplicate? }`; agrega una entrada al final. Si el track ya está y `allowDuplicate` no es `true`, responde 409 | Sí | RF-06 | M2 |
| PATCH | `/playlists/{id}/tracks/{entryId}` | Body `{ position }`; mueve una entrada | Sí | RF-06 | M2 |
| DELETE | `/playlists/{id}/tracks/{entryId}` | Quita una entrada concreta | Sí | RF-06 | M2 |
| POST | `/play-events` | Body `{ trackId, secondsListened }`; se envía al terminar o cambiar de canción. El backend solo guarda la escucha si cumple la regla del RF-07; responde 202 en ambos casos | Sí | RF-07 | M2 |
| GET | `/me/history` | Las 50 canciones escuchadas más recientes, sin repetir (cada una con su última fecha de escucha) | Sí | RF-07 | M2 |
| POST | `/search/natural` | Body `{ "q": "..." }`; devuelve `mode` (`"natural"` o `"text"`), filtros aplicados y tracks | Sí | RF-08 | M3 |
| GET | `/recommendations` | 10 recomendaciones del usuario | Sí | RF-09 | M4 |

**Errores:**

| Código | Cuándo |
| --- | --- |
| 400 | Body o parámetros inválidos |
| 401 | Access token ausente o vencido |
| 404 | Recurso inexistente o de otro usuario |
| 409 | Email ya registrado; track duplicado en una playlist |
| 429 | Límite de uso superado (`Retry-After`) |
| 503 | El proveedor de música no responde en 5 s (timeout del cliente HTTP hacia Jamendo, RF-01) |

- **Recursos de otro usuario:** se responde 404, no 403, para no revelar que existen.
- **Límite de uso:** al superarlo se responde 429 con el header `Retry-After`, que el frontend usa para avisar cuándo vuelve a estar disponible (RF-08).
- **Fallback de la búsqueda con IA:** si se usó la búsqueda por texto, la respuesta trae `mode: "text"` y el frontend muestra el aviso (RF-08).
- **401 en el frontend:** el interceptor llama a `/auth/refresh` una sola vez y reintenta la petición; si vuelve a fallar, envía al login.

**`/stream` es público.** El elemento `<audio>` no puede enviar el header `Authorization`, y el endpoint solo devuelve una redirección. Se protege con rate limit por IP.

**Trade-off de `/stream`:** el 302 no consume ancho de banda del BFF: el navegador descarga el audio directamente de Jamendo. Hacer de proxy del audio multiplicaría el costo de egress y la latencia. La URL de audio no expone el `client_id` (verificado en el spike: su parámetro `from` es un token opaco distinto en cada respuesta). Esa URL no se guarda en `track_reference`: `/stream` la obtiene del proveedor en cada llamada, o de una caché corta. El riesgo es el abuso de la cuota, y se mitiga con caché y rate limit.

**Duplicados en playlists:** el `POST` responde 409 con Problem Details (`type: .../duplicate-track`) si el track ya está en la playlist. El frontend muestra el aviso y, si el usuario elige "Agregar igual", reenvía con `allowDuplicate: true`. La regla vive en el backend.

**Regla de escucha:** la aplica el backend, no el frontend. Se guarda si `secondsListened ≥ 30` o `secondsListened ≥ duration_sec / 2`. Si se cierra la pestaña a mitad de una canción, la escucha se envía con `fetch(..., { keepalive: true })`, que a diferencia de `sendBeacon` sí permite el header `Authorization`.

DTO de un track:

```java
// Java 21 (Spring Boot)
public record Track(
    String id,          // "jamendo:1532771"
    String provider,
    String title,
    String artist,
    String album,
    List<String> tags,
    int durationSec,
    String imageUrl,
    String licenseUrl,
    String shareUrl     // página del track en el proveedor (RF-10)
) {}
```

```typescript
// TypeScript (Angular)
export interface Track {
  id: string;          // "jamendo:1532771"
  provider: string;
  title: string;
  artist: string;
  album: string | null;
  tags: string[];
  durationSec: number;
  imageUrl: string | null;
  licenseUrl: string;
  shareUrl: string;    // página del track en el proveedor (RF-10)
}
```

## 6. Diseño del frontend: el player

El estado del player es una máquina de estados explícita: una función pura `reduce(state, event)` expuesta con signals. Esto evita los booleanos sueltos (`isLoading`, `isPlaying`) que permiten estados imposibles como "cargando y sonando a la vez".

```mermaid
stateDiagram-v2
  [*] --> idle
  idle --> loading: PLAY
  loading --> loading: PLAY / NEXT / PREVIOUS (aborta y recarga)
  loading --> playing: CAN_PLAY
  loading --> error: ERROR
  playing --> paused: PAUSE
  paused --> playing: RESUME
  playing --> playing: SEEK / PREVIOUS (> 3 s)
  paused --> paused: SEEK / PREVIOUS (> 3 s)
  playing --> loading: NEXT / PREVIOUS (≤ 3 s) / TRACK_ENDED (hay siguiente)
  paused --> loading: NEXT / PREVIOUS (≤ 3 s)
  playing --> error: ERROR
  playing --> ended: TRACK_ENDED / NEXT (última)
  paused --> ended: NEXT (última)
  ended --> loading: PLAY / PREVIOUS
  error --> loading: RETRY / NEXT (hay siguiente)
  error --> ended: NEXT (última)
```

| Evento | Comportamiento |
| --- | --- |
| `PLAY` | Desde cualquier estado, reemplaza la cola por la lista completa y carga la canción elegida (`index` apunta a ella), así que "Anterior" puede volver a las canciones previas de la lista. |
| `TRACK_ENDED` | Si hay siguiente, la carga sin acción del usuario (RF-03). Si es la última, pasa a `ended`. |
| `NEXT` en la última | Pasa a `ended`: el reproductor se detiene y muestra la última canción (RF-02). |
| `ERROR` | Puede ocurrir al cargar o a mitad de la canción (por ejemplo, al perder la red). Se sale con `RETRY` o `NEXT`. |
| `PREVIOUS` | Si la canción lleva más de 3 s, vuelve al inicio sin cambiar de estado. Si lleva 3 s o menos, carga la anterior; si no hay anterior, vuelve al inicio. |
| `SEEK` | En `playing` o `paused`, cambia la posición sin cambiar de estado. |
| `PAUSE` en `loading` | Se ignora; el botón aparece deshabilitado mientras carga. |
| Evento no aplicable | Se ignora. |

Un `PLAY`, `NEXT` o `PREVIOUS` durante `loading` cambia el `src` del elemento `<audio>`, lo que cancela la carga anterior. Cada carga lleva un identificador, y los eventos (`canplay`, `error`) de una carga que ya no es la actual se ignoran, para que nunca suene el track equivocado. (`AbortController` no aplica: sirve para `fetch`, no para `<audio>`.)

- **Angular zoneless + signals** desde el inicio. Es la dirección del framework y encaja con el estado del player.
- **Organización por features:** `features/player`, `features/search`, `features/playlists` y `core/api` (interceptores de auth y errores).
- **Login en un modal:** cuando una acción pide sesión (por ejemplo, "Agregar a playlist"), se abre un modal de login; al terminar, la misma acción continúa (RF-05). No se navega a otra página, así que el reproductor sigue sonando y no hace falta guardar la acción pendiente.
- **Media Session API:** cada cambio de estado sincroniza los metadatos y los controles del sistema operativo.
- **Audio sin CORS:** Jamendo no envía cabeceras CORS. El `<audio>` funciona igual, pero no se usa `crossOrigin` ni la Web Audio API. El servidor admite `Range`, así que `SEEK` funciona.
- **Precarga:** al llegar al 80 % del track actual se precarga el siguiente de la cola.

El estado como tipo (la canción actual es `queue[index]`):

```typescript
// TypeScript: unión discriminada + cola
export type PlayerStatus =
  | { status: 'idle' }
  | { status: 'loading' }
  | { status: 'playing'; positionSec: number }
  | { status: 'paused'; positionSec: number }
  | { status: 'ended' }
  | { status: 'error'; reason: string };

export type PlayerState = PlayerStatus & {
  queue: Track[];   // vacía solo en idle
  index: number;    // canción actual dentro de la cola
};
```

## 7. Capa de IA

> **En evaluación.** El enfoque general está definido, pero el proveedor, los modelos y los parámetros se seguirán afinando antes del M3. La decisión se registrará en el [ADR-0006](adr/0006-elegir-proveedor-de-llm-y-embeddings.md).

El LLM solo **interpreta la intención**; nunca inventa canciones. Las canciones siempre salen del catálogo real y la similitud se calcula en la base de datos. Así se controlan las alucinaciones, el costo y la latencia.

### Búsqueda en lenguaje natural (M3)

1. El usuario escribe: "algo tranquilo para programar de noche, sin voz".
2. El BFF llama al LLM con function calling y un esquema JSON estricto, por ejemplo `{ tags: string[], instrumental?: boolean, speed?: "verylow"|"low"|"medium"|"high"|"veryhigh" }`. El esquema solo incluye filtros que el proveedor soporta; el spike del M0 confirmó `vocalinstrumental` y `speed` (con los 5 valores de Jamendo). Ambos son opcionales: el LLM solo los usa si la petición los menciona. Casi todo el catálogo es `medium`, así que los extremos de `speed` devuelven pocos resultados.
3. El BFF valida la salida: el esquema y una lista permitida de tags, curada y versionada en `backend/src/main/resources/prompts/allowed-tags.json` (dentro del backend, para que viaje en su imagen). Lo que no pasa la validación se descarta.
4. Con los filtros validados se consulta al proveedor y se devuelven los tracks junto con los filtros aplicados.
5. Si el LLM falla o tarda más de 3 s, se hace búsqueda por texto normal (degradación elegante).

### Recomendaciones (M4)

Solo hay embeddings de los tracks que están en `track_reference`. Por eso se trabaja en dos fases: primero se traen **candidatos** nuevos del proveedor y después se **ordenan** por similitud.

1. Historial: se embeben los tracks de las últimas 50 escuchas que aún no tienen embedding. Las escuchas vienen de cualquier parte (búsqueda normal, playlists), así que muchas no lo tendrán.
2. Vector del usuario: promedio simple de los embeddings de esas 50 escuchas.
3. Candidatos: se piden al proveedor ~50 tracks con los 3 tags más frecuentes del historial.
4. Los candidatos se registran en `track_reference` y se embeben (solo los que aún no tienen embedding). Cada track se embebe con el texto `título + artista + álbum + tags`.
5. Ranking: similitud coseno en pgvector con el vector del usuario, excluyendo lo escuchado en los últimos 30 días.
6. Se devuelven los 10 primeros.

- **Sin caché:** se calculan en cada request, así cambian a medida que el usuario escucha (RF-09).
- **Cold start:** sin historial, se muestran los populares de la semana del proveedor.
- **Trade-off:** el primer request de cada usuario embebe hasta 50 tracks del historial y hasta 50 candidatos, con más costo y latencia. Los siguientes reutilizan los embeddings guardados: cada track se embebe una sola vez.
- **Mejora futura:** ponderar el vector del usuario por recencia y por escucha completa.

### Evaluación

| Elemento | Definición |
| --- | --- |
| Golden set | 20–30 consultas con los filtros esperados, versionadas en `evals/` |
| Métrica | Solapamiento de tags (Jaccard) ≥ 0,6 y coincidencia exacta en `instrumental` |
| Umbral | ≥ 80 % de casos aprobados |
| Cuándo corre | En los PR que tocan prompts o el modelo, para no gastar en cada commit |
| Registro | Tokens, latencia y modelo por request, para vigilar el costo |

**Seguridad del prompt:** el texto del usuario va como dato y nunca se concatena a las instrucciones. La salida se valida antes de usarla y el LLM no tiene herramientas que escriban en la base de datos.

## 8. Seguridad

- **Autenticación** ([ADR-0005](adr/0005-autenticar-con-jwt-corto-y-refresh-en-cookie.md)):
  - JWT de acceso de vida corta (15 min), en memoria en el frontend.
  - Refresh token en una cookie `httpOnly`, `Secure`, `SameSite=Strict` y `Path=/api/v1/auth`, con rotación y detección de reutilización.
  - **Vigencia:** cada refresh emite un token que vence a los 7 días (expiración deslizante). Sin actividad durante 7 días, la sesión expira.
  - **Recarga de página:** el access token se pierde al recargar. Al arrancar, el frontend llama a `/auth/refresh`: si responde OK hay sesión; si no, el usuario entra como anónimo (RF-05).
- **Un solo origen:** nginx sirve el frontend y la API bajo el mismo dominio, así que la cookie viaja sin configuración cross-site. CORS no se habilita: cualquier petición de otro origen se rechaza.
- **CSRF:** `SameSite=Strict` impide que otro sitio envíe la cookie. Las peticiones que cambian estado con la cookie (`/auth/refresh`, `/auth/logout`) exigen además el header `Content-Type: application/json`, que un formulario de otro sitio no puede enviar.
- **Secretos:** la API key del LLM, las credenciales de la base de datos y la clave de firma JWT van en variables de entorno en local y en Azure Key Vault en la nube. Nunca llegan al navegador ni al repo.
- **`client_id` de Jamendo:** identifica a la aplicación y no aparece en las URLs de audio (verificado en el spike). No se trata como secreto, pero no se commitea: va en `.env` y en Key Vault. La cuota se protege con caché y rate limit.
- **Backend no expuesto:** el Container App del BFF tiene ingress interno; solo nginx puede alcanzarlo.
- **Rate limit:**
  - `/search/natural`: 20 por hora por usuario (RF-08), porque es el endpoint que cuesta dinero.
  - `/tracks/*` y `/stream`: por IP, para proteger la cuota del proveedor.
  - `/auth/*`: 10 por minuto por IP, contra la fuerza bruta.
  - **Contadores:** en memoria (Bucket4j), con 1 réplica como máximo. Se reinician al escalar a cero (aceptado).
  - **IP real:** nginx envía `X-Forwarded-For`, y Spring solo confía en ese header si viene de nginx. El ingress de Container Apps ya agrega su propio `X-Forwarded-For` antes de nginx; si nginx no lo propaga bien, todos los usuarios comparten la IP del ingress. **Pendiente de verificar en el M0.**
- **Contraseñas:** hash con Argon2id.

## 9. Observabilidad

- Logs en JSON con un `traceId` por request, generado por el backend (Micrometer Tracing, formato W3C). nginx registra su propio `$request_id` en los logs.
- Spring Boot Actuator + Micrometer para medir latencia p95 por endpoint, errores del proveedor y tokens del LLM.
- Envío de logs y métricas a Azure Application Insights.
- **Frontend:** el SDK de Application Insights para el navegador envía el tiempo del clic al evento `playing`, medido con la Performance API, para calcular el p75 de la métrica de inicio de reproducción del PRD. Hay que comprobar su peso frente al límite de 250 kB del bundle.

## 10. Testing

| Nivel | Qué se prueba | Herramienta |
| --- | --- | --- |
| Unitario | Reducer del player, servicios de dominio, validación de la salida del LLM | Vitest, JUnit 5 |
| Arquitectura | Reglas de dependencia entre módulos | Spring Modulith |
| Contrato | `JamendoAdapter` contra respuestas grabadas | WireMock |
| Integración | Repositorios y migraciones en un Postgres real | Testcontainers |
| E2E | 3 flujos: buscar y reproducir, crear playlist, búsqueda NL. En CI, con Jamendo simulado | Playwright + WireMock |
| Smoke | Tras cada deploy, una búsqueda y un `/stream` contra Jamendo real | Script en el pipeline de CD |
| Evals IA | Golden set de búsqueda NL | Script propio en CI |
| Rendimiento | Bundle inicial < 250 kB gzip; el build falla si se supera | `budgets` de Angular |
| Accesibilidad | Reglas WCAG AA en los flujos E2E | axe con Playwright |

## 11. CI/CD e infraestructura

**CI/CD (GitHub Actions)**

1. En cada PR: lint, tests unitarios, de arquitectura, de contrato y de integración, y build del frontend y del backend. Los workflows filtran por rutas (`frontend/**`, `backend/**`).
2. En cada PR: análisis de **SonarQube Cloud** con cobertura (JaCoCo en el backend, lcov de Vitest en el frontend). El Quality Gate es obligatorio para hacer merge.
3. En los PR que tocan `backend/src/main/resources/prompts/`: evals de IA.
4. En un merge a `main`: build de la imagen afectada, publicación en GitHub Container Registry y deploy en Container Apps. La autenticación con Azure usa OIDC, sin secretos de larga duración.
5. Tras el deploy: smoke test contra Jamendo real (ver §10).

- **Entornos:** uno solo, producción. Los entornos de staging y de preview por PR quedan fuera de alcance.
- **Imágenes públicas en GHCR:** no contienen secretos, y así Container Apps las descarga sin credenciales. Con imágenes privadas haría falta un token personal de GitHub, que es un secreto de larga duración.
- **Migraciones:** Flyway corre al arrancar el backend. Si una migración falla, el contenedor no arranca y sigue activa la revisión anterior.
- **Rollback:** Container Apps guarda revisiones; para volver atrás se reactiva la anterior. El procedimiento queda en el README.
- **Extensiones de PostgreSQL:** Azure solo permite instalar las extensiones listadas en el parámetro `azure.extensions`. Terraform lo configura con `azurerm_postgresql_flexible_server_configuration` (`value = "VECTOR,CITEXT"`); sin eso, la migración `V1__init.sql` falla y el backend no arranca.
- **Bootstrap de Terraform:** el Storage Account del estado lo crea, una sola vez, un script versionado en `infrastructure/bootstrap/`.

**Infraestructura en Azure (Terraform)** · [ADR-0007](adr/0007-desplegar-en-azure-con-terraform.md)

| Pieza | Servicio | Costo esperado |
| --- | --- | --- |
| Frontend + reverse proxy | Container App con nginx (ingress público) | Gratis dentro de la cuota mensual |
| Backend | Container App con Spring Boot (ingress interno, escala a cero, máximo 1 réplica) | Gratis dentro de la cuota mensual |
| Tareas programadas | Container Apps Job con cron (limpieza diaria de `refresh_token`) | Gratis dentro de la cuota mensual |
| Imágenes | GitHub Container Registry (públicas) | Gratis |
| Base de datos | Azure Database for PostgreSQL Flexible Server 18 (B1MS) + pgvector, acceso privado | Gratis 12 meses; después de pago |
| Red | VNet con el entorno de Container Apps y PostgreSQL; zona DNS privada | VNet gratis; zona DNS céntimos al mes |
| Secretos | Azure Key Vault | Céntimos al mes |
| Observabilidad | Application Insights | Gratis hasta la cuota mensual |
| Estado de Terraform | Azure Storage Account | Céntimos al mes |
| Dominio | El que asigna Container Apps (`*.azurecontainerapps.io`) | Gratis |

**nginx** ([ADR-0008](adr/0008-servir-frontend-y-api-bajo-un-mismo-origen-con-nginx.md)):

- Sirve el build de Angular con *fallback* a `index.html` para las rutas del SPA.
- Aplica compresión gzip y cabeceras de caché: `index.html` sin caché y los assets con hash con caché larga.
- Reenvía `/api/*` al FQDN interno del backend.
- Añade cabeceras de seguridad: CSP, `X-Content-Type-Options` y `Referrer-Policy`.
- La CSP debe permitir los dominios de Jamendo; si no, el navegador bloquea el audio y las imágenes. Verificado en el spike: `media-src https://*.storage.jamendo.com` (hoy `prod-1`) e `img-src https://usercontent.jamendo.com`.

**Trade-offs:**

- Container Apps escala a cero, así que el primer request tras un periodo inactivo tarda varios segundos (cold start de Spring Boot; nginx arranca en milisegundos).
- La base de datos gratuita dura 12 meses y solo aplica a cuentas nuevas; el plan B es Neon.
- Hay que configurar una alerta de presupuesto desde el primer día.

**Desarrollo local:** Docker Compose levanta PostgreSQL con pgvector y, opcionalmente, nginx. En desarrollo, el proxy de `ng serve` reenvía `/api` al backend, imitando el mismo origen.

## 12. Alternativas descartadas

| Alternativa | Por qué se descarta |
| --- | --- |
| Spotify Web API | Exige Premium, máximo 5 usuarios, endpoints recortados y sin audio completo |
| Frontend llamando directo a Jamendo | Acopla la UI al formato del proveedor, no permite caché compartida y obliga a exponer la cuota |
| Copiar el catálogo a la base de datos | Obliga a sincronizar, hace crecer la base de datos y no aporta valor |
| Hacer proxy del audio en el BFF | Multiplica el costo de egress y la latencia |
| Que el LLM elija las canciones | Alucina IDs, es caro en cada request y no se puede evaluar bien |
| Microservicios | Complejidad operativa sin beneficio para un solo desarrollador; un monolito modular basta |
| Static Web Apps con *linked backend* | Requiere el plan Standard (de pago) |
| Dominio propio con subdominios | Costo anual; nginx resuelve el mismo origen gratis |
| Servir Angular desde Spring Boot | Acopla los despliegues de frontend y backend |

## 13. Riesgos técnicos

| Riesgo | Impacto | Mitigación |
| --- | --- | --- |
| Jamendo cambia sus términos o su cuota, o suspende la aplicación | Alto | Port/adapter con Audius como plan B; caché de búsquedas |
| El costo del LLM se dispara | Medio | Rate limit, modelo pequeño, caché de consultas repetidas, alerta de gasto |
| Cold start de Container Apps | Bajo | Avisarlo en el README; evaluar imagen nativa con GraalVM |
| Fin de los 12 meses gratuitos de PostgreSQL | Medio | Alerta de presupuesto; migrar a Neon si hace falta |
| Calidad pobre de los tags de Jamendo (confirmado: pocos tags de estado de ánimo) | Medio | Medir con evals; enriquecer el texto que se embebe |
| Configuración incorrecta de nginx (rutas, caché, cabeceras) | Bajo | Test E2E contra la imagen real de nginx en CI |

## 14. ADRs

Cada ADR va en `docs/adr/NNNN-titulo.md`. Un ADR aceptado no se edita: si la decisión cambia, se escribe uno nuevo que lo reemplaza.

| ADR | Decisión | Estado |
| --- | --- | --- |
| [0001](adr/0001-usar-jamendo-detras-de-un-port-musicprovider.md) | Jamendo como proveedor inicial, detrás de un port `MusicProvider` | Aceptado |
| [0002](adr/0002-usar-un-monorepo.md) | Monorepo con `frontend/`, `backend/`, `infrastructure/` y `docs/` | Aceptado |
| [0003](adr/0003-usar-un-bff-en-spring-boot.md) | BFF en Spring Boot en vez de llamar a la API desde el frontend | Aceptado |
| [0004](adr/0004-organizar-el-backend-como-monolito-modular.md) | Monolito modular por features (`catalog`, `auth`, `playlists`, `history`, `ai`) | Aceptado |
| [0005](adr/0005-autenticar-con-jwt-corto-y-refresh-en-cookie.md) | Autenticación con JWT corto + refresh en cookie `httpOnly` | Aceptado |
| [0006](adr/0006-elegir-proveedor-de-llm-y-embeddings.md) | Proveedor de LLM y de embeddings | En evaluación (M3) |
| [0007](adr/0007-desplegar-en-azure-con-terraform.md) | Azure Container Apps como plataforma de despliegue, con Terraform | Propuesto |
| [0008](adr/0008-servir-frontend-y-api-bajo-un-mismo-origen-con-nginx.md) | nginx sirve el frontend y hace de proxy de la API bajo un mismo origen | Aceptado |

Plantilla:

```markdown
# ADR-NNNN: <título en imperativo>

- Estado: Propuesto | Aceptado | Reemplazado por ADR-XXXX
- Fecha: AAAA-MM-DD

## Contexto
Qué problema o fuerza obliga a decidir.

## Decisión
Qué se decidió, en una o dos frases.

## Alternativas consideradas
- Opción A: pros / contras
- Opción B: pros / contras

## Consecuencias
Qué se gana, qué se pierde y qué queda más difícil a partir de ahora.
```

## 15. Preguntas abiertas

**Requieren verificación (spike del M0):**

- [x] ¿Cuál es la cuota real de Jamendo? No hay cuota publicada; uso no comercial gratuito; contacto por encima de 500 000 llamadas (§2).
- [ ] ¿Los términos de Jamendo permiten usar sus metadatos para IA (embeddings)? No lo mencionan; se consultará a Jamendo.
- [x] ¿La URL de audio incluye el `client_id`? No; `from` es un token opaco (§5).
- [x] ¿Jamendo devuelve siempre la duración? Sí, en el 100 % de 1 000 tracks.
- [x] ¿Permite filtrar por instrumental y por velocidad? Sí: `vocalinstrumental` y `speed` con 5 valores; faltan en el 4–11 % de los tracks (§7).
- [x] ¿Permite ordenar por popularidad semanal? Sí: `order=popularity_week`.
- [ ] ¿La cuenta de Azure es elegible para los 12 meses gratuitos de PostgreSQL B1MS?
- [x] ¿Devuelve siempre la URL de licencia? Sí, en el 100 %: `license_url` es `NOT NULL`.
- [x] ¿Qué dominios usa para el audio y las portadas? `prod-1.storage.jamendo.com` y `usercontent.jamendo.com` (§11).
- [ ] ¿Llega la IP real del cliente a Spring a través del ingress de Container Apps y de nginx? Define el rate limit por IP.

**En evaluación (antes del M3, ver ADR-0006):**

- [ ] ¿Qué LLM y qué modelo de embeddings usar? Comparar costo por cada 1 000 consultas, latencia y soporte de function calling.
- [ ] ¿Embeddings con un modelo local o con una API? El primero no cuesta por uso, pero complica el deploy.

### Decisiones tomadas en esta revisión

| Pregunta | Decisión |
| --- | --- |
| Cookie de refresh entre dominios | nginx sirve frontend y API bajo un mismo origen (ADR-0008) |
| Identificador público de un track | ID compuesto `{provider}:{externalId}` |
| `/stream` y el `client_id` | `/stream` público con rate limit; la URL de audio no expone el `client_id` (spike) |
| Atribución (términos de Jamendo) | Enlace a la página de cada canción (`share_url`) y Jamendo como proveedor (RF-10) |
| `license_url` | `NOT NULL`: presente en el 100 % de 1 000 tracks |
| URL de audio | No se guarda; `/stream` la obtiene del proveedor |
| Velocidad en la búsqueda con IA | Los 5 valores de Jamendo; filtro opcional |
| DTO y tabla desalineados | `track_reference` añade `album_name` y `tags`; DTO con `imageUrl` y `licenseUrl` |
| Refresh tokens | Tabla `refresh_token` con hash, familia y revocación |
| Reordenar y borrar en playlists | Entradas con ID propio y endpoints por `entryId` |
| Máquina de estados incompleta | Añadidos `PREVIOUS`, `SEEK`, `NEXT` desde `paused` y salidas de `error` |
| Dependencias entre módulos | Cada módulo es dueño de sus tablas; acceso solo por interfaces |
| PostgreSQL en Azure | Versión 18 GA en Flexible Server; `uuidv7()` nativo |
| Angular zoneless + signals | Sí, desde el inicio |
| Vigencia de la sesión | Expiración deslizante de 7 días en el refresh token |
| Duplicados en playlists | Los detecta el backend: 409 y reenvío con `allowDuplicate: true` |
| Regla de escucha (RF-07) | La aplica el backend al recibir `/play-events` |
| Módulo del historial | Nuevo módulo `history`, dueño de `play_event` |
| Caché de búsquedas | En memoria (Caffeine), por instancia; se pierde al escalar a cero |
| Secretos en Azure | Key Vault inyecta variables de entorno en Container Apps (managed identity) |
| Posiciones en playlists | Se permiten huecos; no se compactan al borrar |
| Crecimiento de `refresh_token` | Container Apps Job con cron diario (no `@Scheduled`, por el escalado a cero) |
| Paginación de historial y recomendaciones | Sin paginación: 50 y 10 fijos, según el PRD |
| Posición al agregar a una playlist | Siempre al final; se mueve con `PATCH` |
| Acceso a recursos de otro usuario | 404 en vez de 403 |
| Errores de la API | Tabla única de códigos en el §5 |
| Avance automático y fin de cola | `TRACK_ENDED` carga la siguiente; en la última, `ended` |
| Error a mitad de canción | Transición `playing → error` |
| Evento `STOP` | Eliminado: no corresponde a ningún RF |
| Estado del player | Un solo tipo en TypeScript con `queue` e `index`; sin snippet en Java |
| Esquema de la búsqueda con IA | Solo filtros que el proveedor soporte; tags desde `backend/src/main/resources/prompts/allowed-tags.json` |
| Candidatos para recomendar | Dos fases: candidatos del proveedor por tags del historial y ranking con pgvector |
| Vector del usuario | Promedio simple de las últimas 50 escuchas |
| Embeddings del historial | Se generan al pedir recomendaciones, solo los que faltan |
| Caché de recomendaciones | Sin caché; se calculan en cada request |
| Contadores del rate limit | En memoria (Bucket4j), 1 réplica; IP real vía `X-Forwarded-For` desde nginx |
| Sesión al recargar | El frontend llama a `/auth/refresh` al arrancar |
| Fuerza bruta en `/auth/*` | Rate limit de 10 por minuto por IP |
| Origen del `traceId` | Lo genera el backend; nginx registra su `$request_id` |
| E2E en CI | Con Jamendo simulado; smoke test contra Jamendo real tras el deploy |
| Entornos | Solo producción |
| Imágenes de contenedor | Públicas en GHCR, sin credenciales |
| Migraciones | Flyway al arrancar el backend |
| Rollback | Reactivar la revisión anterior de Container Apps |
| Estado de Terraform | Storage Account creado por un script de bootstrap |
| Verificación de módulos | Spring Modulith (ADR-0004) |
| Red de PostgreSQL | VNet con acceso privado (ADR-0007) |
| Extensiones de PostgreSQL | `azure.extensions = VECTOR,CITEXT` configurado por Terraform |
| Tareas programadas | Container Apps Job con cron, no `@Scheduled` |
| Cambio de track en el player | Cambiar `src` e ignorar eventos de cargas viejas; no `AbortController` |
| Escucha al cerrar la pestaña | `fetch` con `keepalive: true` |
| Login desde una acción | Modal; la acción continúa al terminar |
| Hash de contraseñas | Argon2id |

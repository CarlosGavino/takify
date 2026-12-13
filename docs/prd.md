# PRD — Takify

| Campo | Valor |
| --- | --- |
| Tipo | Product Requirements Document |
| Estado | Borrador |
| Versión | 0.4 |
| Autor | Carlos Gavino |
| Fecha | 2026-12-12 |
| Documento técnico | [Design Doc](design-doc.md) |

> Este documento define **qué** se construye y **por qué**. El **cómo** está en el [Design Doc](design-doc.md).

## 1. Resumen

Takify es una aplicación web de música que permite buscar y escuchar canciones completas con licencia libre, organizarlas en playlists y descubrir música nueva mediante búsqueda en lenguaje natural y recomendaciones personalizadas con inteligencia artificial.

El nombre combina **Taki** (quechua: canto, canción) con el sufijo **-ify**. La identidad andina es parte del nombre y la marca, no del alcance funcional.

## 2. Contexto y propósito

**Problema.** Para encontrar música para un momento concreto ("para concentrarme", "algo tranquilo, sin voz") hay que conocer títulos, artistas o géneros. Las plataformas de música libre buscan por texto y etiquetas, no por intención.

**Propuesta.** Una plataforma web de música con licencia libre donde se busca describiendo lo que se quiere escuchar y se reciben recomendaciones según lo que se escucha.

**Propósito del proyecto.** Aprender y pulir desarrollo fullstack construyendo un producto completo: backend, persistencia, seguridad, infraestructura en la nube e IA aplicada.

**Contexto.** Es la evolución de un reproductor anterior con tres MP3 locales, sin backend ni pruebas.

## 3. Usuarios

| Persona | Descripción | Qué necesita |
| --- | --- | --- |
| **Oyente** | Persona que quiere escuchar música mientras trabaja o estudia y descubrir artistas nuevos. | Encontrar música rápido, escucharla sin cortes, guardar lo que le gusta y recibir sugerencias acertadas. |

## 4. Objetivos y no-objetivos

### Objetivos

- **O1.** Reproducir canciones completas con un reproductor fiable: cola, siguiente, anterior y controles del sistema operativo.
- **O2.** Permitir que cada usuario gestione sus playlists y conserve su historial de escucha.
- **O3.** Buscar música describiendo lo que se quiere en lenguaje natural (por ejemplo, "algo tranquilo para programar, sin voz").
- **O4.** Recomendar canciones según el historial de cada usuario.
- **O5.** Tener una demo pública desplegada desde el M0.

### Objetivos de aprendizaje

- **A1.** Backend con Spring Boot como monolito modular, y PostgreSQL con migraciones.
- **A2.** Autenticación segura: JWT, refresh tokens con rotación, cookies.
- **A3.** Estado complejo en Angular: máquina de estados con signals.
- **A4.** CI/CD e infraestructura como código en Azure con Terraform.
- **A5.** IA aplicada con evaluación: LLM, embeddings y pgvector.
- **A6.** Testing en todos los niveles: unitario, contrato, integración, E2E.

### No-objetivos

- Catálogo comercial o integración con Spotify.
- Funcionalidades específicas de música andina (la identidad andina es solo de marca).
- Apps móviles nativas (a lo sumo, una PWA).
- Monetización, pagos o planes de suscripción.
- Funciones sociales: seguidores, comentarios, compartir.
- Subida de música propia por los usuarios.

## 5. Métricas de éxito

| Métrica | Objetivo | Cómo se mide |
| --- | --- | --- |
| Demo pública | URL activa desde el M0 | Pipeline de despliegue en verde |
| Calidad | CI en verde en `main`; Quality Gate de SonarQube Cloud aprobado; cobertura ≥ 70 % en dominio | GitHub Actions + SonarQube Cloud |
| Inicio de reproducción | Del clic al evento `playing`, p75 < 2 s | Performance API en el navegador, enviada a Application Insights |
| Latencia de búsqueda NL | p95 < 2,5 s | Métricas del backend |
| Precisión de búsqueda NL | ≥ 80 % de casos del golden set | Evals en CI |
| Costo de IA | < 5 USD al mes | Tokens registrados por request |
| Costo de infraestructura | Dentro de los planes gratuitos de Azure | Alerta de presupuesto en Azure |

## 6. Alcance por milestone

Cada milestone es un incremento vertical demostrable y termina en un **gate** verificable. No se empieza el siguiente sin pasar el anterior.

| Milestone | Duración estimada | Incluye | Gate | Aprendizaje |
| --- | --- | --- | --- | --- |
| **M0 · Fundaciones** | ≈ 2 semanas | Spike de Jamendo, monorepo, CI con SonarQube, Terraform en Azure, CD | Preguntas del spike respondidas y un track suena en la URL pública, desplegado por CD | A4, A6 |
| **M1 · Player** | ≈ 3 semanas | RF-01, RF-02, RF-03, RF-04, RF-10 | E2E de buscar y reproducir en verde | A3, A6 |
| **M2 · Cuentas y playlists** | ≈ 3 semanas | RF-05, RF-06, RF-07 | Tests de integración en verde | A1, A2, A6 |
| **M3 · Búsqueda con IA** | ≈ 2 semanas | RF-08 | Evals ≥ 80 % y costo < 5 USD/mes | A5, A6 |
| **M4 · Para ti** | ≈ 2 semanas | RF-09 | Criterios de RF-09 verificados con tests | A5 |

```mermaid
flowchart LR
  M0["M0 · Fundaciones"] --> G0{{"Spike resuelto<br/>y skeleton desplegado"}}
  G0 --> M1["M1 · Player"] --> G1{{"E2E buscar<br/>y reproducir"}}
  G1 --> M2["M2 · Cuentas y playlists"] --> G2{{"Integración<br/>en verde"}}
  G2 --> M3["M3 · Búsqueda con IA"] --> G3{{"Evals ≥ 80 %<br/>y costo < 5 USD"}}
  G3 --> M4["M4 · Para ti"] --> G4{{"Criterios<br/>RF-09 verificados"}}
```

## 7. Requisitos funcionales e historias de usuario

Prioridad MoSCoW: **Must** (imprescindible), **Should** (importante), **Could** (deseable), **Won't** (fuera de esta versión).

### Épica E0 — Fundaciones técnicas (M0)

Habilitadores técnicos que no son historias de usuario, pero sin los cuales no hay demo: verificación de proveedores (spike), inicialización de frontend y backend, entorno local, CI con SonarQube Cloud, infraestructura en Azure con Terraform, despliegue continuo y observabilidad base. Sus tareas se detallan en el backlog a partir del [Design Doc](design-doc.md).

### Épica E1 — Catálogo y búsqueda (M1)

**RF-01 · Buscar canciones por texto y por tags** · Must

> Como oyente, quiero buscar canciones por título, artista o etiqueta para encontrar rápidamente lo que quiero escuchar.

- [ ] Al escribir un término y confirmar, se muestran resultados con título, artista, duración y portada.
- [ ] Se puede filtrar por una o más etiquetas (género, estado de ánimo, instrumental).
- [ ] Los resultados se cargan por páginas, sin bloquear la interfaz.
- [ ] Si no hay resultados, se muestra un mensaje claro.
- [ ] Si el proveedor no responde en 5 s o devuelve un error:
  - se muestra "No pudimos buscar ahora" con un botón "Reintentar";
  - la canción que estaba sonando sigue sonando.

**RF-10 · Atribución** · Must

> Como oyente, quiero ver el artista, la licencia y el origen de cada canción para saber de dónde viene y cómo puedo usarla.

- [ ] Cada canción muestra el artista y un enlace a su licencia Creative Commons.
- [ ] Cada canción enlaza a su página en el proveedor (Jamendo).
- [ ] La aplicación indica que la música la provee Jamendo.

### Épica E2 — Reproductor (M1)

**RF-02 · Controles de reproducción** · Must

> Como oyente, quiero reproducir, pausar, avanzar, retroceder y moverme dentro de una canción para controlar lo que escucho.

- [ ] Al pulsar una canción, empieza a sonar completa (no un preview).
- [ ] Puedo pausar y reanudar desde la misma posición.
- [ ] La barra de progreso muestra el tiempo actual y la duración, y permite saltar a otro punto; en pausa salta y sigue en pausa.
- [ ] "Siguiente" pasa a la próxima de la cola; en la última, el reproductor se detiene.
- [ ] "Anterior", con más de 3 s sonando: vuelve a 0:00 sin cambiar de estado.
- [ ] "Anterior", con 3 s o menos: pasa a la anterior de la cola; si no hay, vuelve a 0:00.
- [ ] "Anterior" y "Siguiente" siguen el orden de la cola, no el historial.
- [ ] Si cambio de canción mientras otra carga, solo suena la última elegida.
- [ ] Si una canción falla, se muestra el error y puedo reintentar o pasar a la siguiente.

**RF-03 · Cola de reproducción** · Must

> Como oyente, quiero una cola de canciones para escuchar sin interrupciones.

- [ ] Al reproducir desde una lista, la cola se reemplaza por la lista completa y empieza a sonar la canción elegida; "Anterior" puede volver a las canciones previas de la lista.
- [ ] Al terminar una canción, empieza la siguiente sin acción del usuario.
- [ ] La siguiente canción empieza en menos de 1 s tras terminar la actual (se precarga).
- [ ] Al terminar la última canción, el reproductor queda detenido.

**RF-04 · Controles desde el sistema operativo** · Should

> Como oyente, quiero controlar la música desde el teclado multimedia, la pantalla de bloqueo o los auriculares, sin volver a la pestaña.

- [ ] Reproducir, pausar, siguiente y anterior funcionan desde los controles del sistema.
- [ ] El sistema muestra título, artista y portada de la canción actual.

### Épica E3 — Cuentas de usuario (M2)

**RF-05 · Registro e inicio de sesión** · Must

> Como oyente, quiero crear una cuenta e iniciar sesión para conservar mis playlists y mi historial.

- [ ] Puedo registrarme con email y contraseña de al menos 8 caracteres.
- [ ] No se puede registrar dos veces el mismo email, sin importar mayúsculas o minúsculas.
- [ ] Puedo iniciar y cerrar sesión.
- [ ] La sesión se mantiene al recargar la página, hasta que la cierre o expire (7 días).
- [ ] Sin sesión puedo buscar y escuchar, pero no crear playlists ni usar la búsqueda con IA.
- [ ] Si una acción pide iniciar sesión, al terminar el login la acción se completa.

### Épica E4 — Playlists (M2)

**RF-06 · Gestión de playlists** · Must

> Como oyente, quiero crear playlists y organizar sus canciones para escuchar mi música en el orden que prefiero.

- [ ] Puedo crear, renombrar y borrar mis playlists; el nombre no puede estar vacío (máx. 100 caracteres).
- [ ] Puedo agregar una canción a una playlist desde los resultados o desde el reproductor.
- [ ] Si agrego una canción que ya está en la playlist, se avisa y puedo elegir "Agregar igual" o "No agregar".
- [ ] Puedo quitar una entrada concreta y reordenar; el orden se conserva.
- [ ] Solo yo puedo ver y modificar mis playlists.
- [ ] Al borrar una playlist se pide confirmación.

### Épica E5 — Historial (M2)

**RF-07 · Historial de escucha** · Must

> Como oyente, quiero que se registre lo que escucho para recibir mejores recomendaciones y volver a canciones recientes.

- [ ] Cuenta como escucha haber oído ≥ 30 s o ≥ 50 % de la canción, lo que ocurra primero.
- [ ] Cada escucha se registra con la canción, la fecha y los segundos escuchados.
- [ ] Puedo ver mis 50 canciones escuchadas más recientes; si escuché una varias veces, aparece una sola vez.
- [ ] El historial solo se registra con sesión iniciada.

### Épica E6 — Búsqueda con IA (M3)

**RF-08 · Búsqueda en lenguaje natural** · Must

> Como oyente, quiero describir con mis palabras qué quiero escuchar y obtener canciones que encajen.

- [ ] Requiere sesión iniciada.
- [ ] Puedo escribir una descripción libre.
- [ ] Se muestran canciones del catálogo real.
- [ ] Se muestran los filtros que se aplicaron.
- [ ] Si la IA falla o tarda más de 3 s, se hace una búsqueda normal por texto y se avisa.
- [ ] Máximo 20 búsquedas por hora por usuario; al superarlo, se avisa cuándo vuelve a estar disponible.

### Épica E7 — Recomendaciones (M4)

**RF-09 · Recomendaciones "Para ti"** · Must

> Como oyente, quiero una sección con canciones recomendadas según lo que escucho para descubrir música nueva.

- [ ] Requiere sesión; sin sesión se invita a iniciar sesión.
- [ ] Con historial, se muestran 10 canciones que no escuché en los últimos 30 días.
- [ ] Sin historial, se muestran canciones populares del proveedor.
- [ ] Tras 5 escuchas nuevas, la lista cambia en al menos una canción.

### Fuera de esta versión (Won't)

| Idea | Motivo |
| --- | --- |
| PWA con caché offline | Fuera de esta versión; se puede reconsiderar después del M4 |
| Compartir playlists | Funciones sociales fuera de alcance |
| Playlists colaborativas | Funciones sociales fuera de alcance |
| Recuperación de contraseña | Requiere un servicio de email |
| Verificación de email | Requiere un servicio de email |

## 8. Requisitos no funcionales

| Atributo | Requisito |
| --- | --- |
| Seguridad | Los secretos (API key del LLM, credenciales de base de datos, claves de firma) nunca llegan al navegador. La cuota del proveedor de música se protege con caché y límites de uso. |
| Disponibilidad | Si el proveedor de música o el LLM fallan, la aplicación degrada sin romperse. |
| Rendimiento | Búsquedas cacheadas; bundle inicial del frontend < 250 kB gzip. |
| Mantenibilidad | El proveedor de música se puede cambiar sin afectar a la interfaz ni a las reglas de negocio. |
| Accesibilidad | Toda la app operable con teclado; contraste WCAG AA. |
| Costo | Infraestructura en planes gratuitos de Azure; IA < 5 USD al mes. |
| Licencias | Se cumplen los términos de Jamendo: artista, licencia CC y enlace a la página de cada canción; Jamendo aparece como proveedor; la app no se presenta como oficial de Jamendo. |
| Privacidad | Contraseñas almacenadas con hash; el usuario solo accede a sus propios datos. |

## 9. Flujos principales

**Buscar y escuchar (M1)**

```mermaid
flowchart LR
  A[Abrir Takify] --> B[Buscar canción] --> C[Ver resultados] --> D[Pulsar canción] --> E[Suena y se llena la cola]
```

**Guardar en una playlist (M2)**

```mermaid
flowchart LR
  A[Escuchar canción] --> B{¿Sesión iniciada?}
  B -- No --> C[Iniciar sesión o registrarse] --> D
  B -- Sí --> D[Agregar a playlist] --> E[Elegir o crear playlist] --> F[Canción guardada]
```

**Búsqueda con IA (M3)**

```mermaid
flowchart LR
  A[Describir lo que quiero escuchar] --> B[La IA interpreta la petición] --> C{¿Respuesta válida a tiempo?}
  C -- Sí --> D[Resultados + filtros aplicados]
  C -- No --> E[Búsqueda normal por texto + aviso]
```

## 10. Supuestos y dependencias

- **Proveedor de música:** Jamendo (catálogo Creative Commons con streaming completo); Audius como plan B. Ver ADR-0001.
- Los términos de Jamendo permiten el uso no comercial gratuito. No publican una cuota: piden contactarlos por encima de 500 000 llamadas y pueden limitar o suspender aplicaciones. **Confirmado en el spike del M0.**
- Los términos del proveedor permiten generar embeddings a partir de sus metadatos. **Pendiente de confirmar:** los términos no lo mencionan; se consultará a Jamendo.
- Hay un proveedor de LLM y de embeddings dentro del presupuesto de 5 USD al mes. Ver ADR-0006.
- Los planes gratuitos de Azure cubren el frontend y el backend sin necesidad de dominio propio. La base de datos gratuita en Azure dura 12 meses y solo aplica a cuentas nuevas.

## 11. Riesgos de producto

| Riesgo | Impacto | Mitigación |
| --- | --- | --- |
| El proveedor de música cambia sus términos o su cuota, o suspende la aplicación | Alto | Proveedor intercambiable; plan B con Audius; caché de búsquedas |
| El costo del LLM se dispara | Medio | Límite de uso, modelo pequeño, caché, alerta de gasto |
| El alcance crece y el proyecto se abandona | Alto | No-objetivos explícitos; cada milestone es demostrable por sí solo |
| Los tags del proveedor son de baja calidad (confirmado en el spike: pocos tags de estado de ánimo) | Medio | Medir con evals; enriquecer el texto que se embebe |
| Cold start del hosting gratuito | Bajo | Avisarlo en el README |
| Vence la base de datos gratuita de Azure (12 meses) | Medio | Anotar la fecha de vencimiento; plan de migración o presupuesto definido |
| La curva de aprendizaje de Terraform y Azure retrasa el M0 | Alto | Timebox a la infraestructura del M0; si no avanza, desplegar manualmente y automatizar después |

## 12. Preguntas abiertas

- [ ] ¿Los términos de Jamendo permiten usar sus metadatos para IA (embeddings)? No lo mencionan; se consultará a Jamendo.

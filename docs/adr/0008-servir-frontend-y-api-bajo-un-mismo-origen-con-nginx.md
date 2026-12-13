# ADR-0008: Servir el frontend y la API bajo un mismo origen con nginx

- Estado: Aceptado
- Fecha: 2026-12-12

## Contexto

La autenticación usa un refresh token en una cookie `SameSite=Strict` ([ADR-0005](0005-autenticar-con-jwt-corto-y-refresh-en-cookie.md)). El navegador solo envía esa cookie si el frontend y la API pertenecen al mismo sitio.

Los dominios por defecto de Azure (`*.azurestaticapps.net`, `*.azurecontainerapps.io`) cuentan como sitios distintos para cada aplicación. Además, la infraestructura debe mantenerse en planes gratuitos ([ADR-0007](0007-desplegar-en-azure-con-terraform.md)).

## Decisión

Desplegar un **Container App con nginx** como única entrada pública:

- Sirve los archivos estáticos del build de Angular en `/`, con *fallback* a `index.html`.
- Reenvía `/api/*` al Container App del backend, que tiene **ingress interno** y no es accesible desde internet.

El navegador ve un único origen, así que la cookie funciona con `SameSite=Strict` y no hace falta CORS.

## Alternativas consideradas

- **Static Web Apps con *linked backend***
  - Pros: CDN global; proxy de `/api` gestionado por Azure.
  - Contras: enlazar un backend propio exige el plan Standard, de pago ([documentación](https://learn.microsoft.com/azure/static-web-apps/apis-container-apps)).
- **Dominio propio con subdominios (`takify.x` y `api.takify.x`)**
  - Pros: mismo sitio sin proxy; URLs propias.
  - Contras: unos 10–15 USD al año; sigue haciendo falta CORS.
- **Cookie con `SameSite=None`**
  - Pros: funciona entre dominios distintos sin infraestructura extra.
  - Contras: Safari y Firefox bloquean las cookies de terceros; obliga a protegerse más contra CSRF.
- **Servir Angular desde Spring Boot**
  - Pros: un solo contenedor.
  - Contras: acopla los despliegues; cada cambio del frontend obliga a redesplegar el backend.

## Consecuencias

- Costo cero: sin dominio y sin plan Standard.
- El backend deja de estar expuesto a internet; solo recibe tráfico desde nginx.
- Sin CORS ni configuración de cookies cross-site.
- Frontend y backend siguen siendo dos imágenes con despliegues independientes.
- Hay que mantener un `nginx.conf`:
  - *Fallback* del SPA y proxy de `/api`.
  - Compresión gzip y cabeceras de caché.
  - Cabeceras de seguridad.
  - Header `X-Forwarded-For`, para que el rate limit por IP del backend vea la IP real del usuario.
- Se pierde la CDN global de Static Web Apps. Para el tráfico de un proyecto personal es irrelevante.
- Si más adelante se compra un dominio, se apunta al Container App de nginx sin cambiar nada más.

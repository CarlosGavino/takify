# ADR-0005: Autenticar con un JWT de acceso corto y un refresh token en cookie `httpOnly`

- Estado: Aceptado
- Fecha: 2026-12-12

## Contexto

Desde el M2, los usuarios se registran e inician sesión (RF-05), y la sesión debe mantenerse al recargar la página. Takify es una SPA con un BFF propio. Guardar tokens en `localStorage` los expone a cualquier ataque XSS.

## Decisión

Usar **Spring Security** con:

- Un **JWT de acceso** de vida corta (15 minutos), mantenido en memoria en el frontend y enviado en el header `Authorization`.
- Un **refresh token** en una cookie `httpOnly`, `Secure`, `SameSite=Strict` y `Path=/api/v1/auth`. Rota en cada uso y se guarda en la tabla `refresh_token` como hash, con un `family_id` para detectar reutilización: si llega un token ya revocado, se revoca toda la familia.

## Alternativas consideradas

- **Sesión de servidor con cookie (Spring Session)**
  - Pros: modelo más simple; revocación inmediata.
  - Contras: estado en el servidor; necesita almacenamiento compartido si se escala a varias réplicas.
- **Proveedor de identidad externo (Microsoft Entra ID, Auth0, Keycloak)**
  - Pros: no se gestionan contraseñas; login social.
  - Contras: dependencia externa, más configuración y menos aprendizaje de Spring Security.
- **JWT en `localStorage`**
  - Pros: simple.
  - Contras: expuesto a XSS.

## Consecuencias

- El token de acceso nunca se persiste en el navegador.
- Se añade la tabla `refresh_token` al modelo de datos y el endpoint `/auth/logout` para revocar la sesión.
- **Vigencia deslizante:** cada refresh emite un token que vence a los 7 días. Sin actividad durante 7 días, la sesión expira.
- **Recarga de página:** el access token se pierde al recargar. Al arrancar, el frontend llama a `/auth/refresh`: si responde OK hay sesión; si no, el usuario entra como anónimo.
- **Limpieza:** la rotación crea una fila por refresh. Un job diario borra los tokens vencidos o revocados hace más de 7 días.
- **Restricción de despliegue:** con `SameSite=Strict`, frontend y API deben compartir sitio. Se resuelve sirviendo ambos bajo un mismo origen con nginx ([ADR-0008](0008-servir-frontend-y-api-bajo-un-mismo-origen-con-nginx.md)).
- **CSRF:** `SameSite=Strict` impide que otro sitio envíe la cookie. Además, `/auth/refresh` y `/auth/logout` exigen `Content-Type: application/json`, que un formulario de otro sitio no puede enviar.

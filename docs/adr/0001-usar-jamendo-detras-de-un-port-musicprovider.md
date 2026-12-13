# ADR-0001: Usar Jamendo como proveedor de música detrás de un port `MusicProvider`

- Estado: Aceptado
- Fecha: 2026-12-12

## Contexto

Takify necesita un catálogo musical con audio completo y reproducible legalmente en un reproductor propio (RF-01, RF-02). No se quiere alojar audio ni mantener un catálogo propio (ver no-objetivos del [PRD](../prd.md)).

Los proveedores externos pueden cambiar sus términos, cuotas o endpoints en cualquier momento, como ocurrió con Spotify en febrero de 2026.

## Decisión

Usar **Jamendo** como proveedor inicial, accedido solo a través de un port de dominio `MusicProvider` con un adapter `JamendoAdapter`. El dominio y el frontend trabajan con DTOs propios y nunca con el formato del proveedor.

## Alternativas consideradas

- **Spotify Web API**
  - Pros: catálogo comercial completo y conocido.
  - Contras: Development Mode exige Premium, permite un solo Client ID y máximo cinco usuarios, recorta endpoints y no entrega el audio completo.
- **Audius**
  - Pros: API gratuita, permite streaming completo.
  - Contras: catálogo y metadatos menos homogéneos. Queda como **plan B**, implementable como un segundo adapter del mismo port.
- **Integrar Jamendo sin port (llamadas directas desde los servicios)**
  - Pros: menos código al inicio.
  - Contras: acopla el dominio al proveedor; cambiar de proveedor obligaría a reescribir servicios y DTOs.

## Consecuencias

- Se gana libertad para cambiar de proveedor sin tocar el dominio ni el frontend.
- Se gana un punto único para la caché y para los tests de contrato con WireMock.
- Se asume una capa extra de mapeo entre el formato de Jamendo y los DTOs propios.
- El catálogo es Creative Commons: hay que mostrar artista y licencia de cada track (RF-10).
- El `client_id` de Jamendo identifica a la aplicación y puede aparecer en las URLs de audio que recibe el navegador. No se trata como secreto; la cuota se protege con caché y rate limit.
- **Pendiente de verificar:** las preguntas del spike del M0 están en el §15 del [Design Doc](../design-doc.md).

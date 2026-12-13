# ADR-0003: Usar un BFF en Spring Boot entre el frontend y los servicios externos

- Estado: Aceptado
- Fecha: 2026-12-12

## Contexto

El frontend necesita datos del proveedor de música y, desde el M3, de un LLM. El LLM requiere una API key que nunca debe llegar al navegador (requisito no funcional de seguridad del [PRD](../prd.md)), y la cuota del proveedor de música debe protegerse con caché y rate limit. Además, la aplicación necesita caché, control de costos y la capacidad de cambiar de proveedor.

## Decisión

El frontend solo habla con un **BFF (Backend for Frontend) en Spring Boot**, expuesto en `/api/v1` a través de nginx ([ADR-0008](0008-servir-frontend-y-api-bajo-un-mismo-origen-con-nginx.md)). El BFF es el único componente que conoce los secretos y los proveedores externos, y entrega DTOs propios definidos en OpenAPI.

## Alternativas consideradas

- **Frontend llamando directamente a Jamendo**
  - Pros: sin backend para el M1; menos latencia.
  - Contras: impide la caché compartida, deja la cuota del proveedor sin protección y acopla la interfaz al formato del proveedor.
- **Funciones serverless como proxy**
  - Pros: costo casi nulo y sin servidor que mantener.
  - Contras: dispersa la lógica; igualmente hace falta un backend para usuarios, playlists e IA.

## Consecuencias

- Los secretos quedan solo en el servidor (variables de entorno y Azure Key Vault).
- Se pueden aplicar caché, rate limit y degradación elegante en un solo lugar.
- El frontend depende de un contrato estable (API-first con OpenAPI).
- El BFF añade un salto de red. El audio no pasa por él: `/stream` redirige con un 302 al proveedor.
- Hay que operar y desplegar un backend desde el M0.

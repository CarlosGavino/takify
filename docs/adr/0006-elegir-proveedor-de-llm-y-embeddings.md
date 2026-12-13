# ADR-0006: Elegir el proveedor de LLM y de embeddings

- Estado: En evaluación (se decide antes de iniciar el M3)
- Fecha: 2026-12-09

## Contexto

La búsqueda en lenguaje natural (RF-08) necesita un LLM con function calling y salida JSON estricta. Las recomendaciones (RF-09) necesitan un modelo de embeddings. El presupuesto de IA es menor a 5 USD al mes, y la latencia p95 de la búsqueda debe ser menor a 2,5 s (ver métricas del [PRD](../prd.md)).

La dimensión del modelo de embeddings fija la dimensión del índice en pgvector.

## Decisión

Pendiente. Se decidirá comparando las opciones con estos criterios:

| Criterio | Cómo se mide |
| --- | --- |
| Costo | USD por cada 1 000 búsquedas y por embeber tracks de recomendaciones (~100 por usuario nuevo: hasta 50 del historial y hasta 50 candidatos) |
| Latencia | p95 de una llamada con function calling |
| Calidad | Resultado en el golden set de evals |
| Salida estructurada | Soporte de function calling o JSON schema estricto |
| Operación | Complejidad de despliegue en Azure Container Apps |

## Alternativas consideradas

- **Azure OpenAI (Microsoft Foundry)**
  - Pros: mismo ecosistema que el despliegue; refuerza el aprendizaje de Azure.
  - Contras: de pago desde la primera llamada.
- **API de un proveedor de LLM externo**
  - Pros: modelos pequeños y baratos con buena salida estructurada.
  - Contras: otra cuenta y otro secreto que gestionar.
- **Embeddings con un modelo local (por ejemplo, `all-MiniLM-L6-v2` con sentence-transformers)**
  - Pros: sin costo por uso.
  - Contras: necesita un runtime adicional (Python u ONNX en Java), más memoria y un despliegue más complejo.

## Consecuencias

Se completarán al tomar la decisión. Cambiar de modelo de embeddings implica reembeber los tracks; el esquema ya lo soporta (PK `track_id, model` e índice parcial por modelo).

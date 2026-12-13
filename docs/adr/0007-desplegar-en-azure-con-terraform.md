# ADR-0007: Desplegar en Azure Container Apps con infraestructura definida en Terraform

- Estado: Propuesto
- Fecha: 2026-12-09

## Contexto

Takify debe tener una demo pública desde el M0 y mantener la infraestructura dentro de los planes gratuitos (requisitos de costo del [PRD](../prd.md)). Uno de los objetivos del proyecto es aprender Azure e infraestructura como código.

## Decisión

Desplegar en **Azure**, con toda la infraestructura definida en **Terraform** y aplicada desde GitHub Actions con autenticación federada (OIDC):

| Pieza | Servicio |
| --- | --- |
| Frontend + reverse proxy | Container App con nginx, ingress público ([ADR-0008](0008-servir-frontend-y-api-bajo-un-mismo-origen-con-nginx.md)) |
| Backend | Container App con Spring Boot, ingress interno, plan de consumo con escala a cero y máximo 1 réplica |
| Tareas programadas | Container Apps Job con cron (limpieza diaria de `refresh_token`) |
| Imágenes Docker | GitHub Container Registry, imágenes públicas |
| Base de datos | Azure Database for PostgreSQL Flexible Server 18 (B1MS) con pgvector |
| Red | VNet: el entorno de Container Apps y PostgreSQL (acceso privado) en la misma red, con zona DNS privada |
| Secretos | Azure Key Vault |
| Observabilidad | Application Insights |
| Estado de Terraform | Azure Storage Account |

## Alternativas consideradas

- **Planes gratuitos de varios proveedores (Cloudflare Pages o Vercel, Render o Fly.io, Neon o Supabase)**
  - Pros: gratis de forma indefinida; configuración rápida.
  - Contras: piezas repartidas entre plataformas; menos aprendizaje de cloud empresarial.
- **Static Web Apps para el frontend**
  - Pros: CDN global y despliegue simple.
  - Contras: enlazar el backend bajo el mismo origen exige el plan Standard, de pago. Ver ADR-0008.
- **Azure con la base de datos en Neon**
  - Pros: evita el costo de PostgreSQL en Azure tras los 12 meses gratuitos.
  - Contras: la base de datos queda fuera de la red y del Terraform de Azure. Queda como **plan B**.
- **Azure Container Registry en lugar de GitHub Container Registry**
  - Pros: todo dentro de Azure.
  - Contras: el plan Basic cuesta alrededor de 5 USD al mes.
- **PostgreSQL con acceso público y firewall**
  - Pros: menos Terraform; sin VNet.
  - Contras: en el plan de consumo, la IP de salida de Container Apps no está garantizada como fija, así que el firewall por IP no es confiable. La alternativa, "permitir servicios de Azure", acepta conexiones desde cualquier suscripción.

## Consecuencias

- La infraestructura es reproducible y queda versionada en `infrastructure/`.
- Los despliegues no usan secretos de larga duración gracias a OIDC, y las imágenes públicas evitan credenciales de registro.
- Frontend y backend comparten el entorno de Container Apps y su cuota gratuita.
- PostgreSQL no es accesible desde internet. La VNet es gratuita; la zona DNS privada cuesta céntimos al mes.
- **Más Terraform en el M0:** subred, zona DNS privada y entorno de Container Apps dentro de la VNet. Riesgo de cronograma ya registrado en el PRD.
- **Cold start:** el backend escala a cero, así que el primer request tras un periodo inactivo tarda varios segundos.
- **Costo futuro:** PostgreSQL es gratuito solo 12 meses y solo para cuentas nuevas. Hay que configurar una alerta de presupuesto desde el primer día.
- **PostgreSQL 18** está disponible en Flexible Server desde noviembre de 2025, así que `uuidv7()` es nativo. pgvector y citext se activan en la lista de extensiones permitidas (`azure.extensions = VECTOR,CITEXT`), configurada por Terraform.
- **Pendiente de verificar:** que la cuenta sea elegible para los 12 meses gratuitos de B1MS.

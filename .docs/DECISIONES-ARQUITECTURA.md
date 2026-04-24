# Decisiones de Arquitectura - Shopify Affiliate & Commission Engine

## Contexto y objetivo

Se construye un MVP de una app embebida en Shopify para:

- Gestionar afiliados y sus comisiones.
- Atribuir conversiones mediante enlaces de referencia.
- Cobrar al merchant una tarifa del 5% por venta referida usando Usage Charges.

El enfoque prioriza robustez en eventos, idempotencia y una base sólida para escalar a produccion.

## Principios de diseño

- Implementar el alcance funcional requerido sin sobreingenieria.
- Priorizar integridad de datos y no duplicar cobros.
- Separar responsabilidades por modulos para facilitar mantenimiento.
- Diseñar el MVP con una ruta clara de evolucion a alta concurrencia.

## Stack y decisiones tecnicas

### 1. App Framework y UI

- **React Router + TypeScript** (obligatorio):
  - Permite cumplir el stack solicitado y reducir errores con tipado fuerte.
- **Polaris + App Bridge**:
  - Garantiza UX nativa de Shopify Admin e integracion embebida correcta.

### 2. Persistencia y ORM

- **Prisma + SQLite** (obligatorio para la prueba):
  - Acelera desarrollo local con migraciones claras y esquema versionado.
  - Se define una abstraccion de repositorio para migrar a PostgreSQL en produccion.

### 3. Tracking de afiliados

- Se captura `ref` desde URL (`?ref=CODIGO`) en storefront.
- Persistencia client-side con cookie/localStorage de corta vida (TTL).
- Se normaliza el codigo de afiliado (trim, uppercase, charset permitido) antes de usarlo.

Razon: mantener atribucion durante la sesion de compra sin usar estrategias legacy.

### 4. Tracking de conversiones

- Se utiliza **Web Pixel Extension** (no ScriptTags).
- El pixel escucha `checkout_completed` y envia evento al backend.
- El payload contiene identificadores de correlacion para deduplicacion.

Razon: alineado con estandar moderno de Shopify y requerido por la prueba.

### 5. Billing por uso (5%)

- El backend calcula `fee = orderTotal * 0.05`.
- Se crea `UsageRecord` sobre suscripcion activa de la tienda via GraphQL Admin API.
- El cobro se registra en una tabla propia para trazabilidad y conciliacion.

Razon: separar evento de negocio (conversion) del efecto externo (cobro) facilita control operativo.

### 6. Idempotencia y consistencia

- `ConversionEvent` con clave unica por `eventId` (y/o `orderId` + `shopId`).
- `UsageCharge` con constraint unico por `conversionEventId`.
- Flujo transaccional logico:
  1. Persistir conversion.
  2. Intentar cobro.
  3. Actualizar estado (`charged`, `retry_pending`, `failed`).

Razon: evita sobrecobros y asegura consistencia ante reintentos o duplicados.

### 7. Manejo de errores y throttling

- Se detectan respuestas con rate limit/errores transitorios de GraphQL.
- Se aplican reintentos con backoff exponencial y limite de intentos.
- Los casos no recuperables quedan en estado `failed` con ultimo error.

Razon: la API de Shopify tiene limites y esto forma parte de los criterios de evaluacion.

### 8. Seguridad

- Validacion estricta de payload con schema (ej. Zod).
- Verificacion de firma/HMAC en endpoint de eventos.
- Sanitizacion de inputs en CRUD y reglas de formato para `affiliateCode`.

Razon: proteger integridad de facturacion y reducir superficie de ataque.

### 9. Observabilidad minima

- Logging estructurado por eventos de conversion y cobro.
- Correlation IDs por request/evento.
- Metricas base para dashboard interno:
  - ventas referidas
  - comision app generada
  - comision afiliados acumulada

Razon: diagnostico rapido y evidencia tecnica en demo/README.

## Diseño modular propuesto

- `admin/`: UI embebida, dashboard y CRUD afiliados.
- `tracking/`: captura y persistencia de `ref`.
- `pixel/`: extension Web Pixel y dispatcher de eventos.
- `conversions/`: recepcion, validacion e idempotencia de conversiones.
- `billing/`: calculo de fee y creacion de Usage Records.
- `retry/`: reintentos de cobros pendientes.
- `shared/`: tipos, validadores, utilidades, logging.

## Modelo de datos base

- `Shop`: dominio, estado de plan, id de suscripcion de billing.
- `Affiliate`: shopId, codigo unico, % comision, estado.
- `ConversionEvent`: shopId, eventId, orderId, affiliateId, total, moneda, estado.
- `UsageCharge`: conversionEventId, amount, status, usageRecordId, attempts, lastError.

Opcional MVP+: `RetryJob` para separar scheduler de reintentos.

## Trade-offs asumidos

- SQLite simplifica desarrollo local pero limita concurrencia fuerte.
- Reintentos en el mismo proceso son suficientes para MVP, no para carga real.
- Persistencia client-side de `ref` no cubre todos los casos cross-device.

## Ruta de evolucion a produccion

- Migrar SQLite -> PostgreSQL.
- Mover reintentos a cola dedicada (Redis/SQS) + workers.
- Endurecer seguridad con rotacion de secretos y controles por tenant.
- Agregar monitoreo (APM, alertas, health checks, trazas distribuidas).
- Implementar particionamiento/indexacion para alto volumen de eventos.

## Criterios de aceptacion internos

- No hay cobros duplicados para una misma conversion.
- Si Shopify throttling falla, el cobro queda pendiente y reintenta.
- Dashboard muestra metricas consistentes con la base.
- Flujo demo completo: crear afiliado -> simular compra -> registrar conversion -> generar cobro.

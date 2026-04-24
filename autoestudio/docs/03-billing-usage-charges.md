# Billing en Shopify - AppSubscription + UsageRecord

## Objetivo de estudio

Entender como monetizar por uso con un plan capped y cobro por evento de conversion.

## Conceptos clave

- **AppSubscription (capped amount)**: define limite maximo mensual.
- **UsageRecord**: cargo variable consumido dentro de esa suscripcion.
- **Regla de negocio**: cobrar 5% del total de venta referida.
- **Backend only**: el cobro se dispara del lado servidor.

## Flujo de cobro esperado

1. Merchant instala app y acepta plan capped.
2. Backend recibe conversion referida.
3. Calcula `fee = orderTotal * 0.05`.
4. Crea `UsageRecord` asociado a la suscripcion activa.
5. Guarda resultado en DB (`charged` o `retry_pending`/`failed`).

## Checklist rapido

- [ ] Existe una suscripcion activa por tienda.
- [ ] Se calcula correctamente el 5%.
- [ ] Se crea UsageRecord por cada conversion valida.
- [ ] Se guarda `usageRecordId` y estado local.

## Manejo de errores minimo

- Throttling / 429: reintento con backoff.
- Errores transitorios 5xx: reintento limitado.
- Errores de validacion: marcar `failed` y registrar causa.

## Errores comunes

- Crear cobro sin validar idempotencia.
- No guardar trazabilidad local del resultado del billing.
- Reintentar sin limite y provocar doble cargo.

## Practica recomendada (45 min)

- Ejecuta un cobro de prueba con monto fijo.
- Simula fallo de API y prueba ruta de reintento.
- Valida en DB que no se duplican cargos por la misma conversion.

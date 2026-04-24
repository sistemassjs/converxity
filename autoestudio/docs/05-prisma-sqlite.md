# Prisma + SQLite - guia de estudio para MVP

## Objetivo de estudio

Modelar bien los datos del MVP y preparar una migracion simple a produccion.

## Modelos base sugeridos

- `Shop`
- `Affiliate`
- `ConversionEvent`
- `UsageCharge`

## Reglas de integridad importantes

- Codigo afiliado unico por tienda.
- `ConversionEvent` unico por `eventId` (y/o `orderId + shopId`).
- `UsageCharge` unico por `conversionEventId`.

## Checklist rapido

- [ ] Migracion inicial ejecutada sin errores.
- [ ] Indices/unique constraints definidos.
- [ ] Consultas para dashboard resuelven metricas pedidas.
- [ ] Estados de conversion/cobro representados en DB.

## Errores comunes

- Dejar idempotencia solo en memoria y no en DB.
- No indexar campos de consulta frecuentes.
- Mezclar logica de negocio compleja dentro de queries.

## Practica recomendada (30 min)

- Crear datos semilla de 1 tienda, 2 afiliados, 3 conversiones.
- Verificar que constraints bloquean duplicados.
- Ejecutar consulta de metricas y validar resultados esperados.

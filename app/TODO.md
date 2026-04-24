# TODO - Desarrollo App (3 dias, 10 horas)

## Objetivo

Entregar un MVP funcional que cumpla lo evaluable: afiliados, tracking, conversion y billing.

## Distribucion de tiempo

- Dia 1 (hoy): **4h**
- Dia 2: **3h**
- Dia 3: **3h**
- **Total desarrollo app: 10h**

---

## Dia 1 (4h) - Base funcional

### Bloque 1 (1h 15m)

- [ ] Setup del proyecto (React Router + TS + Shopify app base).
- [ ] Prisma + SQLite + migracion inicial.
- [ ] Modelos base: `Shop`, `Affiliate`, `ConversionEvent`, `UsageCharge`.

### Bloque 2 (1h 30m)

- [ ] CRUD afiliados en admin (crear/listar/editar/eliminar).
- [ ] Validacion de codigo afiliado unico por tienda.
- [ ] Campo de comision por afiliado.

### Bloque 3 (1h 15m)

- [ ] Dashboard con metricas minimas:
  - total ventas referidas
  - comision app generada
  - comision afiliados acumulada

---

## Dia 2 (3h) - Tracking y conversion

### Bloque 1 (1h)

- [ ] Captura de `?ref=` y persistencia client-side con TTL.
- [ ] Normalizacion y validacion basica del ref.

### Bloque 2 (1h 15m)

- [ ] Implementar Web Pixel con `checkout_completed`.
- [ ] Construir payload de conversion con identificadores estables.

### Bloque 3 (45m)

- [ ] Endpoint backend para recibir conversion.
- [ ] Validar payload y guardar `ConversionEvent`.

---

## Dia 3 (3h) - Billing, robustez y entrega

### Bloque 1 (1h 15m)

- [ ] Calculo del 5% por conversion referida.
- [ ] Creacion de `UsageRecord` en suscripcion activa.
- [ ] Persistir estado del cobro en `UsageCharge`.

### Bloque 2 (45m)

- [ ] Idempotencia (no doble cobro por evento/orden).
- [ ] Reintento simple para errores transitorios/throttling.

### Bloque 3 (1h)

- [ ] README final (arquitectura, decisiones, escalabilidad, DevOps).
- [ ] Video de demo 3-5 minutos (flujo completo).

---

## Criterios de "listo para enviar"

- [ ] El flujo funciona de punta a punta: afiliado -> compra -> conversion -> usage charge.
- [ ] No se generan cobros duplicados.
- [ ] README responde preguntas tecnicas de la prueba.
- [ ] Video muestra funcionalidad y justifica decisiones clave.

## Recorte si falta tiempo (prioridad)

1. Mantener flujo E2E funcionando aunque el dashboard sea simple.
2. Priorizar idempotencia minima sobre optimizaciones de UI.
3. Dejar reintentos basicos y documentar mejoras futuras en README.

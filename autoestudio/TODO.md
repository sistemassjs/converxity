# TODO - Autoestudio (3 dias, 10 horas)

## Objetivo

Adquirir lo minimo necesario de Shopify para implementar el MVP sin bloquearse.

## Distribucion de tiempo

- Dia 1 (hoy): **2h**
- Dia 2: **1h 30m**
- Dia 3: **1h 30m**
- **Total autoestudio: 5h**

## Material de estudio (docs/*.md)

- `autoestudio/docs/01-shopify-fundamentos.md`
- `autoestudio/docs/02-web-pixel.md`  **(prioridad alta)**
- `autoestudio/docs/03-billing-usage-charges.md`
- `autoestudio/docs/04-polaris-app-bridge.md`
- `autoestudio/docs/05-prisma-sqlite.md`

## Dia 1 (2h) - Fundamentos criticos

- [ ] **Shopify app flow (45m)**  
  Entender auth embebida, sesion por tienda y estructura base del template.
- [ ] **Web Pixel `checkout_completed` (45m)**  
  Revisar payload, limitaciones y como enviar evento al backend.
- [ ] **Billing usage charges (30m)**  
  Entender AppSubscription con capped amount + creacion de UsageRecord.
  
Material sugerido del dia:
- `autoestudio/docs/01-shopify-fundamentos.md`
- `autoestudio/docs/02-web-pixel.md`
- `autoestudio/docs/03-billing-usage-charges.md`

## Dia 2 (1h 30m) - Practica guiada

- [ ] **Mini prueba de pixel (45m)**  
  Simular evento y validar que llega al endpoint.
- [ ] **Mini prueba de billing (45m)**  
  Probar mutacion GraphQL y validar respuesta/errores.

Material sugerido del dia:
- `autoestudio/docs/02-web-pixel.md`
- `autoestudio/docs/03-billing-usage-charges.md`
- `autoestudio/docs/04-polaris-app-bridge.md`

## Dia 3 (1h 30m) - Cierre tecnico

- [ ] **Idempotencia y reintentos (45m)**  
  Definir estrategia minima contra duplicados y throttling.
- [ ] **Checklist de implementacion (45m)**  
  Dejar contratos de payload y validaciones listas para codificar rapido.

Material sugerido del dia:
- `autoestudio/docs/05-prisma-sqlite.md`
- `autoestudio/docs/03-billing-usage-charges.md`

## Entregables del autoestudio

- [ ] Notas cortas con flujo E2E (ref -> pixel -> backend -> usage record).
- [ ] Lista de errores comunes y como depurarlos.
- [ ] Payload de conversion acordado para usar en la app.

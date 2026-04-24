# Web Pixel (checkout_completed) - guia de estudio

## Objetivo de estudio

Dominar la captura de conversiones usando Web Pixel, evitando ScriptTags legacy.

## Conceptos clave

- **Web Pixel Extension**: extension moderna para eventos de cliente.
- **Evento critico**: `checkout_completed`.
- **Atribucion**: recuperar `ref` persistido previamente.
- **Entrega al backend**: enviar payload de conversion para procesar billing.

## Flujo que debes entender

1. Usuario entra con `?ref=CODIGO_AFILIADO`.
2. Se persiste `ref` en cliente (cookie/localStorage con TTL).
3. Pixel escucha `checkout_completed`.
4. Pixel construye payload con datos de orden + `ref`.
5. Pixel envia evento al backend.

## Payload minimo sugerido

- `eventId` (idempotencia)
- `shopDomain`
- `orderId`
- `orderTotal`
- `currency`
- `affiliateRef`
- `occurredAt`

## Checklist rapido

- [ ] El pixel se ejecuta y escucha `checkout_completed`.
- [ ] El `ref` existe y viaja en el payload.
- [ ] El backend recibe y valida el payload.
- [ ] Hay estrategia para evento duplicado (mismo `eventId`/`orderId`).

## Errores comunes

- No persistir correctamente el `ref` antes del checkout.
- Enviar payload incompleto (sin identificadores estables).
- No considerar duplicados del mismo evento.
- Confiar en datos cliente sin validacion server-side.

## Practica recomendada (45 min)

- Simula un evento `checkout_completed`.
- Loguea el payload final que llega al backend.
- Verifica que con el mismo `eventId` no se procese dos veces.

# TODO - Hitos de Desarrollo (Shopify Affiliate & Commission Engine)

## Objetivo del plan

Completar la prueba tecnica en un rango de 12 a 14 horas efectivas, incluyendo una fase inicial de estudio de herramientas no usadas previamente.

## Resumen de tiempo estimado

- Estudio previo herramientas: **2h 30m**
- Implementacion funcional MVP: **8h 30m**
- Robustez, pruebas y cierre de entrega: **2h 30m**
- Buffer de contingencia: **30m**
- **Total estimado: 14h**

---

## Hito 0 - Estudio previo de herramientas (2h 30m)

> Esta seccion es obligatoria para reducir riesgo tecnico por curva de aprendizaje.

### 0.1 Shopify App CLI + estructura base (30m)

- Instalar/validar CLI y autenticacion Partner.
- Crear app base y ejecutar en local.
- Entender flujo de extensiones y deploy local.

### 0.2 Web Pixel Extension (45m)

- Revisar documentacion oficial de eventos estandar.
- Entender `checkout_completed` y formato de payload.
- Hacer una prueba minima de emision de evento al backend.

### 0.3 Billing API - AppSubscription + UsageRecord (45m)

- Repasar flujo de plan capped amount.
- Probar mutaciones GraphQL para crear usage charge.
- Confirmar como identificar suscripcion activa por tienda.

### 0.4 Polaris + App Bridge (30m)

- Repasar componentes clave (DataTable, Form, Banner, Layout).
- Confirmar patron de navegacion y contexto embebido.

---

## Hito 1 - Bootstrap tecnico y base de datos (1h 30m)

### Actividades

- Inicializar proyecto con React Router + TypeScript.
- Configurar Prisma + SQLite + migracion inicial.
- Definir modelos base (`Shop`, `Affiliate`, `ConversionEvent`, `UsageCharge`).
- Preparar variables de entorno y utilidades comunes.

### Entregable del hito

- Proyecto ejecutando localmente con esquema DB migrado.

---

## Hito 2 - Merchant Admin (2h)

### Actividades

- Implementar CRUD de afiliados en Polaris.
- Validar codigo afiliado unico por tienda.
- Configurar porcentaje de comision por afiliado.
- Construir dashboard con 3 metricas requeridas.

### Entregable del hito

- UI funcional de administracion y metricas consultando DB real.

---

## Hito 3 - Captura de trafico de afiliados (1h 15m)

### Actividades

- Detectar `?ref=` en storefront y normalizar valor.
- Persistir `ref` en cookie/localStorage con TTL.
- Manejar casos de `ref` invalido o ausente.

### Entregable del hito

- Atribucion client-side estable durante la sesion de compra.

---

## Hito 4 - Web Pixel + endpoint de conversion (1h 45m)

### Actividades

- Crear extension de Web Pixel.
- Suscribirse a `checkout_completed`.
- Leer `ref` persistido y construir payload de conversion.
- Implementar endpoint backend para recibir evento.
- Validar payload con schema y registrar evento.

### Entregable del hito

- Conversión registrada en backend al completar checkout.

---

## Hito 5 - Billing por uso (5%) con Shopify GraphQL (1h 45m)

### Actividades

- Obtener/validar suscripcion activa capped de la tienda.
- Calcular fee de plataforma (`orderTotal * 0.05`).
- Crear `UsageRecord` por conversion.
- Registrar resultado de cobro en `UsageCharge`.

### Entregable del hito

- Cobro por uso funcionando para conversiones referidas.

---

## Hito 6 - Robustez: idempotencia, errores y reintentos (1h 30m)

### Actividades

- Agregar constraints unicos para deduplicacion de eventos/cobros.
- Implementar estados de procesamiento (`charged`, `retry_pending`, `failed`).
- Reintentos con backoff para throttling/errores transitorios.
- Logging estructurado con correlation ID.

### Entregable del hito

- Flujo resistente a duplicados y fallas temporales de API.

---

## Hito 7 - QA tecnico y pruebas minimas (1h)

### Actividades

- Testear funciones criticas (calculo fee, idempotencia).
- Verificar flujo extremo a extremo en local.
- Revisar casos borde:
  - checkout sin `ref`
  - afiliado inexistente
  - error GraphQL
  - repeticion de evento

### Entregable del hito

- Evidencia de comportamiento correcto en escenarios clave.

---

## Hito 8 - Documentacion final + video de entrega (1h 30m)

### Actividades

- Completar README:
  - instalacion y ejecucion
  - decisiones de arquitectura y trade-offs
  - idempotencia y asincronia
  - escalabilidad y migracion a produccion
  - estrategia DevOps, CI/CD, secretos, health checks
- Grabar video de 3 a 5 minutos con demo end-to-end.

### Entregable del hito

- Paquete final listo para enviar (repo + README + video).

---

## Buffer de contingencia (30m)

### Uso recomendado

- Corregir incidencias de ultimo momento.
- Ajustar demo/video.
- Afinar narrativa tecnica en README.

---

## Checklist de control rapido

- [ ] Stack obligatorio cumplido.
- [ ] Web Pixel implementado (sin ScriptTags).
- [ ] UsageRecord creado por conversion referida.
- [ ] Idempotencia validada (sin doble cobro).
- [ ] Manejo de throttling/reintentos documentado.
- [ ] README completo segun rubric.
- [ ] Video funcional y claro.

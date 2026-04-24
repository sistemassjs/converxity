# Shopify fundamentos para esta prueba

## Objetivo de estudio

Entender lo minimo para operar una app embebida en Shopify sin bloquear el desarrollo.

## Conceptos clave

- **App embebida**: corre dentro del Admin de Shopify.
- **Tenant por tienda**: cada tienda instala tu app y tiene su propio contexto.
- **Auth y sesion**: debes operar siempre en contexto de la tienda autenticada.
- **Admin API**: se usa para acciones server-side como billing.

## Lo que debes dominar (en orden)

1. Crear y correr app con Shopify CLI.
2. Entender rutas del admin embebido.
3. Verificar que backend recibe contexto de tienda.
4. Confirmar acceso a GraphQL Admin API.

## Checklist rapido

- [ ] Puedo levantar la app local con tunel.
- [ ] Puedo abrir la app dentro del admin de una tienda de desarrollo.
- [ ] Puedo hacer una consulta GraphQL simple desde backend.
- [ ] Entiendo donde se guarda/lee la sesion por tienda.

## Errores comunes

- Perder contexto de tienda al hacer requests desde frontend.
- Intentar operaciones de Admin API desde cliente.
- Mezclar datos de una tienda con otra por no filtrar por `shopId`.

## Practica recomendada (30-45 min)

- Levanta la app base.
- Agrega un endpoint `GET /api/shop-context` que responda `shopDomain` autenticado.
- Muestra ese valor en UI para validar el contexto end-to-end.

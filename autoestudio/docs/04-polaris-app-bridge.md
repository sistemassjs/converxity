# Polaris + App Bridge - estudio orientado al MVP

## Objetivo de estudio

Construir una UI de admin clara y nativa en Shopify sin perder tiempo en componentes innecesarios.

## Que usar para esta prueba

- **Polaris**:
  - Formularios de afiliado.
  - Tabla/listado de afiliados.
  - Tarjetas de metricas en dashboard.
- **App Bridge**:
  - Contexto embebido correcto.
  - Navegacion interna de la app.

## Checklist rapido

- [ ] CRUD afiliados usable en admin embebido.
- [ ] Validaciones visibles (codigo unico, porcentaje valido).
- [ ] Dashboard con las 3 metricas requeridas.
- [ ] Estados de carga/error mostrados en UI.

## Errores comunes

- Priorizar visual sobre funcionalidad critica.
- No mostrar feedback en acciones CRUD.
- Acoplar demasiado UI y logica de negocio.

## Practica recomendada (30 min)

- Construir vista minima: tabla + formulario lateral + resumen de metricas.
- Probar flujo crear/editar/eliminar con datos reales en DB.

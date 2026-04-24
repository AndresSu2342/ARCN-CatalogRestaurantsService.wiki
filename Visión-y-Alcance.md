# Visión y Alcance

## Visión
"entrega de comida a domicilio" es una aplicación web de entrega de comida a domicilio que permite a los usuarios:
1) explorar restaurantes cercanos,
2) consultar menús,
3) realizar pedidos/pagos en línea.

## Objetivo del MVP
Entregar una solución funcional, separada por dominios, con frontend web y dos servicios backend:
- **Catálogo:** administración y consulta de restaurantes y su menú.
- **Pedidos/Pagos:** checkout, confirmación y manejo de webhooks de Stripe, más registro de transacciones.

## Alcance (funcional)
### Catálogo
- Buscar restaurantes cercanos (por latitud/longitud y radio).
- Listar restaurantes activos.
- Buscar por nombre.
- Buscar por categoría.
- Consultar menú por restaurante.
- Agregar producto al menú.
- Crear/actualizar restaurante.
- Desactivar restaurante.

### Pedidos / Pagos (Stripe)
- Crear checkout session (Stripe).
- Consultar public key.
- Endpoints de success/cancel.
- Confirmar pago.
- Webhook de Stripe.

## Fuera de alcance (por ahora)
- Autenticación/autorización (no hay auth en este momento).
- API Gateway.
- Comunicación servicio-a-servicio.
- Observabilidad completa (health checks, métricas avanzadas).

## Requisitos no funcionales (NFR) iniciales
- **Mantenibilidad:** arquitectura modular y separación de responsabilidades (Clean Architecture).
- **Calidad:** pruebas automatizadas en backend con JUnit y cobertura con JaCoCo.
- **Entrega:** CI/CD con GitHub Actions; despliegue automatizado (Render) al hacer push a `main`.
- **Seguridad:** secretos gestionados en GitHub Secrets; no exponer llaves (Stripe/Render/Mongo).

## Restricciones y decisiones relevantes
- DB por servicio en MongoDB Atlas (Catálogo y Pedidos usan DBs separadas).
- Frontend consume ambos servicios directamente.
- No se documentan variables `.env` sensibles en la Wiki.
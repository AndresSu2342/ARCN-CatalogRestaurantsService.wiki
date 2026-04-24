# Arquitectura General (C4)

## C1 — Diagrama de Contexto
```mermaid
flowchart LR
  User["Usuario final"] --> System["ECD (Sistema de Food Delivery)"]

  System --> Stripe["Stripe (Pago/Checkout)"]
  System --> MongoAtlas["MongoDB Atlas (DB administrada)"]
```

## C2 — Diagrama de Contenedores
```mermaid
flowchart TB
  U["Usuario"] --> FE["Web App<br/>React + TS (Vite)<br/>:3000"]

  FE -->|HTTP/REST| CAT["Catalog Restaurants Service<br/>Spring Boot<br/>:8080"]
  FE -->|HTTP/REST| ORD["Order Management Service (Stripe)<br/>Spring Boot<br/>:8080"]

  CAT -->|Mongo Driver| M1[("MongoDB Atlas<br/>Catalog DB")]
  ORD -->|Mongo Driver| M2[("MongoDB Atlas<br/>Orders/Transactions DB")]

  ORD -->|SDK/API| Stripe["Stripe APIs"]
```

## Interacción entre contenedores
- El frontend orquesta la experiencia:
  - consulta a Catálogo (restaurantes/menú)
  - inicia checkout y confirmación con Pedidos/Pagos (Stripe)
- No existe comunicación directa entre microservicios.

## Justificación de “DB por servicio”
- Evita acoplamiento a nivel de datos.
- Permite evolucionar colecciones/índices por dominio.
- Favorece despliegues independientes.

## Puntos de expansión (futuro)
- Autenticación (JWT/Cognito/etc.).
- API Gateway o BFF para simplificar el frontend.
- Observabilidad (Actuator, logs estructurados, métricas).
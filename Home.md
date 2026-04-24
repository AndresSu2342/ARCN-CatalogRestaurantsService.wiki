# ARCN – Aplicación de entrega de comida a domicilio (Wiki del Proyecto)

## Caso de uso (visión general)
Como usuario, quiero poder navegar por una lista de restaurantes cercanos, ver sus menús y realizar pedidos de comida en línea.

## Integrantes
- María Paula Sánchez Macías [(hakki17)](https://github.com/hakki17)
- Cesar Andres Borray Suarez [(AndresSu2342)](https://github.com/AndresSu2342)
- Juan David Rodríguez Rodríguez [(Enigmus12)](https://github.com/Enigmus12)
- Juan David Martínez Méndez [(Fataltester)](https://github.com/Fataltester)
- Santiago Gualdrón Rincón [(Waldron63)](https://github.com/Waldron63)

## Navegación (Wiki)
- [Visión y Alcance](./Visión-y-Alcance)
- [Arquitectura General (C4)](./Arquitectura-General)
- [Repositorios y Setup](./Repositorios-y-Setup)
- [SDD (Software Design Document)](./SDD)
- [DDD](./DDD)
- [Clean Architecture](./Clean-Architecture)
- [API Contracts](./API-Contracts)
- [Datos Mongo](./Datos-Mongo)
- [Software Craftsmanship](./Craftsmanship)
- [DevOps](./DevOps)
- [Runbook](./Runbook)

## Repositorios
- **Frontend (React):** [Enigmus12/ARCN_Front](https://github.com/Enigmus12/ARCN_Front)
- **Backend – Servicio Catálogo (Spring Boot):** [AndresSu2342/ARCN-CatalogRestaurantsService](https://github.com/AndresSu2342/ARCN-CatalogRestaurantsService)
- **Backend – Servicio Pedidos (Spring Boot):** [AndresSu2342/ARCN-OrderManagementService](https://github.com/AndresSu2342/ARCN-OrderManagementService)

## Responsabilidad de cada componente
- **Frontend:** UI para explorar restaurantes/menús y crear pedidos; consume APIs REST.
- **Catálogo:** consulta/registro/administración de restaurantes y menús.
- **Pedidos:** creación y administración del ciclo de vida de pedidos.

## Stack tecnológico (y por qué)
- **React + TypeScript:** UI SPA basada en componentes, tipado para reducir errores y mejorar mantenibilidad.
- **Java 21 + Spring Boot:** construcción rápida y robusta de APIs REST, ecosistema maduro para testing y configuración.
- **MongoDB Atlas:** base de datos administrada; modelo flexible para entidades tipo Restaurante/Menú y Pedido/Estado.
  - Nota: cada servicio usa **su propia base MongoDB** (2 bases separadas).
- **Maven:** build estándar en Java y manejo de dependencias.
- **Docker:** ejecución reproducible y consistente entre ambientes.
- **GitHub (PRs):** colaboración y revisión por pares.

## Arquitectura base del sistema (alto nivel)
- El **Frontend** llama **directamente** a ambos servicios backend.
- No hay comunicación servicio-a-servicio (por ahora).
- Cada microservicio persiste en **su propia DB** en MongoDB Atlas.

```mermaid
flowchart LR
  U["Usuario"] --> FE["Frontend Web (React + TypeScript)"]

  FE -->|REST/HTTP| CAT["Catalog Restaurants Service<br/>(Spring Boot)"]
  FE -->|REST/HTTP| ORD["Order Management Service<br/>(Spring Boot)"]

  CAT -->|CRUD| DB1[("MongoDB Atlas<br/>DB: Catalog")]
  ORD -->|CRUD| DB2[("MongoDB Atlas<br/>DB: Orders")]
```

## Principios y enfoques 
- **DDD (Domain-Driven Design):** modelado del dominio (Catálogo y Pedidos) con lenguaje ubicuo, entidades/agregados y casos de uso por contexto.
- **SDD (Software Design Document):** documentación formal de diseño (arquitectura, decisiones, diagramas, requisitos no funcionales).
- **Clean Architecture:** separación por capas (dominio / aplicación / infraestructura / interfaces), independencia de frameworks.
- **Software Craftsmanship:** énfasis en calidad: pruebas, legibilidad, refactor continuo, estándares de PR y definición de “Done”.
- **DevOps:** automatización y operación: contenedorización, pipelines, ambientes, configuración por variables, y observabilidad básica.

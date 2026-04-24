# SDD — Software Design Document

## 1. Propósito
Este documento describe el diseño del sistema ECD (food delivery), abordando su arquitectura, decisiones clave, flujos, contratos e infraestructura. Se fundamenta en principios como DDD, Clean Architecture, buenas prácticas de desarrollo (Craftsmanship) y enfoque DevOps.

## 2. Alcance
El sistema está compuesto por un frontend desarrollado en React con TypeScript (Vite) y dos servicios backend en Spring Boot: uno orientado al catálogo (con MongoDB Atlas) y otro enfocado en pedidos y pagos, incluyendo integración con Stripe.

Por el momento, quedan fuera del alcance aspectos como autenticación y autorización, un API Gateway centralizado, comunicación directa entre servicios y un sistema completo de observabilidad (métricas y monitoreo).

## 3. Contexto del sistema
El flujo principal del sistema permite a los usuarios explorar restaurantes, consultar menús y realizar pedidos junto con su respectivo pago en línea.

## 4. Arquitectura (resumen)
- 2 microservicios + 1 frontend.
- DB por servicio en MongoDB Atlas.
- Frontend consume ambos servicios directamente.
- Servicio de pedidos integra Stripe.

(Ver página “Arquitectura General (C4)”)

## 5. Requisitos no funcionales (NFR)
El diseño prioriza la mantenibilidad mediante una clara separación por capas, así como la calidad del código a través de pruebas unitarias y métricas de cobertura. También se contempla la automatización de despliegues mediante CI/CD y el manejo seguro de credenciales utilizando mecanismos como GitHub Secrets.

## 6. Componentes (alto nivel)
- Frontend: presentación + orquestación de llamadas.
- Catálogo: CRUD y consultas de restaurantes/menú.
- Pedidos/Pagos: checkout session, confirmación y webhook.

## 7. Interfaces y contratos
Las interacciones entre el frontend y los servicios se realizan mediante APIs REST bien definidas. Se recomienda un formato de error estandarizado para facilitar la consistencia y el manejo de fallos.

## 8. Persistencia
Cada microservicio opera con su propia base de datos en MongoDB Atlas, siguiendo el principio de aislamiento por dominio. Las colecciones están diseñadas de acuerdo con los modelos de cada contexto.

## 9. CI/CD y despliegue
El flujo de integración y despliegue continuo se gestiona con GitHub Actions, incluyendo etapas de construcción, pruebas y análisis de calidad. Los despliegues se activan automáticamente hacia Render al integrar cambios en la rama principal.

## 10. Riesgos y mitigaciones
- Sin auth: endpoints públicos (mitigar con auth futura y/o rate limit).
- Webhooks Stripe: requiere verificación de firma y manejo idempotente.
- Colisión de puertos en local (mitigar con puertos por servicio o compose global).

## 11. Decisiones (ADR-lite)
El sistema adopta una separación por microservicios alineada al dominio, con bases de datos independientes por servicio. Para esta etapa inicial se prescinde de un API Gateway, priorizando simplicidad. Se utiliza Docker para asegurar consistencia en los entornos y se integran herramientas de calidad como Sonar y JaCoCo dentro del pipeline de CI.
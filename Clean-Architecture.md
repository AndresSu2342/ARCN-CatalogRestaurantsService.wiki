# Clean Architecture

## Objetivo

Clean Architecture en este proyecto busca que el dominio sea estable e independiente de los
frameworks. Spring Boot, MongoDB y Stripe son tratados como detalles de implementación
intercambiables, no como el núcleo del sistema. La regla fundamental es que las dependencias
siempre apuntan hacia adentro: la infraestructura conoce al dominio, pero el dominio no conoce
a la infraestructura.

---

## Los 12 principios ágiles como base del enfoque

El equipo adopta los 12 principios ágiles como guía de trabajo. Clean Architecture es la
respuesta técnica a varios de ellos: una arquitectura bien separada permite aceptar cambios
sin miedo, entregar producto funcionando de forma continua y mantener la excelencia técnica
a lo largo del tiempo.

| # | Principio | Cómo se refleja en la arquitectura |
|---|---|---|
| 2 | Los cambios se aceptan y aprovechan | El dominio no depende de frameworks; cambiar Stripe o Mongo no rompe la lógica de negocio |
| 7 | Medimos producto funcionando | Pruebas unitarias por capa permiten verificar comportamiento real, no solo cobertura |
| 10 | La simplicidad es esencial | Cada capa hace una sola cosa; nada más |
| 11 | Equipos auto-organizados | La estructura de paquetes es predecible; cualquier integrante sabe dónde tocar sin preguntar |
| 12 | Mejora continua | Refactorizar es seguro cuando el dominio está aislado y las pruebas respaldan los cambios |

---

## Capas y paquetes

La estructura de paquetes de cada servicio Spring Boot se distribuye en cuatro capas
conceptuales:

| Capa | Paquetes | Responsabilidad |
|---|---|---|
| **Interface / Delivery** | `controller`, `dto`, `exception` | Recibe peticiones HTTP, valida entrada, devuelve respuesta |
| **Application** | `service` | Orquesta los casos de uso; coordina dominio e infraestructura |
| **Infrastructure** | `repository`, `config` | Acceso a MongoDB, configuración de Stripe/CORS, conversión entre capas |
| **Domain** | `model` | Entidades y reglas de negocio puras |

---

## Reglas de dependencia

La dirección de las dependencias es: `controller → service → repository → model`.
Ninguna capa puede saltar hacia otra que esté "por encima" de ella en esta cadena.

El `controller` recibe el request, delega al `service` y devuelve el DTO de respuesta;
nunca accede directamente al `repository` ni construye entidades del `model`.
El `service` contiene la lógica de aplicación (el "qué hace el sistema") y coordina
la persistencia, pero no debe contener lógica HTTP como códigos de estado o headers.
El `repository` encapsula todo el acceso a MongoDB; las queries y filtros viven aquí,
no en el `service`. El `model` representa las entidades del dominio y debería mantenerse
libre de dependencias de Spring en la medida de lo posible.

---

## Aplicación por servicio

### Servicio Catálogo

El dominio central es `Restaurante`, que embebe una lista de `Producto` (subdocumento `menu[]`).
Toda la información del negocio vive en `model`; el `repository` expone métodos como
`findByActivoTrue()`, `findByNombre()` o `findByCategorias()`; el `service` orquesta
las búsquedas por geolocalización (lat/lon/radio) y administra el ciclo de vida del restaurante;
y el `controller` expone los endpoints bajo `/api/v1/restaurantes`.

**Flujo: "Buscar restaurantes cercanos"**

```mermaid
flowchart TD
    A[Cliente / Frontend] --> B[POST /api/v1/restaurantes/buscar]

    B --> C[RestauranteController]
    C --> D[RestauranteService]
    D --> E[RestauranteRepository]

    E --> F[(MongoDB Atlas - Catalog)]
    E --> G[Restaurante Model]

    G --> H[RestauranteMapper]
    H --> I[Response DTO]

```

POST /api/v1/restaurantes/buscar

→ RestauranteController  (valida body del request, extrae lat/lon/radio)

→ RestauranteService     (aplica lógica de filtrado/geolocalización)

→ RestauranteRepository  (consulta MongoDB Atlas – DB: Catalog)

→ Restaurante (model)    (entidad retornada)

→ RestauranteMapper      (convierte model → DTO de respuesta)

→ ResponseEntity<RestauranteDTO>

---

### Servicio Pedidos / Stripe

El dominio central es `Transaction`, que registra el ciclo de vida de un pago
(PENDING → COMPLETED / FAILED / CANCELLED). Stripe es un detalle de infraestructura:
el `service` llama al SDK de Stripe para crear sesiones de checkout o confirmar pagos,
y luego persiste el resultado en MongoDB como un `Transaction`. El `controller` expone
los endpoints bajo `/api/sv1/tripe` y adicionalmente recibe el webhook de Stripe.

**Flujo: "Crear checkout"**

```mermaid
flowchart TD
    A[POST /api/v1/stripe/checkout] --> B[StripeController]
    B --> C[StripeService]

    C --> D[Stripe SDK]
    C --> E[TransactionRepository]

    E --> F[(MongoDB Atlas - Orders)]
    E --> G[Transaction Model]

    G --> H[Response DTO]
```

POST /api/sv1/tripe/checkout

→ StripeController       (valida body del request)

→ StripeService          (llama a Stripe SDK → crea CheckoutSession)

→ TransactionRepository  (guarda Transaction con status PENDING en MongoDB Atlas – DB: Orders)

→ Transaction (model)    (entidad persistida)

→ ResponseEntity<CheckoutResponseDTO>

> **Nota sobre el webhook:** el endpoint `/webhook` debe validar la firma `Stripe-Signature`
> antes de procesar el evento. La lógica de idempotencia (no procesar el mismo evento dos veces)
> vive en el `service`, no en el `controller`.

---

## Separación de bases de datos

Cada servicio persiste en su propia instancia de MongoDB Atlas, lo que garantiza
que el dominio de Catálogo y el de Pedidos evolucionen de forma independiente
y no exista acoplamiento a nivel de datos.

| Servicio | Base de datos | Colección principal |
|---|---|---|
| Catálogo | `CatalogDB` | `restaurantes` (con `menu[]` embebido) |
| Pedidos | `OrdersDB` | `transactions` |

---

## Pruebas alineadas a las capas

Las pruebas unitarias se concentran en `service` y en las reglas del `model`,
ya que ahí vive la lógica que no depende de frameworks. Los tests de integración
aplican para `controller` y `repository` cuando se requiere verificar el contrato
HTTP o las queries de Mongo; para esto se puede usar MongoDB embebido o
Testcontainers en fases posteriores del proyecto.
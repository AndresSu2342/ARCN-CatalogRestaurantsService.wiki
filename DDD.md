# DDD (Domain-Driven Design)

## Enfoque general
El sistema adopta Domain-Driven Design (DDD) como guía para estructurar la lógica de negocio alrededor del dominio real del problema: la exploración de restaurantes y la gestión de pedidos con pago. Esto permite que el diseño no esté centrado en la tecnología, sino en conceptos del negocio, facilitando la evolución del sistema y la comunicación entre desarrolladores y stakeholders.

Para lograrlo, se separan claramente los contextos del dominio, se define un lenguaje ubicuo consistente y se identifican reglas de negocio explícitas que guían la implementación.

## Bounded Contexts
El dominio se divide en dos contextos principales. Por un lado, el contexto de **Catálogo**, que se encarga de todo lo relacionado con la exploración de restaurantes y sus menús. Aquí viven conceptos como Restaurante y Producto, así como la lógica para filtrar y buscar información relevante (por ejemplo, búsquedas geográficas).

Por otro lado, el contexto de **Pedidos/Pagos**, que gestiona el proceso de compra. Este contexto gira en torno a la entidad Transaction y encapsula la lógica de creación de sesiones de pago, confirmación de transacciones y manejo de eventos provenientes de Stripe. La separación entre ambos contextos permite que cada uno evolucione de forma independiente, evitando acoplamientos innecesarios.

## Lenguaje ubicuo (aplicado)
Se establece un lenguaje común que se utiliza tanto en el código como en la documentación y las conversaciones del equipo. Conceptos como Restaurante, Producto o Transacción no son solo nombres técnicos, sino representaciones directas del dominio.

- **Restaurante:** negocio que ofrece productos/menú.
- **Producto:** ítem del menú con precio, disponibilidad y categoría.
- **Búsqueda cercana:** consulta por lat/lon + radio (km).
- **Transacción:** registro de operación de pago (PENDING, COMPLETED, FAILED, CANCELLED).
- **Stripe Session:** identificador de checkout en Stripe.

## Reglas y modelado del dominio
Las reglas del negocio se mantienen dentro del dominio y no dispersas en capas externas. Por ejemplo, un restaurante puede estar activo o inactivo, lo que afecta su visibilidad en las consultas. De manera similar, un producto puede no estar disponible, lo que impacta su inclusión en el proceso de compra.

En el caso de las transacciones, estas no solo almacenan información, sino que representan un ciclo de vida con estados bien definidos y marcas de tiempo asociadas, como creación y finalización. Este modelado permite capturar el comportamiento del negocio de forma explícita, en lugar de limitarse a estructuras de datos pasivas.

## Casos de uso y aplicación práctica
Desde la perspectiva de DDD, los casos de uso se implementan en la capa de aplicación, pero están fuertemente influenciados por el dominio. 
En conjunto, este enfoque asegura que el sistema no sea simplemente una colección de endpoints, sino una representación coherente del negocio, donde cada decisión de diseño está alineada con el dominio y sus invariantes.

### Catálogo
En el contexto de Catálogo, esto incluye la capacidad de buscar restaurantes cercanos, consultar sus detalles y gestionar su información junto con los productos asociados.
- Buscar restaurantes cercanos
- Consultar listado y detalles
- Administrar restaurantes y menú

### Pedidos/Pagos
En el contexto de Pedidos/Pagos, los casos de uso abarcan la creación de sesiones de checkout, la confirmación de pagos y el procesamiento de webhooks enviados por Stripe. Estos flujos no solo coordinan acciones técnicas, sino que respetan las reglas del dominio, como la transición válida de estados en una transacción.
- Crear checkout session
- Confirmar pago
- Recibir webhook de Stripe
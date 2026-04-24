# Software Craftsmanship

## Objetivo

El equipo construye software con estándares profesionales: código legible, pruebas que respalden
los cambios, revisión por pares y mejora continua. La calidad no es una fase final sino una
práctica integrada en cada decisión de diseño y en cada línea de código entregada.

---

## Bounded Contexts del sistema

El modelado del dominio se realizó mediante Event Storming, identificando cuatro contextos
acotados que dividen las responsabilidades del sistema de forma clara e independiente.

### BC1 — Catálogo de restaurantes *(core domain)*

El usuario busca restaurantes cercanos filtrando por ubicación y horario de apertura.
El agregado raíz es `Restaurante`, que expone su `Menú` para que el usuario seleccione
un `Producto`. Los problemas abiertos de este contexto son la definición de "cercanía"
(radio o criterio geográfico) y qué mostrar cuando no hay cobertura en la zona.

### BC2 — Gestión de pedidos *(core domain)*

Gestiona el ciclo de vida completo de un pedido. El flujo parte del `Carrito` (agregado raíz)
donde se agregan `Ítems`, se crea el `Pedido` (agregado raíz), se verifica stock antes de
confirmar y se procesa el pago a través de la pasarela. El dominio Event: `ProductoSeleccionado`
dispara este contexto desde BC1. Los estados clave de `Pago` son: aprobado y rechazado,
con política de reintento (`¿retry?`) pendiente de definir.

### BC3 — Gestión de envíos *(core domain)*

Una vez aprobado el pago (`Domain Event: PagoAprobado`), se asigna un `Repartidor`
(actor externo) y se crea el agregado `Envío`, que transita por los estados
Asignado → En Camino → Entregado. Se notifica al cliente en cada cambio de estado.
El problema abierto es quién gestiona el caso `EnvíoFallido`.

### BC4 — Notificaciones *(supporting domain)*

Contexto de soporte que se suscribe a los eventos de los tres contextos anteriores
(`PedidoCreado`, `PagoAprobado`, `EnvioEntregado`) y distribuye notificaciones a través
de `CanalNotificación` (Value Object) con tres canales disponibles: Push, Email y SMS.
El problema abierto es la deduplicación de canales para evitar notificaciones duplicadas.

### Flujo entre contextos

```mermaid
flowchart LR
    BC1[BC1 Catalogo] --> E1[ProductoSeleccionado]

    E1 --> BC2[BC2 Gestion de Pedidos]
    BC2 --> E2[PagoAprobado]

    E2 --> BC3[BC3 Gestion de Envios]
    BC3 --> E3[PedidoCreado]
    BC3 --> E4[PagoAprobado]
    BC3 --> E5[EnvioEntregado]

    E3 --> BC4[BC4 Notificaciones]
    E4 --> BC4
    E5 --> BC4
```

---

## Principios de trabajo

El equipo entrega valor de forma incremental, mantiene calidad técnica a través de refactor
continuo y trata los Pull Requests como la única puerta de entrada al código compartido.
El aprendizaje y la mejora se trabajan en cada iteración, no al final del proyecto.

---

## Flujo de trabajo con Git

El repositorio mantiene dos ramas permanentes: `main` para el código estable listo para
despliegue, y `develop` como rama de integración. Todo desarrollo nuevo parte de una rama
`feat/<nombre-funcionalidad>` que se integra a `develop` mediante Pull Request.

---

## Estándar de Pull Requests

Todo cambio al código base entra obligatoriamente por PR con revisión de al menos un
integrante del equipo. Antes de aprobar, quien revisa verifica que el código compile
y pase las pruebas, que no se expongan secretos ni credenciales, que se mantengan las
convenciones del proyecto y que la documentación esté actualizada si el cambio lo requiere.

---

## Pruebas y calidad estática

Las pruebas unitarias se escriben con **JUnit** y la cobertura se mide con **JaCoCo**,
publicándose como artefacto en el pipeline de CI para que todo el equipo pueda consultarla.
La calidad estática del código se analiza con **SonarCloud**, detectando code smells, deuda
técnica y vulnerabilidades antes de que lleguen a `main`.

---

## Definición de Done

Un ítem de trabajo se considera terminado cuando está implementado, probado y el pipeline
de CI lo valida sin errores; cuando fue revisado y aprobado en PR por al menos un par;
y cuando la documentación relevante (wiki, contratos de API, decisiones de diseño)
refleja el estado actual del sistema.
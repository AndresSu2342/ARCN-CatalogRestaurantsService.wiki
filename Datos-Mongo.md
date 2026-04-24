# Datos Mongo (MongoDB Atlas)

## Principio: DB por servicio
- **Catalog DB**: contiene documentos del dominio Catálogo.
- **Orders/Transactions DB**: contiene documentos del dominio de pagos/transacciones.

Esto evita acoplamiento entre servicios y habilita evolución independiente.

---

## 1) Catálogo (MongoDB Atlas)

### Documento: Restaurante (resumen)
Campos:
- `id`, `nombre`, `descripcion`, `direccion`
- `latitud`, `longitud`
- `telefono`, `email`
- `horaApertura`, `horaCierre`
- `calificacion`, `numeroResenas`
- `imagen`
- `categorias[]`
- `menu[]` (lista de productos)
- `activo`

### Subdocumento: Producto (en `menu[]`)
- `id`, `nombre`, `descripcion`
- `precio`, `disponible`
- `categoria`
- `tiempoPreparacion`
- `imagen`

---

## 2) Pedidos / Pagos (MongoDB Atlas)

### Documento: Transaction (resumen)
Campos:
- `id`
- `userId` (indexado)
- `walletId` (indexado)
- `type` (PURCHASE / REFUND)
- `quantity`
- `moneyAmount`
- `stripeSessionId`
- `description`
- `status` (PENDING/COMPLETED/FAILED/CANCELLED)
- `metadata` (JSON string)
- `bookingId` (legado)
- `createdAt`, `completedAt`

# API Contracts

> Convención base: REST/HTTP, JSON.  
> Autenticación: **no hay auth** en el MVP.

---

## 1) Servicio Catálogo
**Base path:** `/api/v1/restaurantes`

### Endpoints
| Operación | Método | Ruta | Descripción |
|---|---:|---|---|
| Buscar restaurantes cercanos | POST | `/buscar` | Busca por lat/lon/radio (ver nota) |
| Obtener todos (activos) | GET | `/` | Lista restaurantes activos |
| Obtener por id | GET | `/{id}` | Obtiene restaurante por ID |
| Crear restaurante | POST | `/` | Crea un restaurante |
| Actualizar restaurante | PUT | `/{id}` | Actualiza un restaurante |
| Desactivar restaurante | DELETE | `/{id}` | Desactiva un restaurante |
| Buscar por nombre | GET | `/nombre/{nombre}` | Busca por nombre |
| Buscar por categoría | GET | `/categoria/{categoria}` | Busca por categoría |
| Obtener menú | GET | `/{id}/menu` | Obtiene menú del restaurante |
| Agregar producto al menú | POST | `/{id}/menu` | Agrega producto al menú |

### Códigos HTTP (propuestos)
- `200 OK`: operación exitosa.
- `201 Created`: creación exitosa.
- `204 No Content`: desactivación exitosa.
- `400 Bad Request`: validación fallida.
- `404 Not Found`: recurso inexistente.
- `500 Internal Server Error`: error inesperado.

---

## 2) Servicio Pedidos / Stripe
**Base path (según controller):** `/api/sv1/tripe`

### Endpoints
| Operación | Método | Ruta | Descripción |
|---|---:|---|---|
| Crear checkout | POST | `/checkout` | Crea sesión de checkout de Stripe |
| Obtener public key | GET | `/public-key` | Retorna publicKey para frontend |
| Success | GET | `/success` | Estado success (opcional `session_id`) |
| Cancel | GET | `/cancel` | Estado cancelado |
| Confirmar pago | POST | `/confirm-payment` | Confirma pago con payload |
| Webhook | POST | `/webhook` | Maneja eventos de Stripe |

### Consideraciones Stripe (mínimas)
- `webhook` debería validar firma (Stripe-Signature) e implementar idempotencia.
- Evitar exponer `secretKey` en respuestas/logs.
# Runbook (Operación y Troubleshooting)

## Objetivo
Guía rápida para ejecutar el sistema y resolver problemas comunes.

## Puertos (local)
- Frontend (Vite): `3000`
- Backend Catálogo: `8080`
- Backend Pedidos/Pagos: `8080`

---

## Arranque (local)
### Backend Catálogo
```bash
mvn spring-boot:run
```

### Backend Pedidos/Pagos (Stripe)
```bash
mvn spring-boot:run
```

### Frontend
```bash
npm install
npm run dev
```

---

## Problemas comunes
### 1) Error conectando a MongoDB Atlas
Verificar:
- URI válida
- usuario/clave correctos
- IP Whitelist en Atlas (permitir IP local o 0.0.0.0/0 para dev con cuidado)
- nombre de DB correcto

### 2) CORS (Frontend no puede llamar al backend)
Síntomas:
- errores de CORS en consola del navegador

Acciones:
- configurar CORS en Spring Boot para permitir el origen del frontend  
  (en StripeController ya existe `@CrossOrigin(origins="*")`)

### 3) Stripe falla / webhook no llega
Verificar:
- secret key configurada en backend
- endpoint webhook accesible públicamente
  - en local, normalmente se requiere túnel (ngrok) para recibir webhooks
- validar firma del webhook (Stripe-Signature) e idempotencia

### 4) Conflicto de puertos
Acciones:
- configurar puertos por servicio (ej. 8081/8082)
- o usar Docker y mapear puertos diferentes.

## Observabilidad (estado actual)
- No hay health checks ni logs definidos formalmente.
- Recomendación futura:
  - agregar Spring Boot Actuator (`/actuator/health`)
  - logging estructurado y niveles por ambiente
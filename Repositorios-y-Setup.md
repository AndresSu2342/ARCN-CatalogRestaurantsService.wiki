# Repositorios y Setup

## Repositorios
- Frontend: https://github.com/Enigmus12/ARCN_Front
- Backend Catálogo: https://github.com/AndresSu2342/ARCN-CatalogRestaurantsService
- Backend Pedidos/Pagos: https://github.com/AndresSu2342/ARCN-OrderManagementService

---

## Puertos (local)
- Frontend (Vite): **3000**
- Backend Catálogo: **8080**
- Backend Pedidos/Pagos: **8080**


---

## Backend — Catalog Restaurants Service
### Requisitos previos
- Java JDK 21+
- Maven 3.8+
- Git
- Docker (+ Docker Compose)

### Clonar
```bash
git clone https://github.com/AndresSu2342/ARCN-CatalogRestaurantsService.git
cd ARCN-CatalogRestaurantsService
```

### Ejecutar con Docker
```bash
docker compose up --build
```

### Ejecutar local (sin Docker)
```bash
mvn clean package
mvn spring-boot:run
```

### Base path (API)
- `/api/v1/restaurantes`

---

## Backend — Order Management Service (Stripe)
### Requisitos previos
- Java (según configuración del servicio)
- Maven 3.8+
- Git
- Docker

### Clonar
```bash
git clone https://github.com/AndresSu2342/ARCN-OrderManagementService.git
cd ARCN-OrderManagementService
```

### Ejecutar local (sin Docker)
```bash
mvn clean package
mvn spring-boot:run
```

### Base path (API)
- Según controller: `/api/v1/tripe`

---

## Frontend — React + TypeScript (Vite)
### Requisitos previos
- Node.js (versión LTS recomendada)
- npm / pnpm / yarn (según repo)

### Clonar
```bash
git clone https://github.com/Enigmus12/ARCN_Front.git
cd ARCN_Front
```

### Ejecutar
```bash
npm install
npm run dev
```

> Nota: el frontend configura URLs de backend vía `.env` (no documentado aquí por seguridad).
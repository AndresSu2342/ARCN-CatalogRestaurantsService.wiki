# DevOps

## Objetivo

Automatizar la construcción, pruebas, análisis estático y despliegue del sistema para
garantizar entregas frecuentes y confiables. Cada cambio que llega a `main` pasa por
un pipeline completo antes de desplegarse, sin intervención manual.

---

## Pipeline CI/CD (GitHub Actions)

El pipeline se define en cada repositorio backend y se activa en dos escenarios:
cualquier `push` a `main` o `develop`, y cualquier Pull Request en estado
`opened`, `synchronize` o `reopened`. Esto garantiza que ningún cambio se integre
sin haber sido validado.

El pipeline tiene dos jobs encadenados:

### Job 1 — Build, Test & Analyze

Se ejecuta en `ubuntu-latest` y corre en todos los eventos del pipeline.

```yaml
- Checkout del código (fetch-depth: 0 requerido por SonarCloud)
- Setup JDK 17 (distribución Zulu)
- Cache de dependencias Maven (~/.m2) indexado por pom.xml
- Cache de paquetes SonarQube (~/.sonar/cache)
- Build: mvn -B clean compile
- Tests + cobertura: mvn -B verify -DskipSonar
- Upload reporte JaCoCo → artefacto "jacoco-report" (retención 7 días)
- Análisis SonarCloud (requiere secret SONAR_TOKEN)
```

El reporte de cobertura se publica siempre (`if: always()`), incluso si los tests
fallan, para que el equipo pueda diagnosticar qué cubrían las pruebas al momento
del fallo.

### Job 2 — Deploy

Se ejecuta **únicamente** cuando el Job 1 pasa (`needs: build`) y el evento es un
`push` directo a `main`. Los Pull Requests nunca disparan el deploy.

```yaml
- Trigger via deploy hook de Render (secret: RENDER_DEPLOY_HOOK_MS2)
- curl -fsSL --request POST "$SECRET"
```

El deploy hook es un secret de GitHub (`RENDER_DEPLOY_HOOK_MS2`) que apunta al
endpoint de Render; ninguna credencial viaja en el código fuente.

### Flujo completo

```mermaid
flowchart LR
    A[Push o PR] --> B[Build]

    B --> C[Checkout]
    C --> D[Setup JDK 17]
    D --> E[Cache Maven y Sonar]
    E --> F[Compile]
    F --> G[Tests y Coverage]
    G --> H[Upload Report]
    H --> I[SonarCloud]

    I --> J[Deploy main only]
    J --> K[Deploy Hook]
    K --> L[Render Redeploy]
```

---

## Dockerfile (multi-stage)

Se usa un build multi-stage para separar el entorno de compilación del entorno
de ejecución, reduciendo el tamaño final de la imagen y eliminando herramientas
de build del contenedor productivo.

```dockerfile
# Stage 1 — Build
FROM maven:3.9-eclipse-temurin-17 AS build
WORKDIR /app
COPY pom.xml .
RUN mvn dependency:go-offline -B        # descarga dependencias en capa separada
COPY src ./src
RUN mvn clean package -DskipTests -B    # genera el jar sin correr tests

# Stage 2 — Runtime
FROM eclipse-temurin:17-jre-alpine      # imagen mínima: solo JRE
WORKDIR /app
COPY --from=build /app/target/*.jar app.jar
EXPOSE 8080
ENTRYPOINT ["java", "-jar", "-Dserver.port=${PORT:-8080}", "app.jar"]
```

La variable `PORT` permite que Render inyecte el puerto dinámicamente sin
modificar la imagen; si no se define, el servicio escucha en `8080` por defecto.

---

## Despliegue

El despliegue es continuo: cada `push` a `main` que pase el pipeline dispara
automáticamente el redeploy en Render a través del deploy hook. Las variables
de entorno sensibles (conexión a MongoDB Atlas, claves de Stripe, SONAR_TOKEN)
se gestionan exclusivamente como secrets de GitHub y variables de entorno en
Render; ninguna credencial debe aparecer en el código fuente ni en los logs.

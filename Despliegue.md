# Despliegue

## Docker

El Dockerfile usa dos etapas:

1. `maven:3.9.11-eclipse-temurin-21` copia `pom.xml` y `src`, y construye el JAR con `mvn -B -DskipTests package`.
2. `eclipse-temurin:21-jre` copia `target/appirfyachaq-0.0.1-SNAPSHOT.jar` como `/app/api.jar` y ejecuta `java -jar /app/api.jar`.

El contenedor expone el puerto 8080. Define `JAVA_TOOL_OPTIONS` con `-XX:MaxRAMPercentage=65 -XX:+UseSerialGC -Xss512k`. El puerto de aplicación puede configurarse con `PORT`.

## Render

`render.yaml` define un servicio web llamado `yachaq-java-api`, runtime Docker, plan `free`, despliegue automático al recibir commits y health check en `/health`.

Variables declaradas:

- `DB_URL`, `DB_USER`, `DB_PASSWORD`: configuradas externamente (`sync: false`).
- `YACHAQ_TOKEN_SECRET`: generado por Render.
- `YACHAQ_ADMIN_EMAIL`, `YACHAQ_ADMIN_PASSWORD`: configuradas externamente.
- `DB_DDL_AUTO`: `update`.

El manifiesto no declara una base PostgreSQL gestionada ni `RESEND_API_KEY`; esos recursos/valores deben configurarse por separado si el entorno desplegado los necesita. La recuperación de contraseña depende de Resend.

## Consideraciones operativas

- La aplicación requiere acceso de red a PostgreSQL.
- El inicio requiere un secreto `YACHAQ_TOKEN_SECRET` de al menos 32 caracteres.
- `DB_DDL_AUTO=update` permite que Hibernate actualice el esquema; no se encontró un sistema de migraciones.
- `/health` devuelve `status: ok`; no se identificó que compruebe la conectividad de la base de datos.
- La sincronización de precios se ejecuta en cada instancia de aplicación habilitada según el cron del proceso; no se identificó coordinación entre múltiples instancias.
- Las pruebas se omiten en la etapa Docker.

## Referencias

- [[Configuración del entorno]]
- [[Pruebas y validación]]
- [[Arquitectura del sistema]]
# Instalación y ejecución local

## Requisitos

- JDK 21.
- PostgreSQL accesible desde la máquina.
- Maven Wrapper incluido (`mvnw` y `mvnw.cmd`); el wrapper descarga Maven 3.10.0 si no está disponible localmente.
- Variables de entorno descritas en [[Configuración del entorno]].

## Preparar el entorno en Windows PowerShell

Defina valores para la base de datos y una clave de firma de al menos 32 caracteres. Use sus propios valores; no copie credenciales de otro entorno.

```powershell
$env:DB_URL = "jdbc:postgresql://localhost:5432/yachaq"
$env:DB_USER = "<usuario-local>"
$env:DB_PASSWORD = "<contraseña-local>"
$env:YACHAQ_TOKEN_SECRET = "<clave-aleatoria-de-32-caracteres-o-mas>"
```

Para probar la recuperación de contraseña, configure además `RESEND_API_KEY`. Para cargar un administrador al inicio, configure también `YACHAQ_ADMIN_EMAIL` y `YACHAQ_ADMIN_PASSWORD` (mínimo 12 caracteres).

## Ejecutar

```powershell
.\mvnw.cmd spring-boot:run
```

La aplicación escucha en `0.0.0.0` y usa `PORT` si está definido; de lo contrario, en `8080`. El health check está disponible en `GET /health`.

## Empaquetar

```powershell
.\mvnw.cmd -B -DskipTests package
```

El Dockerfile ejecuta esta misma fase de empaquetado con pruebas omitidas. Para el comando de pruebas, consultar [[Pruebas y validación]].

## Preparar la base de datos

Configurar una base PostgreSQL vacía o compatible con las entidades. El archivo `db/yachaq.sql` incluye DDL y datos de muestra, pero elimina tablas previas al comienzo; no ejecutarlo sin verificar el entorno y respaldar datos.

## Referencias

- [[Configuración del entorno]]
- [[Pruebas y validación]]
- [[API REST]]
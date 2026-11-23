# Tecnologías y herramientas

## Plataforma

| Tecnología | Uso |
|---|---|
| Java 21 | Lenguaje y versión configurada en Maven. |
| Spring Boot 4.1.1 | Arranque y configuración de la aplicación. |
| Maven | Construcción y gestión de dependencias; se incluye Maven Wrapper. |

## Componentes de Spring y persistencia

| Dependencia | Uso identificado |
|---|---|
| `spring-boot-starter-web` | Controladores HTTP y API REST. |
| `spring-boot-starter-data-jpa` | Persistencia mediante repositorios JPA. |
| Hibernate | ORM y generación/actualización de esquema según configuración. |
| PostgreSQL JDBC | Conexión a PostgreSQL en tiempo de ejecución. |
| HikariCP | Pool de conexiones; máximo configurado de cuatro conexiones. |
| `spring-boot-starter-security` | Filtro Bearer, autorización por rutas y BCrypt. |
| `spring-boot-starter-validation` | Validación Jakarta de algunos DTOs. |
| Lombok | Generación de getters, setters y constructores en DTOs y entidades. |
| Spring Boot DevTools | Dependencia opcional de runtime para desarrollo. |

## Integraciones

- **Resend:** envío de correo de recuperación mediante `https://api.resend.com/emails` y la plantilla `verification-otp`.
- **GoldPrice API:** consulta programada de precios mediante `https://api.goldprice.dev/v1/prices`.
- **Google Play:** existen columnas de token de compra y producto en la entidad de suscripción. No se identificó código que consulte o valide compras con Google.
- `spring-boot-starter-mail` aparece en `pom.xml`, pero el código encontrado usa `java.net.http.HttpClient` para Resend; no se identificó uso de `JavaMailSender` ni configuración SMTP.

## Contenedores y despliegue

- Docker multi-stage: Maven con Temurin 21 para compilar y Temurin 21 JRE para ejecutar.
- Render: servicio web Docker con comprobación de salud en `/health`.
- El manifiesto de Render no configura una base PostgreSQL; sus credenciales se suministran como variables externas.

## Pruebas

Se declaran `spring-boot-starter-test` y `spring-security-test`. La prueba existente es `AppirfyachaqApplicationTests.contextLoads`.

No se identificaron dependencias de OpenAPI/Swagger, clientes de frontend ni herramientas de migración como Flyway o Liquibase.

## Referencias

- [[Arquitectura del sistema]]
- [[Instalación y ejecución local]]
- [[Despliegue]]
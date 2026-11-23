# Minero Yachaq API

Backend REST de la aplicación Minero Yachaq. Gestiona usuarios, plantas concentradoras, términos de liquidación, precios de metales y cálculos de liquidación de mineral con historial persistido.

## Funcionalidades identificadas

- Registro e inicio de sesión de usuarios.
- Recuperación de contraseña mediante código de un solo uso enviado por Resend.
- Gestión de plantas oficiales y plantas personales.
- Términos generales y términos personalizados por usuario y planta.
- Consulta y actualización de precios de cobre, plata y oro.
- Cálculo de liquidación e historial por usuario.
- Endpoint de salud para comprobación del servicio.

## Tecnologías

Java 21, Spring Boot, Spring Web, Spring Security, Spring Data JPA, Hibernate, PostgreSQL y Maven. La aplicación dispone de Dockerfile y manifiesto de Render.

## Ejecución local

Requiere JDK 21, PostgreSQL y las variables de entorno descritas en [[Configuración del entorno]]. Desde Windows:

```powershell
.\mvnw.cmd spring-boot:run
```

## Navegación

- [[Tecnologías y herramientas]]
- [[Arquitectura del sistema]]
- [[Estructura del código]]
- [[Modelo de base de datos]]
- [[API REST]]
- [[Autenticación y seguridad]]
- [[Configuración del entorno]]
- [[Instalación y ejecución local]]
- [[Pruebas y validación]]
- [[Despliegue]]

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

# Arquitectura del sistema

## Vista de componentes

```mermaid
flowchart TD
    C[Cliente HTTP] --> S[Spring Security]
    S --> F[Filtro BearerTokenFilter]
    F --> CTRL[Controladores REST]
    CTRL --> B[Servicios Business*]
    B --> R[Repositorios Spring Data JPA]
    R --> DB[(PostgreSQL)]
    B --> RP[Resend API]
    GP[GoldPrice API] --> GPC[GoldPriceClient programado]
    GPC --> DB
```

## Capas principales

- **Controller:** rutas HTTP, conversión de request/response y acceso a `Authentication`.
- **Business:** autenticación, gestión de entidades y cálculo de liquidaciones.
- **Repository:** interfaces `JpaRepository` y consultas derivadas por nombre.
- **Entity:** mapeo JPA de las tablas.
- **DTO:** modelos de entrada y salida independientes de las entidades.
- **Security:** tokens, filtro Bearer, reglas HTTP y creación opcional de administrador.
- **Provider:** cliente programado de precios de mercado.

# Estructura del código

El código principal está bajo `src/main/java/com/minero/appirfyachaq`.

| Paquete | Responsabilidad |
|---|---|
| `controller` | Controladores HTTP: autenticación, cálculos, salud, precios, plantas, términos y usuarios. |
| `business` | Servicios con reglas de negocio y coordinación de repositorios. |
| `repository` | Interfaces Spring Data JPA con consultas derivadas. |
| `entity` | Entidades persistentes asociadas a tablas PostgreSQL. |
| `dto/request` | Modelos de entrada para solicitudes REST. |
| `dto/response` | Modelos de salida; la mayoría hereda de `ResponseGeneric`. |
| `generic` | Tipo y lista de mensajes comunes para respuestas de negocio. |
| `security` | Configuración de acceso, filtro Bearer, firma/validación del token y bootstrap de administrador. |
| `provider` | Cliente de precios de mercado externo. |
| `config` | Configuración adicional; contiene `SchedulingConfig`. |


## Archivos de configuración y ejecución

- `pom.xml`: dependencias y construcción Maven principal.
- `src/main/resources/application.properties`: configuración de servidor, PostgreSQL, JPA y correo.
- `db/yachaq.sql`: script SQL de esquema y datos iniciales.
- `Dockerfile`: construcción y ejecución en contenedor.
- `render.yaml`: definición del servicio Render.
- `mvnw`, `mvnw.cmd`, `.mvn/wrapper/`: Maven Wrapper.

`bin/` contiene un proyecto Maven adicional, propiedades de aplicación y archivos `.class` versionados. El Dockerfile raíz copia `pom.xml` y `src` de la raíz, no `bin/`; se recomienda tratarlo como contenido separado hasta confirmar su propósito.

## Referencias

- [[Arquitectura del sistema]]
- [[Configuración del entorno]]

# Modelo de base de datos

La aplicación usa PostgreSQL. El esquema está descrito en `db/yachaq.sql` y las entidades JPA están en `entity`. Los identificadores son cadenas de 36 caracteres; el script usa `gen_random_uuid()` como valor por defecto en varias claves.

## Tablas

| Tabla | Propósito |
|---|---|
| `tuser` | Cuenta, email único, contraseña cifrada, rol, estado y datos para recuperación. |
| `tsubscription` | Token y producto de compra de Google, estado, fechas y renovación asociados a un usuario. |
| `tterms` | Términos generales asociados a plantas oficiales o personales. |
| `tplant` | Plantas oficiales, ubicación, capacidad, costo de alquiler y estado. |
| `tuserPlant` | Plantas creadas por un usuario y asociadas a términos propios. |
| `tuserTerms` | Copia personalizada de términos vinculada a un usuario y a exactamente una planta oficial o personal. |
| `tcalculationHistory` | Entrada, planta, términos, precios y resultados de cada cálculo. |
| `tuserFavorite` | Favoritos de plantas oficiales por usuario. |
| `tmarketPrice` | Precio actual por metal; `metal` es único y el precio debe ser positivo. |

## Relaciones

```mermaid
erDiagram
    tuser ||--o{ tsubscription : tiene
    tuser ||--o{ tuserPlant : crea
    tuser ||--o{ tuserTerms : personaliza
    tuser ||--o{ tcalculationHistory : calcula
    tuser ||--o{ tuserFavorite : guarda
    tterms ||--o{ tplant : define
    tterms ||--o{ tuserPlant : define
    tplant ||--o{ tuserFavorite : recibe
    tplant ||--o{ tcalculationHistory : referencia
    tuserPlant ||--o{ tcalculationHistory : referencia
    tplant ||--o{ tuserTerms : personaliza
    tuserPlant ||--o{ tuserTerms : personaliza
```

Cada fila de `tuserTerms` se vincula a una planta oficial (`idPlant`) o a una planta personal (`idUserPlant`), pero no a ambas. Para la planta personal, la clave foránea compuesta incluye `idUser`, de modo que la planta y la personalización deben pertenecer al mismo usuario. Hay índices únicos parciales por usuario y tipo de planta.

` tcalculationHistory` conserva una instantánea de planta y términos, además de referencias opcionales a las plantas. Las referencias de planta permiten `ON DELETE SET NULL`; el usuario se elimina en cascada.

## Restricciones y estados relevantes

- Roles de usuario: `admin` o `minero`.
- Estado de planta: `Operativa` o `Mantenimiento`.
- Estado de suscripción: `ACTIVA`, `CANCELADA`, `EXPIRADA` o `EN_GRACIA`.
- Tipo de planta del cálculo: `OFICIAL` o `PERSONAL`.
- Fuente de términos: `GENERAL` o `PERSONALIZADO`.
- Los metales se identifican en el código como `CU`, `AG` y `AU`.

## Esquema y datos iniciales

`db/yachaq.sql` crea las tablas, índices, restricciones y registros iniciales de términos, plantas y precios. **El script empieza eliminando tablas existentes con `DROP TABLE ... CASCADE`; no debe ejecutarse contra una base con datos que se quieran conservar.** La configuración de Hibernate usa `ddl-auto=update` por defecto.

Los campos de suscripción no demuestran por sí mismos que exista integración de validación de compras. No se identificaron endpoints de suscripciones.

## Referencias

- [[Arquitectura del sistema]]
- [[API REST]]
- [[Configuración del entorno]]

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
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

## Clases principales

- `AppirfyachaqApplication`: punto de entrada Spring Boot.
- `ControllerAuth` / `BusinessAuth`: login, registro y recuperación de contraseña.
- `ControllerCalculation` / `BusinessCalculation`: cálculos, historial y eliminación.
- `ControllerPlant` / `BusinessPlant`: CRUD de plantas oficiales.
- `ControllerUserPlant` / `BusinessUserPlant`: CRUD de plantas personales y sus términos.
- `BusinessTerms`: actualización de términos de una planta oficial.
- `BusinessUserTerms`: términos personalizados y favoritos.
- `BusinessMarketPrice`: consulta y actualización de precios persistidos.
- `GoldPriceClient`: sincronización programada desde el proveedor externo.
- `SecurityConfig`, `BearerTokenFilter`, `TokenService`: seguridad de solicitudes.
- `AdminBootstrap`: alta condicional de un administrador desde variables de entorno.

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
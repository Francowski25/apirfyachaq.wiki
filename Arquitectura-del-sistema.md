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

## Flujo de una solicitud

1. Spring Security permite el endpoint de salud y las operaciones de autenticación sin token.
2. Para las demás rutas, `BearerTokenFilter` busca `Authorization: Bearer ...`, valida el token y carga el usuario activo y su rol desde PostgreSQL.
3. Los controladores reciben y validan DTOs cuando tienen `@Valid`.
4. Las clases `Business*` aplican reglas de negocio y usan repositorios.
5. Los repositorios de Spring Data JPA acceden a las entidades persistidas.

## Capas principales

- **Controller:** rutas HTTP, conversión de request/response y acceso a `Authentication`.
- **Business:** autenticación, gestión de entidades y cálculo de liquidaciones.
- **Repository:** interfaces `JpaRepository` y consultas derivadas por nombre.
- **Entity:** mapeo JPA de las tablas.
- **DTO:** modelos de entrada y salida independientes de las entidades.
- **Security:** tokens, filtro Bearer, reglas HTTP y creación opcional de administrador.
- **Provider:** cliente programado de precios de mercado.

## Proceso de actualización de precios

`GoldPriceClient` ejecuta la consulta a las 00:00 y 12:00, zona `America/Lima`. Filtra cotizaciones en USD y relaciona `HG` con `CU`, `XAG` con `AG` y `XAU` con `AU`. Los precios válidos se guardan en `tmarketPrice`. Si falla la llamada, se conservan los últimos valores guardados.

## Proceso de cálculo

`BusinessCalculation` selecciona exactamente una planta oficial o personal, obtiene términos aplicables y precios de metales, calcula los importes y persiste un snapshot en `tcalculationHistory`. El historial almacena los términos y precios utilizados, además de los resultados, para conservar el contexto de la operación.

## Consideraciones observadas

- No se identificó una clase global de manejo de excepciones.
- La mayoría de operaciones de negocio devuelven un DTO con `type` y mensajes; aunque haya un error de negocio, el controlador normalmente responde HTTP 200.
- No se identificaron colas, procesamiento distribuido ni separación en microservicios.
- [[API REST]] describe el comportamiento HTTP; [[Modelo de base de datos]] documenta el esquema.
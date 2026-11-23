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
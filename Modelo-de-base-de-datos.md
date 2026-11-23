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
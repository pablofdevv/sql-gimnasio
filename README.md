# SQL · Base de datos del gimnasio FitVal

Diseño y consultas en SQL (PostgreSQL) para la gestión de un gimnasio: socios, planes, tarjetas, monitores, clases y reservas.

## Qué incluye

| Archivo | Contenido |
|---|---|
| `gimnasio.sql` | Esquema de 8 tablas (`planes`, `socios`, `tarjetas`, `monitores`, `clases`, `reservas`, `especialidades`, `monitor_especialidades`) y los ejercicios B1 a B5 |
| `respuestas.md` | Razonamiento de diseño (claves, relaciones 1:1, 1:N y N:M) y explicación de las consultas |
| `captura-reservas.png` | Resultado de la consulta de reservas |

## Lo que se practica

- **Modelado:** claves primarias, claves alternativas (`UNIQUE`) y claves ajenas.
- **Relaciones:** 1:1 (socio–tarjeta), 1:N (plan–socios, monitor–clases) y N:M (monitores–especialidades, con tabla intermedia).
- **Restricciones:** `NOT NULL`, `CHECK` (precios y plazas), `UNIQUE`.
- **Consultas:** `SELECT` con filtros, `JOIN`, agregaciones y modificación de datos.

## Cómo ejecutarlo

Necesitas PostgreSQL.

```bash
createdb gimnasio
psql -d gimnasio -f gimnasio.sql
```

El script empieza con `DROP TABLE IF EXISTS`, así que se puede volver a lanzar sin errores.

## Decisiones de diseño

Cada tabla usa un `id` numérico como clave primaria y deja el DNI y el email como `UNIQUE`. Es más eficiente en índices y `JOIN`, y permite corregir un DNI mal escrito sin tener que actualizar las tablas relacionadas. El razonamiento completo está en `respuestas.md`.

## Relacionado

[`api-fitval`](https://github.com/pablofdevv/api-fitval) y [`fitval-web`](https://github.com/pablofdevv/fitval-web) usan el mismo dominio en una aplicación completa.

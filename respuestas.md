# SQL — Gimnasio FitVal

## A1 — Tipos de clave

1. **¿Qué columnas no se pueden repetir nunca?**  
   Las columnas `id`, `dni` y `email`.

2. **¿Cuál es la clave primaria? ¿Cuáles son claves alternativas?**  
   - **Clave primaria (PK):** `id` (identifica unívocamente cada fila de la tabla).  
   - **Claves alternativas (`UNIQUE`):** `dni` y `email` (identifican al socio pero no son la clave primaria elegida).

3. **¿Qué columna apunta a otra tabla? ¿A cuál?**  
   La columna `plan_id`, que es una clave ajena (FK) y apunta a la columna `id` de la tabla `planes`.

4. **El DNI ya identifica a cada socio. ¿Por qué crees que usamos un `id` numérico como clave primaria en vez del DNI?**  
   Porque los números enteros (`INTEGER`) ocupan menos espacio en disco y memoria, hacen que las búsquedas, índices y `JOIN` entre tablas sean mucho más rápidos y eficientes. Además, un DNI podría tener un error tipográfico y necesitar ser corregido; si fuera la clave primaria, modificarlo obligaría a actualizar todas las tablas relacionadas que apunten a él.

---

## A2 — Relaciones

| Pareja | Un A, ¿cuántos B? | Un B, ¿cuántos A? | Relación |
|---|---|---|---|
| planes – socios | muchos | uno | **1:N** |
| socios – tarjetas | una | uno | **1:1** |
| monitores – clases | muchas | uno | **1:N** |
| socios – clases | muchas | muchos | **N:M** |
| monitores – especialidades | muchas | muchos | **N:M** |

---

## A3 — Monitores y clases

1. **Las dos preguntas:**  
   - Un monitor, ¿cuántas clases da? → **muchas**.  
   - Una clase, ¿cuántos monitores la dan? → **uno**.  
   Relación: **1:N**.

2. **¿En qué tabla va la clave ajena? ¿Cómo la llamarías?**  
   Va en la tabla **`clases`** (el lado del «muchos»). Se llamaría **`monitor_id`**.

3. **Tabla Markdown en el lado equivocado y explicación:**

| id | nombre | email | clase_id |
|---:|---|---|---|
| 1 | Carla Navarro | carla@gym.com | **1, 4, 7** ❌ |

   **Por qué falla:** En el modelo relacional cada celda solo puede guardar un único valor atómico; no se pueden meter varios identificadores separados por comas ni repetir filas del monitor copiando sus datos personales una y otra vez.

4. **¿Debe ser `NOT NULL`? ¿Por qué?**  
   Sí, debe ser `NOT NULL` porque el enunciado dice textualmente que «cada clase la da un monitor»; por lo tanto, no puede existir una clase programada sin un monitor asignado.

5. **¿Qué tabla hay que crear primero?**  
   Hay que crear primero la tabla **`monitores`**, porque `clases` hace referencia a ella a través de su clave ajena y no se puede apuntar a una tabla que todavía no existe.

---

## A4 — Socios y tarjetas

1. **¿Qué pasaría si quitásemos `UNIQUE` de `socio_id`?**  
   La relación pasaría a ser de 1:N (uno a muchos), lo que permitiría que a un mismo socio se le asignaran varias tarjetas diferentes, violando la regla del gimnasio («un socio solo tiene una tarjeta»).  
   *Ejemplo de datos inválido permitido:*

| id | codigo | activa | socio_id |
|---:|---|---|---:|
| 1 | TJ-0001 | TRUE | 1 |
| 8 | TJ-0008 | TRUE | 1 ❌ (El socio 1 tendría 2 tarjetas) |

2. **Hay dos columnas `UNIQUE` en `tarjetas`. ¿Qué evita cada una?**  
   - **`UNIQUE` en `codigo`:** Evita que existan dos tarjetas físicas distintas con el mismo código identificador duplicado.  
   - **`UNIQUE` en `socio_id`:** Evita que a un mismo socio se le asigne más de una tarjeta.

3. **Otra relación 1:1 de la vida real fuera del gimnasio:**  
   - **Persona – Pasaporte (vigente).**  
   - **En qué tabla va la clave ajena:** En la tabla `pasaportes` (`persona_id UNIQUE NOT NULL`), ya que el pasaporte depende de la persona y una persona puede existir temporalmente sin tener pasaporte.

---

## A5 — Monitores y especialidades

1. **Las dos preguntas y tipo de relación:**  
   - Un monitor, ¿cuántas especialidades tiene? → **muchas**.  
   - Una especialidad, ¿cuántos monitores la tienen? → **muchos**.  
   Relación: **N:M** (muchos a muchos).

2. **¿Qué tablas necesitas?**  
   Necesitamos 3 tablas: `monitores`, `especialidades` y la tabla intermedia **`monitor_especialidades`**.

3. **Columnas y restricciones de cada tabla:**  
   - **`monitores`**: `id` (PK), `dni` (`UNIQUE NOT NULL`), `nombre` (`NOT NULL`), `email` (`UNIQUE NOT NULL`).  
   - **`especialidades`**: `id` (PK), `nombre` (`UNIQUE NOT NULL`).  
   - **`monitor_especialidades`**: `id` (PK), `monitor_id` (FK a `monitores` `NOT NULL`), `especialidad_id` (FK a `especialidades` `NOT NULL`), `UNIQUE (monitor_id, especialidad_id)`.

4. **¿Qué evita el `UNIQUE` de la tabla intermedia?**  
   Evita que se asigne dos veces la misma especialidad al mismo monitor (impide duplicados en la pareja monitor-especialidad).

5. **¿Qué tienen en común `reservas` y tu tabla intermedia? ¿En qué se diferencian?**  
   - **En común:** Ambas son tablas intermedias que resuelven una relación N:M conectando dos tablas mediante dos claves ajenas y una restricción `UNIQUE` compuesta.  
   - **En qué se diferencian:** `reservas` guarda un atributo propio de la relación (`fecha_reserva`), mientras que `monitor_especialidades` solo vincula las dos entidades sin datos adicionales.

---

## A6 — Otras relaciones

1. **País – ciudad:**  
   - Un país tiene muchas ciudades; una ciudad pertenece a un país.  
   - Relación **1:N**.  
   - Clave ajena: `pais_id` en la tabla **`ciudades`**.

2. **Persona – pasaporte:**  
   - Una persona tiene un pasaporte; un pasaporte pertenece a una persona.  
   - Relación **1:1**.  
   - Clave ajena: `persona_id` (`UNIQUE`) en la tabla **`pasaportes`**.

3. **Alumno – asignatura:**  
   - Un alumno cursa muchas asignaturas; una asignatura tiene muchos alumnos.  
   - Relación **N:M**.  
   - Solución: Tabla intermedia **`matriculas`** (con `alumno_id` y `asignatura_id`).

4. **Cliente – pedido:**  
   - Un cliente realiza muchos pedidos; un pedido pertenece a un solo cliente.  
   - Relación **1:N**.  
   - Clave ajena: `cliente_id` en la tabla **`pedidos`**.

5. **Película – actor:**  
   - Una película tiene muchos actores; un actor actúa en muchas películas.  
   - Relación **N:M**.  
   - Solución: Tabla intermedia **`reparto`** o **`actuaciones`** (con `pelicula_id` y `actor_id`).  
   - *¿Dónde guardarías el nombre del personaje?:* Como columna adicional en la tabla intermedia (`personaje VARCHAR(100)`).

6. **Autor – libro:**  
   - Si consideramos que cada libro solo puede tener un autor principal, sería **1:N** (`autor_id` en `libros`).  
   - Si consideramos coautorías (libros escritos por varios autores), es **N:M** (tabla intermedia `autores_libros`).  
   - *Dato que falta:* Saber si el modelo permite o no que un libro esté escrito por varios autores a la vez.

7. **Furniro: usuario – pedido (*User – Order*):**  
   - Un usuario realiza muchos pedidos; un pedido pertenece a un único usuario.  
   - Relación **1:N**.  
   - Clave ajena: `user_id` en la tabla **`orders`**.

8. **Furniro: pedido – producto (*Order – Product*):**  
   - Un pedido incluye varios productos; un producto puede estar en varios pedidos.  
   - Relación **N:M**.  
   - Solución: Tabla intermedia **`order_items`** o **`lineas_pedido`** (con `order_id` y `product_id`).  
   - *Datos a guardar en la intermedia:* `cantidad` de unidades y `precio_unitario` (precio al que se compró en ese momento).

---

## B3 — Predicciones, errores y explicación

### B3.1 — Un socio con un plan que no existe
- **Predicción antes de ejecutar:** Fallará porque el `plan_id` 99 no existe en la tabla `planes`.
- **Línea del error real:**  
  `ERROR: insert or update on table "socios" violates foreign key constraint "socios_plan_id_fkey"`  
  `DETAIL: Key (plan_id)=(99) is not present in table "planes".`
- **Traducción:** La inserción o actualización en la tabla «socios» viola la restricción de clave ajena «socios_plan_id_fkey». Detalle: La clave (plan_id)=(99) no está presente en la tabla «planes».
- **Qué clave lo ha impedido:** La **clave ajena (FOREIGN KEY)** `plan_id REFERENCES planes(id)`.

### B3.2 — Un socio con el email de Ana
- **Predicción antes de ejecutar:** Fallará porque ya existe un socio con el email `ana@gym.com` y la columna email tiene restricción de unicidad.
- **Línea del error real:**  
  `ERROR: duplicate key value violates unique constraint "socios_email_key"`  
  `DETAIL: Key (email)=(ana@gym.com) already exists.`
- **Traducción:** El valor de clave duplicado viola la restricción de unicidad «socios_email_key». Detalle: La clave (email)=(ana@gym.com) ya existe.
- **Qué clave lo ha impedido:** La **clave alternativa (`UNIQUE`)** sobre la columna `email`.

### B3.3 — Una segunda tarjeta para Ana
- **Predicción antes de ejecutar:** Fallará porque Ana (socio 1) ya tiene una tarjeta asignada y la columna `socio_id` en `tarjetas` es `UNIQUE`.
- **Línea del error real:**  
  `ERROR: duplicate key value violates unique constraint "tarjetas_socio_id_key"`  
  `DETAIL: Key (socio_id)=(1) already exists.`
- **Traducción:** El valor de clave duplicado viola la restricción de unicidad «tarjetas_socio_id_key». Detalle: La clave (socio_id)=(1) ya existe.
- **Qué clave lo ha impedido:** La restricción **`UNIQUE` sobre la clave ajena `socio_id`** en la tabla `tarjetas`.

### B3.4 — Ana reserva otra vez el Spinning del lunes
- **Predicción antes de ejecutar:** Fallará porque la combinación del socio 1 y la clase 1 ya está registrada en la tabla `reservas`.
- **Línea del error real:**  
  `ERROR: duplicate key value violates unique constraint "reservas_socio_id_clase_id_key"`  
  `DETAIL: Key (socio_id, clase_id)=(1, 1) already exists.`
- **Traducción:** El valor de clave duplicado viola la restricción de unicidad «reservas_socio_id_clase_id_key». Detalle: La clave (socio_id, clase_id)=(1, 1) ya existe.
- **Qué clave lo ha impedido:** La restricción **`UNIQUE (socio_id, clase_id)`** (clave alternativa compuesta).

### B3.5 — Una reserva para una clase que no existe
- **Predicción antes de ejecutar:** Fallará porque no existe ninguna clase con `id = 50`.
- **Línea del error real:**  
  `ERROR: insert or update on table "reservas" violates foreign key constraint "reservas_clase_id_fkey"`  
  `DETAIL: Key (clase_id)=(50) is not present in table "clases".`
- **Traducción:** La inserción o actualización en la tabla «reservas» viola la restricción de clave ajena «reservas_clase_id_fkey». Detalle: La clave (clase_id)=(50) no está presente en la tabla «clases».
- **Qué clave lo ha impedido:** La **clave ajena (FOREIGN KEY)** `clase_id REFERENCES clases(id)`.

### B3.6 — Borrar el plan Básico
- **Predicción antes de ejecutar:** Fallará porque hay socios registrados asociados a ese plan (`plan_id = 1`).
- **Línea del error real:**  
  `ERROR: update or delete on table "planes" violates foreign key constraint "socios_plan_id_fkey" on table "socios"`  
  `DETAIL: Key (id)=(1) is still referenced from table "socios".`
- **Traducción:** La actualización o borrado en la tabla «planes» viola la restricción de clave ajena «socios_plan_id_fkey» en la tabla «socios». Detalle: La clave (id)=(1) todavía está referenciada desde la tabla «socios».
- **Qué clave lo ha impedido:** La **clave ajena (FOREIGN KEY)** `plan_id` de la tabla `socios` que protege la integridad referencial.

### B3.7 — Borrar el plan Mañanas
- **Predicción antes de ejecutar:** Se ejecutará correctamente y borrará 1 fila porque ningún socio tiene contratado el plan Mañanas.
- **Resultado real:**  
  `DELETE 1` (Se borró sin errores).

### B3.8 — ¿Por qué B3.6 falla y B3.7 funciona?
Porque PostgreSQL protege la integridad referencial. El plan «Básico» tiene socios vinculados a él; si se borrara, esos socios quedarían apuntando a un plan inexistente (datos huérfanos). En cambio, el plan «Mañanas» no está asignado a ningún socio, por lo que puede eliminarse sin romper ninguna relación.

---

## B4.11 — Por qué Ana aparece tres veces

En la consulta 6, Ana Pérez aparece tres veces porque **ha realizado tres reservas distintas** (para Spinning, Pilates y Crossfit). La consulta parte de la tabla `reservas`, donde cada fila representa una reserva individual; al hacer `INNER JOIN` con `socios`, el nombre del socio se repite por cada reserva que haya registrado. **No es ningún error**, es el comportamiento correcto y esperado.

---

## B6 — Explicaciones finales

1. **¿Qué diferencia hay entre una clave primaria y una clave `UNIQUE`?**  
   Solo puede haber una clave primaria por tabla y no admite valores nulos (`NOT NULL`), mientras que puede haber múltiples columnas o restricciones `UNIQUE` en la misma tabla y por defecto sí admiten valores nulos si no se añade `NOT NULL`.

2. **¿Por qué una clave ajena sí puede repetirse?**  
   Porque representa el lado «muchos» de una relación; por ejemplo, muchos socios pueden compartir y apuntar al mismo plan.

3. **En una relación 1:N, ¿en qué lado va la clave ajena? ¿Por qué no en el otro?**  
   Va siempre en el lado «muchos» (el hijo). No va en el otro lado porque en una celda relacional solo cabe un valor único, y de ponerlo en el lado 1 tendríamos que almacenar listas de valores o duplicar filas enteras innecesariamente.

4. **¿Qué convierte una relación 1:N en una 1:1?**  
   Poner una restricción **`UNIQUE`** sobre la clave ajena, garantizando que cada registro del lado relacionado solo pueda estar vinculado como máximo una vez.

5. **¿Por qué una relación N:M necesita una tabla intermedia?**  
   Porque ninguna de las dos entidades puede albergar la clave ajena de la otra sin almacenar múltiples valores por celda o duplicar registros; la tabla intermedia convierte la relación N:M en dos relaciones 1:N limpias.

6. **¿Por qué `fecha_reserva` está en `reservas` y no en `socios` ni en `clases`?**  
   Porque la fecha describe el momento exacto en el que se produjo la reserva concreta; no es una cualidad permanente del socio ni un dato intrínseco de la clase.

---
titulo: "SELECT, WHERE y ORDER BY"
modulo: sql
orden: 2
estado: lista
# Muestra al inicio un índice con enlaces a cada sección (##)
indice: true
---

Con tres palabras de SQL ya puedes responder muchas preguntas: `SELECT` elige qué columnas ver, `WHERE` elige qué filas y `ORDER BY` las ordena. Todos los ejemplos usan la base `tienda_escolar.db` de la lección 2.1.

> **Antes de empezar:** si todavía no tienes la base de datos, descárgala en la [lección 2.1](/sql/bases-de-datos-relacionales/#la-base-de-datos-de-la-tienda-escolar) y ábrela como se explica allí.

## SELECT: elegir columnas

```sql
SELECT nombre, categoria
FROM productos;
```

Se escriben las columnas que quieres ver, separadas por comas, y después `FROM` con el nombre de la tabla. `SELECT *` trae todas las columnas.

### Calcular columnas nuevas y ponerles nombre con AS

```sql
SELECT fecha, jornada, unidades, precio_unitario,
       unidades * precio_unitario AS ingreso
FROM ventas
LIMIT 3;
```

| fecha | jornada | unidades | precio_unitario | ingreso |
| --- | --- | --- | --- | --- |
| 2026-02-02 | Mañana | 33 | 2500 | 82500 |
| 2026-02-02 | Mañana | 20 | 3000 | 60000 |
| 2026-02-02 | Mañana | 44 | 2000 | 88000 |

`AS` le pone un nombre (alias) a la columna calculada. La columna `ingreso` no existe en la tabla: se calcula en el momento de la consulta.

### DISTINCT: los valores distintos

```sql
SELECT DISTINCT clima
FROM dias;
```

Devuelve Soleado, Nublado y Lluvioso: cada valor una sola vez. Es la forma de revisar la consistencia de una columna, como en la lección 1.4.

## WHERE: elegir filas

`WHERE` se queda solo con las filas que cumplen una condición.

```sql
SELECT *
FROM productos
WHERE categoria = 'Bebida';
```

Devuelve el Jugo y el Agua. El texto se escribe entre **comillas simples**; los números, sin comillas.

### Operadores de comparación

| Operador | Significado | Ejemplo |
| --- | --- | --- |
| `=` | Igual a | `clima = 'Lluvioso'` |
| `<>` o `!=` | Distinto de | `jornada <> 'Tarde'` |
| `>` `<` | Mayor que, menor que | `unidades > 30` |
| `>=` `<=` | Mayor o igual, menor o igual | `unidades >= 60` |

```sql
SELECT *
FROM ventas
WHERE unidades >= 60;
```

| venta_id | fecha | jornada | producto_id | unidades | precio_unitario |
| --- | --- | --- | --- | --- | --- |
| 649 | 2026-04-15 | Mañana | 5 | 66 | 1500 |
| 1097 | 2026-06-02 | Mañana | 5 | 63 | 1500 |

Las dos ventas más grandes del semestre son de galletas (producto 5), y las dos ocurrieron en semana de exámenes.

### Combinar condiciones: AND, OR y NOT

```sql
-- Viernes lluviosos
SELECT fecha, dia_semana, clima
FROM dias
WHERE clima = 'Lluvioso' AND dia_semana = 'Viernes';
```

Devuelve tres días: 10 de abril, 8 de mayo y 22 de mayo. Las líneas que empiezan con `--` son comentarios: SQL las ignora.

| Operador | La fila se incluye cuando | Ejemplo |
| --- | --- | --- |
| `AND` | Se cumplen las dos condiciones | `clima = 'Lluvioso' AND dia_semana = 'Viernes'` |
| `OR` | Se cumple al menos una | `clima = 'Lluvioso' OR clima = 'Nublado'` |
| `NOT` | No se cumple la condición | `NOT clima = 'Soleado'` |

> **Ojo con mezclar AND y OR:** `AND` se evalúa antes que `OR`, como la multiplicación antes que la suma. Si combinas los dos, usa paréntesis para dejar claro qué va junto: `WHERE jornada = 'Tarde' AND (clima = 'Lluvioso' OR clima = 'Nublado')`.

### Atajos: IN, BETWEEN y LIKE

```sql
-- IN: el valor está en una lista
SELECT * FROM productos
WHERE categoria IN ('Bebida', 'Fruta');            -- Jugo, Agua y Vaso de fruta

-- BETWEEN: el valor está en un rango (incluye los dos extremos)
SELECT fecha, dia_semana, clima FROM dias
WHERE fecha BETWEEN '2026-04-13' AND '2026-04-17'; -- la semana de exámenes de abril

-- LIKE: el texto sigue un patrón
SELECT * FROM productos
WHERE nombre LIKE 'A%';                            -- Arepa con queso y Agua
```

En `LIKE`, el signo `%` significa "cualquier cantidad de caracteres" y `_` significa "exactamente un carácter". `'A%'` es "empieza con A"; `'%fruta%'` es "contiene fruta".

> **Conexión con la lección 1.2:** `BETWEEN` funciona con fechas porque están guardadas en formato ISO (AAAA-MM-DD). En ese formato, el orden alfabético coincide con el orden del calendario. Con fechas como "13/04/2026", el rango no funcionaría.

> **Ojo con las mayúsculas:** `WHERE clima = 'lluvioso'` devuelve 0 filas, porque en la base el valor está escrito "Lluvioso". Con `=`, SQLite distingue mayúsculas de minúsculas. Es el mismo problema de "MEDELLIN" y "Medellín" de la lección 1.4.

### Valores vacíos: IS NULL

En SQL, un valor vacío se llama `NULL`. Para buscarlo se usa `IS NULL` o `IS NOT NULL`, nunca `= NULL`:

```sql
SELECT * FROM ventas WHERE unidades IS NULL;
```

En esta base no hay valores vacíos, así que la consulta no devuelve filas. Pero la usarás mucho con datos reales.

## ORDER BY: ordenar

```sql
SELECT fecha, jornada, producto_id, unidades
FROM ventas
ORDER BY unidades DESC, fecha
LIMIT 5;
```

| fecha | jornada | producto_id | unidades |
| --- | --- | --- | --- |
| 2026-04-15 | Mañana | 5 | 66 |
| 2026-06-02 | Mañana | 5 | 63 |
| 2026-02-06 | Mañana | 5 | 57 |
| 2026-02-26 | Mañana | 1 | 57 |
| 2026-03-06 | Mañana | 5 | 57 |

- `DESC` ordena de mayor a menor. `ASC` (de menor a mayor) es el orden por defecto, así que no hace falta escribirlo.
- Se puede ordenar por varias columnas: primero por unidades y, en caso de empate, por fecha. Aquí hay tres ventas empatadas con 57 unidades.
- `LIMIT 5` se queda con las primeras cinco filas. Combinado con `ORDER BY`, responde preguntas como "¿cuáles fueron las cinco ventas más grandes?".

También se puede ordenar por una columna calculada, usando su alias:

```sql
SELECT fecha, jornada, unidades, precio_unitario,
       unidades * precio_unitario AS ingreso
FROM ventas
ORDER BY ingreso DESC
LIMIT 1;
```

La venta con más ingreso fue el 26 de febrero en la mañana: 57 empanadas a $2.500, es decir, $142.500.

## El orden de escritura

Las partes de una consulta siempre se escriben en este orden:

```sql
SELECT columnas
FROM tabla
WHERE condición
ORDER BY columna
LIMIT número;
```

Si cambias el orden, por ejemplo escribiendo `WHERE` antes de `FROM`, SQL responde con un error de sintaxis.

## Practica

<div class="pregunta">

**1. ¿Qué productos son de la categoría Snack?**

<details>
<summary>Ver respuesta</summary>

```sql
SELECT nombre FROM productos WHERE categoria = 'Snack';
```

Galletas y Papas fritas.

</details>

</div>

<div class="pregunta">

**2. ¿Qué días de marzo fueron lluviosos? Muéstralos en orden de fecha.**

<details>
<summary>Ver respuesta</summary>

```sql
SELECT fecha, dia_semana
FROM dias
WHERE clima = 'Lluvioso' AND mes = 'Marzo'
ORDER BY fecha;
```

Cinco días: 3, 4, 5, 12 y 26 de marzo.

</details>

</div>

<div class="pregunta">

**3. ¿Cuáles fueron las tres ventas de agua (producto 4) con más unidades?**

<details>
<summary>Ver respuesta</summary>

```sql
SELECT fecha, jornada, unidades
FROM ventas
WHERE producto_id = 4
ORDER BY unidades DESC, fecha
LIMIT 3;
```

17 de abril en la mañana (37), 5 de junio en la mañana (32) y 27 de abril en la mañana (31).

</details>

</div>

<div class="pregunta">

**4. ¿Qué días de las semanas de exámenes fueron lluviosos?**

<details>
<summary>Ver respuesta</summary>

```sql
SELECT fecha, dia_semana
FROM dias
WHERE semana_examenes = 1 AND clima = 'Lluvioso';
```

14 y 15 de abril, y 2 de junio.

</details>

</div>

<div class="pregunta">

**5. ¿A qué precios se ha vendido la empanada (producto 1)?**

<details>
<summary>Ver respuesta</summary>

```sql
SELECT DISTINCT precio_unitario
FROM ventas
WHERE producto_id = 1;
```

A $2.500 y a $2.800. El precio subió el 6 de abril.

</details>

</div>

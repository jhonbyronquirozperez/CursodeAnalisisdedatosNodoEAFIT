---
titulo: "Agregaciones con GROUP BY y HAVING"
modulo: sql
orden: 3
estado: lista
# Muestra al inicio un índice con enlaces a cada sección (##)
indice: true
---

Hasta ahora cada consulta devolvía filas de la tabla. Pero las preguntas de negocio casi nunca piden filas sueltas: piden totales, promedios y comparaciones. ¿Qué producto vende más? ¿Cuánto ingresa la tienda por mes? Para eso están las agregaciones.

> **Antes de empezar:** si todavía no tienes la base de datos, descárgala en la [lección 2.1](/sql/bases-de-datos-relacionales/#la-base-de-datos-de-la-tienda-escolar) y ábrela como se explica allí.

## Funciones de agregación

Una función de agregación toma muchas filas y devuelve un solo valor.

| Función | Qué calcula |
| --- | --- |
| `COUNT(*)` | Cuántas filas hay |
| `COUNT(DISTINCT columna)` | Cuántos valores distintos hay en una columna |
| `SUM(columna)` | La suma |
| `AVG(columna)` | El promedio |
| `MIN(columna)` / `MAX(columna)` | El menor y el mayor |

```sql
SELECT COUNT(*)                AS filas,
       SUM(unidades)           AS total_unidades,
       ROUND(AVG(unidades), 1) AS promedio,
       MIN(unidades)           AS minimo,
       MAX(unidades)           AS maximo
FROM ventas;
```

| filas | total_unidades | promedio | minimo | maximo |
| --- | --- | --- | --- | --- |
| 1204 | 27701 | 23.0 | 2 | 66 |

`ROUND(valor, 1)` redondea a un decimal. Las agregaciones también funcionan con cálculos:

```sql
SELECT SUM(unidades * precio_unitario) AS ingreso_total
FROM ventas;            -- 59566400: la tienda ingresó $59.566.400 en el semestre

SELECT COUNT(DISTINCT fecha) AS dias_con_ventas
FROM ventas;            -- 86
```

## GROUP BY: un resultado por grupo

`GROUP BY` divide las filas en grupos y calcula la agregación para cada grupo.

```sql
SELECT producto_id, SUM(unidades) AS total_unidades
FROM ventas
GROUP BY producto_id
ORDER BY total_unidades DESC;
```

| producto_id | total_unidades |
| --- | --- |
| 5 | 6210 |
| 1 | 4956 |
| 3 | 4329 |
| 6 | 4129 |
| 2 | 3359 |
| 4 | 2711 |
| 7 | 2007 |

Se lee así: "agrupa las ventas por producto y suma las unidades de cada grupo". El producto 5 (Galletas) es el que más unidades vende. Para ver los nombres de los productos al lado de los números, más adelante unirás las tablas con `JOIN`, en la lección 2.4.

Ahora con el ingreso:

```sql
SELECT producto_id, SUM(unidades * precio_unitario) AS ingreso
FROM ventas
GROUP BY producto_id
ORDER BY ingreso DESC;
```

| producto_id | ingreso |
| --- | --- |
| 1 | 13170900 |
| 2 | 10077000 |
| 5 | 9315000 |
| 3 | 8658000 |
| 6 | 8258000 |
| 7 | 6021000 |
| 4 | 4066500 |

Las galletas (5) son las que más unidades venden, pero la empanada (1) es la que más dinero deja. Es la misma lección de las tarjetas A y B de la primera actividad del curso: "lo más vendido" depende de si se mide en unidades o en dinero.

> **Conexión con Excel:** `GROUP BY` es una tabla dinámica escrita en código. La columna de `GROUP BY` va en las filas de la tabla dinámica, y la función de agregación va en los valores.

### Más ejemplos

```sql
-- ¿Cuántos días de cada clima hubo?
SELECT clima, COUNT(*) AS dias
FROM dias
GROUP BY clima
ORDER BY dias DESC;          -- Soleado 37, Nublado 27, Lluvioso 22

-- ¿Se vende más en la mañana o en la tarde?
SELECT jornada, ROUND(AVG(unidades), 1) AS promedio_unidades
FROM ventas
GROUP BY jornada;            -- Mañana 27.0, Tarde 19.0
```

### Agrupar por varias columnas

```sql
SELECT producto_id, precio_unitario,
       COUNT(*) AS registros,
       ROUND(AVG(unidades), 1) AS promedio_unidades
FROM ventas
WHERE producto_id = 1
GROUP BY producto_id, precio_unitario;
```

| producto_id | precio_unitario | registros | promedio_unidades |
| --- | --- | --- | --- |
| 1 | 2500 | 78 | 30.2 |
| 1 | 2800 | 94 | 27.7 |

Cuando la empanada subió de $2.500 a $2.800, el promedio de unidades por jornada bajó de 30,2 a 27,7.

### Agrupar por mes con substr

La fecha está guardada como texto en formato `AAAA-MM-DD`. `substr(fecha, 1, 7)` toma los primeros 7 caracteres, es decir, el año y el mes:

```sql
SELECT substr(fecha, 1, 7) AS anio_mes,
       SUM(unidades * precio_unitario) AS ingreso
FROM ventas
GROUP BY anio_mes
ORDER BY anio_mes;
```

| anio_mes | ingreso |
| --- | --- |
| 2026-02 | 13973500 |
| 2026-03 | 12772000 |
| 2026-04 | 13350000 |
| 2026-05 | 12933500 |
| 2026-06 | 6537400 |

Junio tiene la mitad del ingreso porque las clases terminaron el 12 de junio. Antes de sacar conclusiones, revisa siempre si los grupos son comparables.

> **Ojo con el orden de los grupos:** `GROUP BY` no garantiza ningún orden. Si agrupas la tabla de días por `mes`, los meses salen en orden alfabético (Abril, Febrero, Junio...). Para controlar el orden, agrega siempre `ORDER BY`.

## HAVING: filtrar los grupos

`WHERE` filtra filas **antes** de agrupar. `HAVING` filtra grupos **después** de agrupar.

```sql
-- Días en que la tienda vendió más de 400 unidades
SELECT fecha, SUM(unidades) AS total
FROM ventas
GROUP BY fecha
HAVING SUM(unidades) > 400
ORDER BY total DESC;
```

| fecha | total |
| --- | --- |
| 2026-04-17 | 432 |
| 2026-06-05 | 422 |

Los dos son el viernes de una semana de exámenes.

Si intentas filtrar el total con `WHERE`, aparece un error:

```sql
SELECT producto_id, SUM(unidades)
FROM ventas
WHERE SUM(unidades) > 1000      -- Error: misuse of aggregate: SUM()
GROUP BY producto_id;
```

El error ocurre porque, cuando se aplica `WHERE`, los grupos todavía no existen.

### WHERE y HAVING en la misma consulta

```sql
-- En la jornada de la tarde, ¿qué productos venden en promedio 20 unidades o más?
SELECT producto_id, ROUND(AVG(unidades), 1) AS promedio
FROM ventas
WHERE jornada = 'Tarde'
GROUP BY producto_id
HAVING AVG(unidades) >= 20
ORDER BY promedio DESC;
```

| producto_id | promedio |
| --- | --- |
| 5 | 29.2 |
| 1 | 23.5 |
| 3 | 21.1 |
| 6 | 20.6 |

Primero `WHERE` se queda con las ventas de la tarde. Después `GROUP BY` las agrupa por producto. Al final `HAVING` se queda con los grupos que cumplen la condición.

## El orden en que SQL ejecuta una consulta

SQL no ejecuta la consulta en el orden en que se escribe:

<figure class="orden-ejecucion" aria-label="Orden en que SQL ejecuta una consulta">
<ol>
<li><span class="oe-num">Paso 1</span><code class="oe-clausula">FROM</code><span class="oe-texto">Elige la tabla</span></li>
<li><span class="oe-num">Paso 2</span><code class="oe-clausula">WHERE</code><span class="oe-texto">Filtra las filas</span></li>
<li><span class="oe-num">Paso 3</span><code class="oe-clausula">GROUP BY</code><span class="oe-texto">Forma los grupos</span></li>
<li><span class="oe-num">Paso 4</span><code class="oe-clausula">HAVING</code><span class="oe-texto">Filtra los grupos</span></li>
<li><span class="oe-num">Paso 5</span><code class="oe-clausula">SELECT</code><span class="oe-texto">Calcula las columnas del resultado</span></li>
<li><span class="oe-num">Paso 6</span><code class="oe-clausula">ORDER BY</code><span class="oe-texto">Ordena el resultado</span></li>
<li><span class="oe-num">Paso 7</span><code class="oe-clausula">LIMIT</code><span class="oe-texto">Recorta el número de filas</span></li>
</ol>
</figure>

| Paso | Cláusula | Qué hace |
| --- | --- | --- |
| 1 | `FROM` | Elige la tabla |
| 2 | `WHERE` | Filtra las filas |
| 3 | `GROUP BY` | Forma los grupos |
| 4 | `HAVING` | Filtra los grupos |
| 5 | `SELECT` | Calcula las columnas del resultado |
| 6 | `ORDER BY` | Ordena el resultado |
| 7 | `LIMIT` | Recorta el número de filas |

Este orden explica dos reglas que confunden al principio:

- En `WHERE` no se pueden usar agregaciones, porque los grupos se forman después.
- En `ORDER BY` sí se puede usar un alias del `SELECT`, como `total`, porque el `SELECT` ya se calculó.

> **Ojo con las columnas que no están en GROUP BY:** cada columna del `SELECT` debe estar en el `GROUP BY` o dentro de una función de agregación. SQLite permite romper esa regla y devuelve un valor cualquiera del grupo: `SELECT producto_id, fecha, SUM(unidades) FROM ventas GROUP BY producto_id` muestra una fecha sin sentido. PostgreSQL y la mayoría de los motores dan error. Respeta la regla para que tus consultas funcionen en cualquier motor.

## Practica

<div class="pregunta">

**1. ¿Cuántos días soleados hubo en el semestre?**

<details>
<summary>Ver respuesta</summary>

```sql
SELECT COUNT(*) FROM dias WHERE clima = 'Soleado';
```

37 días.

</details>

</div>

<div class="pregunta">

**2. ¿Cuánto ingresó la tienda en cada jornada?**

<details>
<summary>Ver respuesta</summary>

```sql
SELECT jornada, SUM(unidades * precio_unitario) AS ingreso
FROM ventas
GROUP BY jornada;
```

Mañana: $35.026.600. Tarde: $24.539.800.

</details>

</div>

<div class="pregunta">

**3. ¿Qué mes tuvo más días lluviosos?**

<details>
<summary>Ver respuesta</summary>

```sql
SELECT mes, COUNT(*) AS dias_lluviosos
FROM dias
WHERE clima = 'Lluvioso'
GROUP BY mes
ORDER BY dias_lluviosos DESC;
```

Abril, con 7 días lluviosos.

</details>

</div>

<div class="pregunta">

**4. ¿En qué meses el ingreso superó los $13.000.000?**

<details>
<summary>Ver respuesta</summary>

```sql
SELECT substr(fecha, 1, 7) AS anio_mes,
       SUM(unidades * precio_unitario) AS ingreso
FROM ventas
GROUP BY anio_mes
HAVING SUM(unidades * precio_unitario) > 13000000
ORDER BY ingreso DESC;
```

Febrero ($13.973.500) y abril ($13.350.000).

</details>

</div>

<div class="pregunta">

**5. ¿Qué productos tuvieron alguna venta de 50 unidades o más en una sola jornada?**

<details>
<summary>Ver respuesta</summary>

```sql
SELECT producto_id, MAX(unidades) AS maximo
FROM ventas
GROUP BY producto_id
HAVING MAX(unidades) >= 50;
```

Tres productos: la Empanada (1), con 57; el Jugo (3), con 52, y las Galletas (5), con 66.

</details>

</div>

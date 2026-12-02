---
titulo: "Bases de datos relacionales"
modulo: sql
orden: 1
estado: lista
# Muestra al inicio un índice con enlaces a cada sección (##)
indice: true
---

Hasta ahora has trabajado con archivos: CSV, hojas de cálculo, JSON. Funcionan bien mientras los datos son pocos y los usa una sola persona. Cuando los datos crecen, cambian todos los días y muchas personas los consultan al mismo tiempo, se guardan en una **base de datos**. En esta lección vas a entender cómo se organiza una base de datos relacional y vas a hacer tu primera consulta en SQL.

## Qué es una base de datos relacional

Una base de datos es un sistema que almacena, organiza y protege datos para que se puedan consultar. **Relacional** significa que los datos se organizan en **tablas** que se conectan entre sí.

| Concepto | Qué es | En una hoja de cálculo |
| --- | --- | --- |
| Tabla | Un conjunto de datos sobre un mismo tema | Una hoja |
| Fila o registro | Un elemento: una venta, un producto, un día | Una fila |
| Columna o campo | Una característica de cada elemento | Una columna |
| Tipo de dato | Qué clase de valor guarda cada columna: `INTEGER` (entero), `REAL` (decimal), `TEXT` (texto) | El formato de la celda |
| Clave primaria | La columna que identifica cada fila sin repetirse | No existe: en Excel dos filas pueden ser idénticas |
| Clave foránea | Una columna que apunta a la clave primaria de otra tabla | Lo más parecido es un BUSCARV |

> **Conexión con la lección 1.2:** allí nos preguntamos si una base de datos es un formato de datos. No lo es: es un sistema que guarda, organiza y protege los datos. El archivo `tienda_escolar.db` tiene un formato, pero la base de datos es todo lo que permite consultarlo.

## Por qué dividir los datos en varias tablas

Imagina las ventas de la tienda escolar en una sola tabla gigante:

| fecha | dia_semana | clima | jornada | producto | categoria | unidades | precio |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 2026-02-02 | Lunes | Soleado | Mañana | Empanada | Comida | 33 | 2500 |
| 2026-02-02 | Lunes | Soleado | Mañana | Arepa con queso | Comida | 20 | 3000 |
| 2026-02-02 | Lunes | Soleado | Mañana | Jugo | Bebida | 44 | 2000 |

Con 1.204 ventas, esa tabla tiene tres problemas:

- **Repetición:** la palabra "Comida" se escribiría 344 veces, y el clima de cada día se repetiría 14 veces, una por cada producto en cada jornada.
- **Inconsistencia:** si alguien escribe "comida" o "Medellin" en una sola fila, aparecen los errores de la lección 1.4.
- **Actualización:** si la categoría "Snack" cambia de nombre, habría que corregir cientos de filas.

La solución de una base de datos relacional es guardar **cada cosa una sola vez, en su propia tabla**, y conectar las tablas con claves. "Comida" se escribe dos veces en la tabla de productos, y el clima de cada día, una sola vez en la tabla de días.

## La base de datos de la tienda escolar

[Descargar tienda_escolar.db](https://drive.google.com/file/d/1jZ4VKYEnnOZucJE5v-Krne3Roi6YFszK/view?usp=drive_link "botón")
[Descargar tienda_escolar.sql](https://drive.google.com/file/d/1D2iexSavZ5_HAs6Mk4oYjcGRpYpq0UrW/view?usp=drive_link "botón")

La base tiene las ventas de la tienda escolar de febrero a junio de 2026, en tres tablas (los datos son ficticios):

<figure class="diagrama-bd" aria-label="Diagrama de la base de datos: las tablas dias, ventas y productos y cómo se conectan">
<div class="bd-grilla">
<div class="bd-tabla bd-izquierda">
<p class="bd-nombre bd-r2">dias</p>
<p class="bd-col bd-r3">fecha <abbr class="bd-pk" title="Clave primaria">PK</abbr></p>
<p class="bd-col bd-r4">dia_semana</p>
<p class="bd-col bd-r5">mes</p>
<p class="bd-col bd-r6">clima</p>
<p class="bd-col bd-r7 bd-ultima">semana_examenes</p>
</div>
<div class="bd-rel bd-rel-izquierda bd-r3"><span class="bd-uno">1</span><span class="bd-texto">dias.fecha → ventas.fecha</span><span class="bd-muchos">N</span><span class="sr-only">Relación uno a muchos: cada día aparece en muchas ventas.</span></div>
<div class="bd-tabla bd-centro">
<p class="bd-nombre bd-r1">ventas</p>
<p class="bd-col bd-r2">venta_id <abbr class="bd-pk" title="Clave primaria">PK</abbr></p>
<p class="bd-col bd-r3">fecha <abbr class="bd-fk" title="Clave foránea">FK</abbr></p>
<p class="bd-col bd-r4">jornada</p>
<p class="bd-col bd-r5">producto_id <abbr class="bd-fk" title="Clave foránea">FK</abbr></p>
<p class="bd-col bd-r6">unidades</p>
<p class="bd-col bd-r7 bd-ultima">precio_unitario</p>
</div>
<div class="bd-rel bd-rel-derecha bd-r5"><span class="bd-muchos">N</span><span class="bd-texto">ventas.producto_id → productos.producto_id</span><span class="bd-uno">1</span><span class="sr-only">Relación uno a muchos: cada producto aparece en muchas ventas.</span></div>
<div class="bd-tabla bd-derecha">
<p class="bd-nombre bd-r4">productos</p>
<p class="bd-col bd-r5">producto_id <abbr class="bd-pk" title="Clave primaria">PK</abbr></p>
<p class="bd-col bd-r6">nombre</p>
<p class="bd-col bd-r7 bd-ultima">categoria</p>
</div>
</div>
<figcaption class="bd-leyenda"><span><abbr class="bd-pk" title="Clave primaria">PK</abbr> Clave primaria</span><span><abbr class="bd-fk" title="Clave foránea">FK</abbr> Clave foránea</span><span><strong>1</strong> — <strong>N</strong> Uno a muchos</span></figcaption>
</figure>

| Tabla | Filas | Qué guarda | Columnas |
| --- | --- | --- | --- |
| `productos` | 7 | Un producto por fila | `producto_id`, `nombre`, `categoria` |
| `dias` | 86 | Un día de clase por fila | `fecha`, `dia_semana`, `mes`, `clima`, `semana_examenes` (1 si fue semana de exámenes, 0 si no) |
| `ventas` | 1.204 | Las unidades vendidas de un producto en una jornada | `venta_id`, `fecha`, `jornada`, `producto_id`, `unidades`, `precio_unitario` |

## Claves: cómo se conectan las tablas

**La clave primaria** identifica cada fila sin repetirse y sin quedar vacía. En `productos` es `producto_id`, en `dias` es `fecha` y en `ventas` es `venta_id`.

**La clave foránea** es una columna que apunta a la clave primaria de otra tabla. En `ventas` hay dos:

- `producto_id` apunta a `productos`. La primera venta tiene `producto_id = 1`, y en la tabla de productos el 1 es la Empanada.
- `fecha` apunta a `dias`. Para saber qué clima hizo el día de una venta, se busca su fecha en la tabla de días.

Estas relaciones son de **uno a muchos**: un producto aparece en muchas ventas, pero cada venta es de un solo producto. Lo mismo pasa con los días.

> **Ojo:** las claves foráneas declaran la relación entre las tablas. En motores como PostgreSQL, la base de datos rechaza una venta con un `producto_id` que no existe en la tabla de productos. SQLite solo hace esa comprobación si se activa con `PRAGMA foreign_keys = ON;`.

En la lección 2.4 aprenderás a unir las tablas con `JOIN` para ver, por ejemplo, el nombre del producto junto a cada venta.

## SQL y los motores de bases de datos

**SQL** (Structured Query Language) es el lenguaje para consultar bases de datos relacionales. Es un estándar, así que lo que aprendas aquí sirve, con pequeñas diferencias, en cualquier **motor** de bases de datos:

| Motor | Dónde se usa |
| --- | --- |
| SQLite | Una base de datos completa en un solo archivo. Aplicaciones móviles, prototipos y aprendizaje |
| PostgreSQL | Aplicaciones web y empresas; gratuito y muy completo |
| MySQL | Sitios web y aplicaciones |
| SQL Server | Empresas que usan tecnología de Microsoft |
| BigQuery, Snowflake | Grandes volúmenes de datos en la nube |

En este módulo usaremos **SQLite**, porque no hay que instalar nada: la base de datos es el archivo `tienda_escolar.db`.

## Cómo abrir la base de datos

1. Descarga `tienda_escolar.db`.
2. Entra a **SQLite Browser** de ExtendsClass: https://extendsclass.com/sqlite-browser.html
3. Arrastra el archivo a la página, o usa **Database file > Open DB file**.
4. Escribe tu consulta en el editor y haz clic en **Run**.

> **Ojo:** la herramienta trabaja en tu navegador. Si usas sus opciones para guardar o compartir la base de datos, el archivo se sube al servidor del sitio y queda visible para otras personas. Para este curso no las necesitas.

Si prefieres un programa instalado, **DB Browser for SQLite** (https://sqlitebrowser.org) es gratuito y abre el mismo archivo. El archivo `tienda_escolar.sql` tiene las instrucciones para crear la misma base en otro motor.

## Tu primera consulta

```sql
SELECT * FROM productos;
```

| producto_id | nombre | categoria |
| --- | --- | --- |
| 1 | Empanada | Comida |
| 2 | Arepa con queso | Comida |
| 3 | Jugo | Bebida |
| 4 | Agua | Bebida |
| 5 | Galletas | Snack |
| 6 | Papas fritas | Snack |
| 7 | Vaso de fruta | Fruta |

Se lee así: "selecciona todas las columnas (`*`) de la tabla `productos`". El punto y coma (`;`) marca el final de la consulta. Las palabras clave se escriben en mayúscula por convención, para distinguirlas de los nombres de tablas y columnas, aunque SQL también las entiende en minúscula.

La tabla de ventas tiene 1.204 filas. Para echarle un vistazo sin verlas todas, usa `LIMIT`:

```sql
SELECT * FROM ventas LIMIT 5;
```

| venta_id | fecha | jornada | producto_id | unidades | precio_unitario |
| --- | --- | --- | --- | --- | --- |
| 1 | 2026-02-02 | Mañana | 1 | 33 | 2500 |
| 2 | 2026-02-02 | Mañana | 2 | 20 | 3000 |
| 3 | 2026-02-02 | Mañana | 3 | 44 | 2000 |
| 4 | 2026-02-02 | Mañana | 4 | 23 | 1500 |
| 5 | 2026-02-02 | Mañana | 5 | 40 | 1500 |

## Practica

<div class="pregunta">

**1. ¿Cuántas tablas tiene la base de datos y cuál es la clave primaria de cada una?**

<details>
<summary>Ver respuesta</summary>

Tres tablas: `productos` (clave primaria `producto_id`), `dias` (clave primaria `fecha`) y `ventas` (clave primaria `venta_id`).

</details>

</div>

<div class="pregunta">

**2. Ejecuta `SELECT * FROM ventas WHERE venta_id = 100;`. ¿Qué producto se vendió y cuántas unidades?**

<details>
<summary>Ver respuesta</summary>

La venta 100 tiene `producto_id = 2`, que en la tabla de productos es la Arepa con queso. Se vendieron 22 unidades el 11 de febrero de 2026, en la jornada de la mañana.

</details>

</div>

<div class="pregunta">

**3. El precio está en la tabla de ventas y no en la de productos. ¿Por qué crees que se diseñó así?**

<details>
<summary>Ver respuesta</summary>

Porque el precio puede cambiar con el tiempo. La empanada costaba $2.500 y desde el 6 de abril cuesta $2.800. Si el precio estuviera solo en la tabla de productos, al actualizarlo se perdería el precio al que se hizo cada venta anterior.

</details>

</div>

<div class="pregunta">

**4. Ejecuta `SELECT COUNT(*) FROM ventas;`. ¿Qué crees que hace `COUNT(*)`?**

<details>
<summary>Ver respuesta</summary>

Cuenta las filas de la tabla: da 1.204. Lo verás a fondo en la lección 2.3.

</details>

</div>

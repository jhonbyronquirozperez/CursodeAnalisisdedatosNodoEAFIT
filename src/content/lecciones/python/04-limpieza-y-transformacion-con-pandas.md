---
titulo: "Limpieza y transformación con pandas"
modulo: python
orden: 4
estado: lista
# Muestra al inicio un índice con enlaces a cada sección (##)
indice: true
---

En la lección 1.4 aprendiste a limpiar datos con criterio. Ahora lo vas a hacer con pandas, y con una ventaja enorme: el proceso queda escrito en código y se puede repetir cada vez que llegue un archivo nuevo.

Cada paso de esta lección sigue el mismo esquema: **mirar el problema, corregirlo y comprobar el resultado.**

## Los datos

Una tienda de tecnología lleva sus ventas en dos archivos. El de enero a marzo lo hizo alguien cuidadoso; el de abril a junio lo llenaron varias personas a mano, cada una a su manera. Tu tarea es unirlos en una sola tabla confiable.


[Descargar ventas_abril_junio_sucio.csv](/descargas/ventas_abril_junio_sucio.csv)
[Descargar ciudades.csv](/descargas/ciudades.csv)

| Archivo | Contenido | Estado |
| --- | --- | --- |
| `ventas.csv` | Ventas de enero a marzo (12 filas) | Casi limpio: dos cantidades vacías y precios con centavos |
| `ventas_abril_junio_sucio.csv` | Ventas de abril a junio (22 filas) | Lleno de errores |
| `ciudades.csv` | Departamento y región de cada ciudad (5 filas) | Tabla de referencia para unir |

Estos son los problemas del archivo sucio:

| Columna | Problema | Ejemplo |
| --- | --- | --- |
| Toda la fila | Duplicado exacto | El id 17 aparece dos veces |
| Toda la fila | La misma venta con distinto id | Ids 28 y 29 de Sara Montoya |
| cliente | Mayúsculas y espacios dobles | `luis peña`, `JORGE MUÑOZ`, `María␣␣Núñez` |
| ciudad | 15 formas de escribir 6 ciudades, más un vacío | `medellin`, `MEDELLÍN`, `␣Bogotá␣`, `Bogota D.C.`, `B/quilla` |
| producto | Variantes y sinónimos | `Portatil`, `Laptop`, `Ratón`, `Portátil␣` |
| precio_unitario | Signo de pesos, puntos de miles y centavos | `$120.000`, `3.200.000`, `880000.5` |
| cantidad | Texto, vacío y negativo | `dos`, vacío, `-2` |
| fecha | Tres formatos mezclados | `2026-04-06`, `06/04/2026`, `2026/04/13` |
| precio_unitario | Valor atípico | Un mouse a $4.500.000 |
| ciudad | Ciudad que no está en la tabla de referencia | Pereira |

## Paso 1: cargar y perfilar

Carga el archivo sucio **todo como texto** con `dtype=str`. Así pandas no cambia nada al leerlo, y tú decides cada conversión.

```python
import pandas as pd

ventas = pd.read_csv("ventas.csv")
sucio = pd.read_csv("ventas_abril_junio_sucio.csv", dtype=str)

sucio.shape                                   # (22, 7)
sucio.info()                                  # tipos y valores no vacíos
sucio.isna().sum()                            # ciudad 1, cantidad 1
sucio["ciudad"].value_counts(dropna=False)    # 15 formas de escribir la ciudad, más un vacío
```

`dropna=False` hace que también se cuenten los vacíos, que por defecto no aparecen.

> **Ojo:** en `ventas.info()`, la cantidad aparece como `float64` y no como entero. Es porque tiene valores vacíos, y el vacío clásico de pandas (`NaN`) solo existe en los decimales. Por eso un 2 aparece como `2.0`. Lo resolverás en el paso 4.

## Paso 2: duplicados

Hay dos tipos de duplicado, y cada uno se busca de forma distinta.

```python
# Filas idénticas en todas las columnas, incluido el id
sucio.duplicated().sum()                        # 1
sucio[sucio.duplicated(keep=False)]             # muestra las dos copias
sucio = sucio.drop_duplicates()

# La misma venta con distinto id: se comparan todas las columnas menos el id
columnas_sin_id = ["fecha", "cliente", "ciudad", "producto", "cantidad", "precio_unitario"]
sucio.duplicated(subset=columnas_sin_id).sum()  # 1
sucio = sucio.drop_duplicates(subset=columnas_sin_id, keep="first")

len(sucio)                                      # 20
```

`keep=False` marca todas las copias, no solo la segunda, para que puedas verlas lado a lado antes de borrar.

> **Para discutir:** ¿y si Sara Montoya de verdad compró dos veces el mismo día? Con estos datos no hay forma de saberlo. Lo correcto es preguntar antes de borrar y dejar escrita la decisión.

## Paso 3: texto

Para pandas, "medellin", "MEDELLÍN" y "Medellín" son tres ciudades distintas. La limpieza de texto se hace en tres capas.

**Capa 1: espacios.** Quita los del inicio y del final, y convierte los dobles en uno solo:

```python
for columna in ["cliente", "ciudad", "producto"]:
    sucio[columna] = sucio[columna].str.strip().str.replace(r"\s+", " ", regex=True)
```

`r"\s+"` significa "uno o más espacios seguidos".

**Capa 2: mayúsculas.** Para nombres de personas basta con `.str.title()`:

```python
sucio["cliente"] = sucio["cliente"].str.title()    # 'luis peña' -> 'Luis Peña'
```

**Capa 3: variantes y sinónimos.** Para las categorías no basta con `.title()`: "Medellin" seguiría sin tilde y "Laptop" no se convertiría en "Portátil". La técnica tiene dos partes:

1. Crear una **clave**: todo en minúscula y sin tildes. Así "MEDELLÍN", "Medellin" y "medellin" quedan iguales: `medellin`.
2. Traducir la clave al nombre oficial con un **diccionario**.

```python
def quitar_tildes(serie):
    """Quita las tildes de una columna de texto: 'Bogotá' -> 'Bogota'."""
    return (serie.str.normalize("NFKD")
                 .str.encode("ascii", errors="ignore")
                 .str.decode("utf-8"))

CIUDADES_OFICIALES = {
    "bogota": "Bogotá", "bogota d.c.": "Bogotá",
    "medellin": "Medellín", "cali": "Cali",
    "barranquilla": "Barranquilla", "b/quilla": "Barranquilla",
    "cartagena": "Cartagena", "pereira": "Pereira",
}
PRODUCTOS_OFICIALES = {
    "portatil": "Portátil", "laptop": "Portátil",
    "mouse": "Mouse", "raton": "Mouse",
    "teclado": "Teclado", "monitor": "Monitor", "audifonos": "Audífonos",
}

clave_ciudad = quitar_tildes(sucio["ciudad"].str.lower())
clave_producto = quitar_tildes(sucio["producto"].str.lower())

sucio["ciudad"] = clave_ciudad.map(CIUDADES_OFICIALES)
sucio["producto"] = clave_producto.map(PRODUCTOS_OFICIALES)

sucio["ciudad"].value_counts(dropna=False)
# Bogotá 6, Medellín 5, Cali 3, Barranquilla 2, Cartagena 2, Pereira 1, vacío 1
```

No necesitas memorizar `quitar_tildes`: es una receta que se copia. `normalize("NFKD")` separa cada letra de su tilde, y `encode("ascii", errors="ignore")` descarta las tildes.

> **Ojo con `.map()`:** si una clave no está en el diccionario, `.map()` la convierte en vacío sin avisar. Antes de aplicarlo, revisa que todas las claves tengan traducción. Esta línea debe devolver una lista vacía:
>
> ```python
> sorted(set(clave_ciudad.dropna()) - set(CIUDADES_OFICIALES))    # []
> ```

## Paso 4: números

### El precio

El precio viene en cuatro formatos, y uno es una trampa: en `880000.5` el punto es decimal, pero en `3.200.000` es de miles. Si quitaras todos los puntos, 880000.5 se convertiría en 8.800.005. La regla que los distingue: si el punto separa grupos de exactamente tres dígitos, es de miles. Esa regla va en una función:

```python
import re

def limpiar_precio(texto):
    """Convierte un precio escrito de varias formas en un número."""
    if pd.isna(texto):
        return None
    texto = str(texto).replace("$", "").replace(" ", "")
    if re.fullmatch(r"\d{1,3}(\.\d{3})+", texto):    # 3.200.000 o 99.000
        texto = texto.replace(".", "")
    return float(texto)

# Siempre prueba una función con casos pequeños antes de usarla con todos los datos
for prueba in ["$120.000", "$ 870.000", "3.200.000", "99.000", "880000.5"]:
    print(prueba, "->", limpiar_precio(prueba))
# 120000.0, 870000.0, 3200000.0, 99000.0, 880000.5

sucio["precio_unitario"] = sucio["precio_unitario"].apply(limpiar_precio).round(0).astype("Int64")
ventas["precio_unitario"] = ventas["precio_unitario"].round(0).astype("Int64")
```

`.round(0)` quita los centavos, que en pesos colombianos no se cobran.

### La cantidad

```python
sucio["cantidad"] = sucio["cantidad"].replace({"dos": "2"})          # lo que se puede traducir con seguridad
sucio["cantidad"] = pd.to_numeric(sucio["cantidad"], errors="coerce") # lo demás queda vacío
sucio.loc[sucio["cantidad"] <= 0, "cantidad"] = pd.NA                 # los imposibles también
sucio["cantidad"] = sucio["cantidad"].astype("Int64")
ventas["cantidad"] = ventas["cantidad"].astype("Int64")
```

| Herramienta | Qué hace |
| --- | --- |
| `pd.to_numeric(..., errors="coerce")` | Convierte a número; lo que no puede, lo deja vacío en vez de dar error |
| `df.loc[condición, columna] = valor` | Cambia solo las filas que cumplen la condición |
| `astype("Int64")` | Entero que admite vacíos. Con mayúscula: `int64`, en minúscula, no los admite |

## Paso 5: fechas

Primero unifica el separador y después prueba **cada formato por separado**:

```python
fechas = sucio["fecha"].str.replace("/", "-")

iso = pd.to_datetime(fechas, format="%Y-%m-%d", errors="coerce")       # 2026-04-06
dia_mes = pd.to_datetime(fechas, format="%d-%m-%Y", errors="coerce")   # 06-04-2026

sucio["fecha"] = iso.fillna(dia_mes)
ventas["fecha"] = pd.to_datetime(ventas["fecha"], format="%Y-%m-%d")

sucio["fecha"].isna().sum()                     # 0
sucio["fecha"].min(), sucio["fecha"].max()      # 2026-04-06 y 2026-06-15
```

> **Comprueba el rango:** si una fecha hubiera quedado con el día y el mes invertidos, aparecería fuera de abril a junio. Por eso no conviene usar `format="mixed"` con `dayfirst=True`, la solución que aparece en muchos foros: puede leer `2026-10-01` como el 10 de enero sin dar ningún aviso.

## Paso 6: faltantes y atípicos

### Faltantes: primero contar, después decidir

```python
sucio.isna().sum()     # ciudad 1, cantidad 2
```

| Opción | Código | Cuándo conviene |
| --- | --- | --- |
| Eliminar las filas | `sucio.dropna(subset=["cantidad"])` | Cuando faltan pocos datos y la fila no sirve sin ese valor |
| Rellenar con cero | `sucio["cantidad"].fillna(0)` | Casi nunca: cero no es lo mismo que "no se sabe" |
| Rellenar con un estimado | `sucio["cantidad"].fillna(sucio.groupby("producto")["cantidad"].transform("median"))` | Cuando hay una forma razonable de estimarlo, y marcándolo |
| Dejar vacío y reportar | No se cambia nada | Cuando no hay forma confiable de estimarlo |

En esta lección dejamos la cantidad vacía y lo reportamos: no se inventan datos.

> **Ojo:** `groupby` ignora los vacíos por defecto. `sucio.groupby("ciudad")` cuenta 19 ventas; con `dropna=False` cuenta las 20.

### Atípicos: marcar, verificar y solo entonces corregir

Compara cada precio con la **mediana** de su producto:

```python
mediana_producto = sucio.groupby("producto")["precio_unitario"].transform("median")
sucio["precio_sospechoso"] = sucio["precio_unitario"] > 5 * mediana_producto

sucio.loc[sucio["precio_sospechoso"], ["id", "producto", "precio_unitario"]]
# id 25, Mouse, 4500000
```

`transform("median")` calcula la mediana de cada producto y la devuelve fila por fila, para poder comparar. Se usa la mediana y no el promedio porque el propio atípico arrastra el promedio hacia arriba.

El código marca, pero la corrección la decide quien conoce el negocio. Si la tienda confirma que fueron dos ceros de más, se corrige por id, dejando el motivo escrito:

```python
# La tienda confirmó que el precio real era 45.000 (dos ceros de más al digitar)
sucio.loc[sucio["id"] == 25, "precio_unitario"] = 45000
sucio = sucio.drop(columns="precio_sospechoso")
```

## Paso 7: unir tablas

| Operación | Qué hace | En Excel |
| --- | --- | --- |
| `pd.concat` | Pone una tabla **debajo** de otra | Copiar y pegar filas al final |
| `merge` | Agrega **columnas** de otra tabla buscando coincidencias | `BUSCARV` |

```python
sucio["id"] = sucio["id"].astype(int)
todas = pd.concat([ventas, sucio], ignore_index=True)

todas.shape                # (32, 7): 12 + 20
todas["id"].is_unique      # True
```

`ignore_index=True` crea un índice nuevo. Limpia los tipos de cada tabla **antes** de apilarlas: si una columna es número en una y texto en la otra, el resultado sale mezclado.

```python
ciudades = pd.read_csv("ciudades.csv")

cruce = todas.merge(ciudades, on="ciudad", how="left", indicator=True)
cruce["_merge"].value_counts()      # both 30, left_only 2
cruce.loc[cruce["_merge"] == "left_only", ["id", "ciudad"]]
# Pereira (no está en la tabla) y la venta sin ciudad

tabla = cruce.drop(columns="_merge")
```

| Parámetro | Qué hace |
| --- | --- |
| `on="ciudad"` | La columna común, escrita exactamente igual en las dos tablas. Por eso había que limpiar las ciudades primero |
| `how="left"` | Conserva todas las ventas, aunque su ciudad no esté en la tabla de referencia |
| `how="inner"` | Conserva solo las coincidencias: perderías dos ventas sin ningún aviso |
| `indicator=True` | Agrega la columna `_merge`, que dice de dónde salió cada fila |

## Paso 8: transformar

### Columnas calculadas

```python
tabla["total"] = tabla["cantidad"] * tabla["precio_unitario"]
tabla["total"].sum()          # 37.164.004
tabla["total"].isna().sum()   # 4: las ventas sin cantidad no tienen total
```

### Partes de una fecha con `.dt`

```python
meses = {1: "Enero", 2: "Febrero", 3: "Marzo", 4: "Abril", 5: "Mayo", 6: "Junio"}
tabla["mes"] = tabla["fecha"].dt.month.map(meses)
tabla["trimestre"] = tabla["fecha"].dt.quarter
```

Las fechas tienen sus propios métodos con `.dt`, igual que el texto los tiene con `.str`. El diccionario de meses deja los nombres en español.

### Rangos con `pd.cut`

```python
tabla["gama"] = pd.cut(tabla["precio_unitario"],
                       bins=[0, 150000, 1000000, float("inf")],
                       labels=["Accesorio", "Periférico", "Equipo"])
tabla["gama"].value_counts()     # Accesorio 17, Equipo 8, Periférico 7
```

`pd.cut` es el `if/elif/else` de la lección 4.2 aplicado a toda la columna.

### Resumir por grupos

```python
tabla.groupby("region")["total"].sum()
# Andina 22.590.004, Caribe 10.374.000, Pacífica 3.820.000
```

> **Comprueba que los números cuadran:** las regiones suman $36.784.004, pero el total es $37.164.004. Faltan $380.000: son las ventas de Pereira y la que no tiene ciudad, que `groupby` ignora sin avisar. Revisar que las partes sumen el total es una de las mejores costumbres de validación.

### Cambiar la forma de la tabla: `pivot_table` y `melt`

Una tabla puede ser **ancha** (una columna por trimestre) o **larga** (una fila por combinación). Las personas leen mejor las anchas; las herramientas de gráficos prefieren las largas.

```python
# De larga a ancha
ancha = tabla.pivot_table(index="producto", columns="trimestre",
                          values="total", aggfunc="sum", fill_value=0)

# De ancha a larga
larga = ancha.reset_index().melt(id_vars="producto",
                                 var_name="trimestre", value_name="total")
larga.shape      # (10, 3): 5 productos × 2 trimestres
```

## Paso 9: validar y guardar

`assert` comprueba una condición: si se cumple, no pasa nada; si no, el programa se detiene con un mensaje. Es la lista de chequeo de la lección 1.4 convertida en código.

```python
assert len(tabla) == 32, "Deben quedar 32 ventas"
assert tabla["id"].is_unique, "Hay ids repetidos"
assert tabla["fecha"].between("2026-01-01", "2026-06-30").all(), "Hay fechas fuera del semestre"
assert tabla["producto"].notna().all(), "Hay productos sin traducir"
mediana = tabla.groupby("producto")["precio_unitario"].transform("median")
assert not (tabla["precio_unitario"] > 5 * mediana).any(), "Hay precios sospechosos"

tabla.to_csv("ventas_limpias_2026.csv", index=False)
```

Si el próximo archivo trae un producto nuevo, como "Tablet", el cuarto `assert` lo detecta antes de que el análisis siga con datos vacíos.

> **Ojo:** al guardar en CSV se pierden los tipos, porque CSV no los guarda. Al volver a leer el archivo, la fecha llega como texto. Si vas a seguir trabajando en Python, guarda también una copia en Parquet: `tabla.to_parquet("ventas_limpias_2026.parquet")` conserva todos los tipos.

### Todo en una función

El mes que viene llegará otro archivo sucio. En lugar de repetir todo a mano, junta los pasos en una función y aplícala a cualquier archivo con la misma estructura:

```python
def limpiar_ventas(ruta):
    """Lee un archivo de ventas y devuelve una tabla limpia con tipos correctos."""
    df = pd.read_csv(ruta, dtype=str)

    # Duplicados
    df = df.drop_duplicates()
    df = df.drop_duplicates(subset=[c for c in df.columns if c != "id"])

    # Texto
    for columna in ["cliente", "ciudad", "producto"]:
        df[columna] = df[columna].str.strip().str.replace(r"\s+", " ", regex=True)
    df["cliente"] = df["cliente"].str.title()
    df["ciudad"] = quitar_tildes(df["ciudad"].str.lower()).map(CIUDADES_OFICIALES)
    df["producto"] = quitar_tildes(df["producto"].str.lower()).map(PRODUCTOS_OFICIALES)

    # Números
    df["id"] = df["id"].astype(int)
    df["precio_unitario"] = df["precio_unitario"].apply(limpiar_precio).round(0).astype("Int64")
    df["cantidad"] = pd.to_numeric(df["cantidad"].replace({"dos": "2"}), errors="coerce")
    df.loc[df["cantidad"] <= 0, "cantidad"] = pd.NA
    df["cantidad"] = df["cantidad"].astype("Int64")

    # Fechas
    fechas = df["fecha"].str.replace("/", "-")
    iso = pd.to_datetime(fechas, format="%Y-%m-%d", errors="coerce")
    dia_mes = pd.to_datetime(fechas, format="%d-%m-%Y", errors="coerce")
    df["fecha"] = iso.fillna(dia_mes)
    return df

ventas = limpiar_ventas("ventas.csv")
sucio = limpiar_ventas("ventas_abril_junio_sucio.csv")
```

La misma función sirve para los dos archivos: el limpio y el sucio.

## La lección final: un solo dato puede cambiar la conclusión

¿Quién fue el mejor cliente del semestre?

```python
tabla.groupby("cliente")["total"].sum().sort_values(ascending=False).head(3)
# Sofía Díaz 9.350.000, Felipe Castaño 6.700.000, Ana Gómez 6.670.000
```

Sin corregir el mouse de $4.500.000, Ana Gómez habría aparecido primera, con $33.400.000, y el ingreso de la región Andina habría salido más del doble. Por eso la limpieza no es un trámite antes del análisis: es lo que hace que el análisis sea confiable.

## Practica en el cuaderno

[Descargar el cuaderno (.ipynb)](https://drive.google.com/file/d/1-xaR6i1BgakppoWMT4KWZKMFfTerYBrC/view?usp=sharing "botón")

El cuaderno `4_4_limpieza_transformacion.ipynb` recorre los nueve pasos con todo el código de esta lección, e incluye 10 ejercicios y un reto con comprobación automática: ✔ (correcto), ✘ (revisa tu respuesta) o ⏳ (todavía no respondiste). Los tres archivos de datos se crean solos al ejecutar la primera celda.

| # | Paso | Qué vas a hacer |
| --- | --- | --- |
| 1 | Perfilar | Contar las formas de escribir la ciudad y las cantidades vacías |
| 2 | Duplicados | Quitar los dos tipos de duplicado |
| 3 | Texto | Limpiar los productos con una clave y un diccionario |
| 4 | Números | Convertir una lista de cantidades con texto y negativos |
| 5 | Fechas | Convertir tres fechas escritas en formatos distintos |
| 6 | Faltantes | Contar las ventas sin cantidad |
| 7 | Unir | Encontrar las ventas que quedan sin región |
| 8 | Fechas | Calcular las unidades vendidas en mayo |
| 9 | Rangos | Clasificar las ventas por gama con `pd.cut` |
| 10 | Agrupar | Calcular el ingreso por región |
| Reto | Todo junto | Encontrar al mejor cliente del semestre |

Antes de entregar, usa **Entorno de ejecución > Reiniciar sesión y ejecutar todo** y comprueba que todas las comprobaciones muestran ✔.

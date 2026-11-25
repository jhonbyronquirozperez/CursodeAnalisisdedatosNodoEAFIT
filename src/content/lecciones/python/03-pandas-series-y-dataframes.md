---
titulo: "pandas: Series y DataFrames"
modulo: python
orden: 3
estado: lista
# Muestra al inicio un índice con enlaces a cada sección (##)
indice: true
---

En esta lección vas a usar pandas para responder, en una línea, preguntas que antes te tomaban un bucle entero o varios minutos en Excel. Al final vas a resolver las preguntas de la tienda escolar de la primera clase del curso.

Abre tu cuaderno `4_3_pandas_series_dataframes.ipynb` en Colab y ejecuta los ejemplos a medida que avanzas.

[Abrir la carpeta con los archivos de la clase](https://drive.google.com/drive/folders/1IlSLnuKuk0flLxl6BN4vLZFHXYbuWSaf?usp=drive_link "botón")

## 1. Qué es pandas

pandas es la librería de Python para trabajar con datos en forma de tabla. Piénsala como **"Excel dentro de Python"**: filas, columnas, filtros, fórmulas y tablas dinámicas, pero escritas en código. Tiene tres ventajas sobre Excel: maneja millones de filas, cada paso queda escrito y se puede repetir, y se conecta con el resto de Python.

Se importa siempre con el alias `pd`:

```python
import pandas as pd
```

pandas tiene dos estructuras, y todo lo demás se construye sobre ellas:

| Estructura | Qué es | En Excel | En Python puro (lección 4.2) |
| --- | --- | --- | --- |
| **Series** | Una columna: valores de un mismo tipo, cada uno con una etiqueta | Una columna | Una lista con etiquetas |
| **DataFrame** | Una tabla: varias Series que comparten las etiquetas de las filas | Una hoja | Un diccionario de listas |

<figure class="anatomia-df">
<div class="ad-grilla">
<span class="ad-escritorio"></span><span class="ad-escritorio"></span><span class="ad-escritorio"></span><p class="ad-nota ad-nota-arriba">Una columna = una Series</p>
<span class="ad-celda ad-enc ad-indice"></span><span class="ad-celda ad-enc">dia</span><span class="ad-celda ad-enc">producto</span><span class="ad-celda ad-enc ad-serie ad-serie-inicio">unidades</span><p class="ad-nota ad-nota-derecha">Nombres de las columnas: <code>df.columns</code></p>
<span class="ad-celda ad-indice">0</span><span class="ad-celda">Lunes</span><span class="ad-celda">Empanada</span><span class="ad-celda ad-serie">30</span><span class="ad-escritorio"></span>
<span class="ad-celda ad-indice ad-fila">1</span><span class="ad-celda ad-fila">Martes</span><span class="ad-celda ad-fila">Empanada</span><span class="ad-celda ad-fila ad-serie">38</span><p class="ad-nota ad-nota-derecha">Una fila: <code>df.loc[1]</code></p>
<span class="ad-celda ad-indice">2</span><span class="ad-celda">Miércoles</span><span class="ad-celda">Empanada</span><span class="ad-celda ad-serie ad-serie-fin">32</span><span class="ad-escritorio"></span>
<span class="ad-tipo"></span><span class="ad-tipo">str</span><span class="ad-tipo">str</span><span class="ad-tipo">int64</span><p class="ad-nota ad-nota-derecha">El tipo de cada columna: <code>df.dtypes</code></p>
<p class="ad-nota ad-nota-abajo">Índice: la etiqueta de cada fila (<code>df.index</code>)</p>
</div>
<ul class="ad-lista">
<li><strong>Columna resaltada:</strong> Una columna = una Series</li>
<li><strong>Fila con fondo:</strong> Una fila: <code>df.loc[1]</code></li>
<li><strong>Encabezado:</strong> Nombres de las columnas: <code>df.columns</code></li>
<li><strong>Debajo de cada columna:</strong> El tipo de cada columna: <code>df.dtypes</code></li>
<li><strong>Números 0, 1, 2:</strong> Índice: la etiqueta de cada fila (<code>df.index</code>)</li>
</ul>
</figure>

## 2. Series: una columna con superpoderes

Una **Series** es una columna de datos con un nombre y una etiqueta para cada fila, llamada **índice**.

```python
empanadas = pd.Series([30, 38, 32, 40, 45],
                      index=["Lunes", "Martes", "Miércoles", "Jueves", "Viernes"],
                      name="empanadas")

empanadas["Viernes"]     # 45  (por etiqueta)
empanadas.iloc[0]        # 30  (por posición)
```

La gran diferencia con una lista es que las operaciones se aplican a **todos los valores a la vez**, sin escribir un bucle. Esto se llama **operación vectorizada**, y es la idea más importante de pandas:

```python
empanadas * 2500             # el ingreso de cada día: 75000, 95000, 80000...
empanadas[empanadas > 35]    # filtrar: Martes 38, Jueves 40, Viernes 45
```

| Método | Qué devuelve | Resultado con `empanadas` |
| --- | --- | --- |
| `.sum()` | La suma | `185` |
| `.mean()` | El promedio | `37.0` |
| `.max()` / `.min()` | El mayor y el menor | `45` / `30` |
| `.idxmax()` | La etiqueta del mayor | `'Viernes'` |
| `.describe()` | Un resumen estadístico completo | Conteo, promedio, desviación, cuartiles |

Para columnas de texto:

```python
ciudades = pd.Series(["Medellín", "Bello", "Medellín", "Envigado", "Medellín"])
ciudades.value_counts()   # Medellín 3, Bello 1, Envigado 1
ciudades.nunique()        # 3

# Los métodos de texto de la 4.2 funcionan con .str delante
pd.Series(["  medellin", "MEDELLIN"]).str.strip().str.title()   # Medellin, Medellin
```

> **Conexión con la lección 4.2:** el conteo por ciudad que hiciste con un bucle y un diccionario, en cinco líneas, aquí es `value_counts()`, en una.

## 3. DataFrames: leer y explorar

Un **DataFrame** es una tabla. Se puede crear a partir de un diccionario de listas, aunque lo normal es leerlo de un archivo:

```python
df = pd.read_csv("ventas_tienda_escolar.csv")
```

Antes de analizar cualquier tabla, se mira. Estos cinco comandos son el paso de "perfilar" de la lección 1.4:

| Comando | Qué muestra | Resultado con la tienda |
| --- | --- | --- |
| `df.head()` / `df.tail()` | Las primeras / últimas 5 filas | Las ventas del lunes / del viernes |
| `df.shape` | Filas y columnas | `(20, 5)` |
| `df.columns` | Los nombres de las columnas | `Dia, Clima, Producto, Unidades_vendidas, Precio_unitario_COP` |
| `df.info()` | El tipo de cada columna y cuántos valores no vacíos tiene | 3 columnas `str` y 2 `int64`, sin vacíos |
| `df.describe()` | Estadísticas de las columnas numéricas | Promedio de 30,3 unidades, mínimo 8, máximo 48 |

> **Ojo:** `.shape` y `.columns` van sin paréntesis, porque son atributos (datos de la tabla) y no métodos (acciones). `df.shape()` da `TypeError: 'tuple' object is not callable`.

## 4. Seleccionar y filtrar

### Columnas

```python
df["Producto"]                  # una columna: devuelve una Series
df[["Dia", "Producto"]]         # varias: por dentro va una lista con los nombres
```

### Filas: `loc` e `iloc`

| Herramienta | Selecciona por | Ejemplo | Resultado |
| --- | --- | --- | --- |
| `df.loc[fila, columna]` | Etiqueta | `df.loc[0, "Producto"]` | `'Empanada'` |
| `df.iloc[fila, columna]` | Posición (desde 0) | `df.iloc[0, 2]` | `'Empanada'` |

Con `loc`, el rango `0:2` **incluye** el 2. Con `iloc`, como en las listas de Python, **no** lo incluye.

### Filtrar con condiciones

Filtrar es quedarse con las filas que cumplen una condición. Funciona en dos pasos:

```python
df["Clima"] == "Lluvioso"          # paso 1: una Series de True y False
df[df["Clima"] == "Lluvioso"]      # paso 2: las filas que dicen True
```

Para combinar condiciones, en pandas no se usan `and`, `or` y `not`, sino `&`, `|` y `~`, y **cada condición va entre paréntesis**:

```python
# Jugos vendidos en días lluviosos
df[(df["Clima"] == "Lluvioso") & (df["Producto"] == "Jugo")]

# Jugos o vasos de fruta
df[df["Producto"].isin(["Jugo", "Vaso de fruta"])]

# Entre 30 y 40 unidades, ambos incluidos
df[df["Unidades_vendidas"].between(30, 40)]
```

| Necesitas | Python puro (4.2) | pandas |
| --- | --- | --- |
| Y | `and` | `&` |
| O | `or` | `\|` |
| No | `not` | `~` |
| Está en una lista | `x in lista` | `.isin(lista)` |
| Rango | `13 <= x <= 17` | `.between(13, 17)` |

## 5. Crear y modificar columnas

```python
df["Ingreso"] = df["Unidades_vendidas"] * df["Precio_unitario_COP"]   # un cálculo
df["Es_lluvioso"] = df["Clima"] == "Lluvioso"                         # True o False
df["Producto_corto"] = df["Producto"].replace({"Vaso de fruta": "Fruta"})
```

Cuando la regla es más compleja, escribe una función, como en la 4.2, y aplícala a toda la columna con `.apply()`:

```python
def nivel_de_venta(unidades):
    if unidades >= 40:
        return "Alta"
    elif unidades >= 20:
        return "Media"
    return "Baja"

df["Nivel"] = df["Unidades_vendidas"].apply(nivel_de_venta)
```

| Necesitas | Código |
| --- | --- |
| Cambiar el nombre de una columna | `df = df.rename(columns={"Unidades_vendidas": "unidades"})` |
| Eliminar columnas | `df = df.drop(columns=["Producto_corto"])` |
| Cambiar el tipo | `df["Precio_unitario_COP"] = df["Precio_unitario_COP"].astype(float)` |

> **Ojo:** la mayoría de los métodos de pandas no cambian la tabla original: devuelven una nueva, y hay que guardarla con `df = ...`. Si lo olvidas, el cambio se pierde sin ningún aviso.

## 6. Ordenar, contar y agrupar

```python
df.sort_values("Ingreso", ascending=False).head(3)   # las 3 ventas con más ingreso
df.nlargest(3, "Unidades_vendidas")                  # atajo para "los N más grandes"
df["Clima"].value_counts()                           # Soleado 12, Lluvioso 8
```

**Agrupar** es la tabla dinámica de pandas. Siempre sigue el mismo patrón:

```text
df.groupby("columna para agrupar")["columna para calcular"].operación()
```

```python
df.groupby("Producto")["Unidades_vendidas"].sum()
# Empanada 185, Galletas 210, Jugo 146, Vaso de fruta 65

# En el orden de la semana (si no, los días salen en orden alfabético)
orden = ["Lunes", "Martes", "Miércoles", "Jueves", "Viernes"]
df.groupby("Dia")["Unidades_vendidas"].sum().reindex(orden)

# Varios cálculos a la vez
df.groupby("Producto").agg(
    total_unidades=("Unidades_vendidas", "sum"),
    ingreso=("Ingreso", "sum"),
)
```

Para cruzar dos categorías, como producto y clima, usa `pivot_table`:

```python
df.pivot_table(index="Producto", columns="Clima",
               values="Unidades_vendidas", aggfunc="mean").round(1)
```

| Producto | Lluvioso | Soleado |
| --- | --- | --- |
| Empanada | 39.0 | 35.7 |
| Galletas | 46.5 | 39.0 |
| Jugo | 19.0 | 36.0 |
| Vaso de fruta | 9.0 | 15.7 |

Cuando llueve, suben las empanadas y las galletas, y bajan los jugos y la fruta.

## 7. Leer y guardar archivos

| Formato | Leer | Guardar |
| --- | --- | --- |
| CSV | `pd.read_csv("archivo.csv")` | `df.to_csv("archivo.csv", index=False)` |
| Excel | `pd.read_excel("archivo.xlsx")` | `df.to_excel("archivo.xlsx", index=False)` |
| JSON | `pd.read_json("archivo.json")` | `df.to_json("archivo.json", orient="records")` |
| Parquet | `pd.read_parquet("archivo.parquet")` | `df.to_parquet("archivo.parquet")` |

Un CSV exportado desde Excel en español suele venir con punto y coma, puntos de miles y códigos con ceros a la izquierda. Estos parámetros lo leen bien:

```python
pd.read_csv("archivo.csv", sep=";", thousands=".", dtype={"Codigo": str})
```

Sin `sep=";"`, todo queda en una sola columna. Sin `thousands="."`, un precio de 2.500 se lee como 2,5. Sin `dtype`, el código 05001 pierde el cero.

**Al guardar, usa siempre `index=False`.** Si no, pandas guarda el índice como una columna extra que, al volver a leer el archivo, aparece con el nombre `Unnamed: 0`.

> **Novedad de pandas 3:** desde enero de 2026, las columnas de texto aparecen como `str` (en tutoriales anteriores verás `object`, que es lo mismo). Además, la asignación encadenada, como `df[df["Producto"] == "Jugo"]["Precio_unitario_COP"] = 2200`, ya no funciona: la tabla no cambia. Para cambiar los valores que cumplen una condición, usa siempre `df.loc[df["Producto"] == "Jugo", "Precio_unitario_COP"] = 2200`.

## 8. Errores comunes

| Síntoma | Causa | Solución |
| --- | --- | --- |
| `KeyError: 'unidades_vendidas'` | El nombre de la columna está mal escrito | Revisa con `df.columns` y copia el nombre exacto |
| `ValueError: The truth value of a Series is ambiguous` | Usaste `and` u `or` en un filtro | Usa `&` y `\|` |
| `TypeError: operation 'rand_' not supported...` | Faltan los paréntesis alrededor de cada condición | `(cond1) & (cond2)` |
| `AttributeError: Can only use .str accessor with string values` | Usaste `.str` en una columna numérica | Revisa el tipo con `df.dtypes` |
| El filtro devuelve 0 filas, sin error | "lluvioso" no es igual a "Lluvioso" | Revisa los valores con `.unique()` |
| El cambio no se guardó, sin error | Olvidaste el `df = ...` | `df = df.rename(...)` |
| Aparece la columna `Unnamed: 0` | Guardaste sin `index=False` | `df.to_csv("archivo.csv", index=False)` |

Los más peligrosos son los tres últimos, porque no dan error. Después de cada paso importante, revisa el resultado con `.head()`, `.shape` o `.dtypes`.

## 9. Todo junto: las preguntas de la tienda

¿Recuerdas las tarjetas de la primera actividad del curso, la de la tienda escolar? Con pandas, cada una se responde en una línea:

```python
df["Ingreso"] = df["Unidades_vendidas"] * df["Precio_unitario_COP"]

# A. ¿Qué producto vendió más unidades?
df.groupby("Producto")["Unidades_vendidas"].sum().idxmax()      # 'Galletas'

# B. ¿Qué producto dejó más dinero?
df.groupby("Producto")["Ingreso"].sum().idxmax()                # 'Empanada'

# C. ¿Cuánto ingresó la tienda por la venta de jugos?
df.loc[df["Producto"] == "Jugo", "Ingreso"].sum()               # 292000

# D. ¿Se venden más jugos los días soleados o los lluviosos?
df[df["Producto"] == "Jugo"].groupby("Clima")["Unidades_vendidas"].mean()
# Lluvioso 19.0, Soleado 36.0

# E. ¿Qué día se vendieron más productos?
df.groupby("Dia")["Unidades_vendidas"].sum().idxmax()           # 'Viernes'
```

¿Y la tarjeta F, sobre qué grado compra más galletas? Sigue sin respuesta, porque la tabla no tiene esa columna. pandas responde rápido, pero solo con los datos que existen.

## Practica en el cuaderno

[Descargar el cuaderno (.ipynb)](/descargas/4_3_pandas_series_dataframes.ipynb)

El cuaderno `4_3_pandas_series_dataframes.ipynb` tiene todos los ejemplos de esta lección y 10 ejercicios con comprobación automática: ✔ (correcto), ✘ (revisa tu respuesta) o ⏳ (todavía no respondiste). Los datos se crean solos al ejecutar la primera celda.

| # | Tema | Qué vas a hacer |
| --- | --- | --- |
| 1 | Series | Crear la Series de jugos y encontrar su mejor día |
| 2 | Explorar | Contar las filas y los productos distintos |
| 3 | `loc` e `iloc` | Leer valores de filas específicas |
| 4 | Filtrar | Contar ventas que cumplen una o dos condiciones |
| 5 | `isin` y `between` | Combinar una lista de productos con un rango de unidades |
| 6 | Crear columnas | Calcular el ingreso en miles y su promedio |
| 7 | `apply` | Clasificar los productos en comida y bebida |
| 8 | Agrupar | Calcular el promedio diario de cada producto |
| 9 | Barrios | Contar los barrios de Medellín de más de 1 km² |
| 10 | Barrios | Encontrar el barrio más pequeño |
| Reto | Todo junto | Calcular el ingreso por día, en el orden de la semana |

Antes de entregar, usa **Entorno de ejecución > Reiniciar sesión y ejecutar todo** y comprueba que todas las comprobaciones muestran ✔.

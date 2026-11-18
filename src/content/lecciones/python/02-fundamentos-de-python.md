---
titulo: "Fundamentos de Python"
modulo: python
orden: 2
estado: lista
# Muestra al inicio un índice con enlaces a cada sección (##)
indice: true
---

En esta lección vas a aprender las bases de Python con datos que ya conoces: las ventas de la tienda escolar, los barrios de Medellín y las inscripciones del torneo intercolegial. Cada concepto resuelve un problema de datos real, porque Python no se aprende memorizando reglas, sino usándolo.

Abre tu cuaderno `4_2_fundamentos_python.ipynb` en Colab y ejecuta los ejemplos a medida que avanzas.

## 1. Variables y tipos de datos

Una **variable** es un nombre que guarda un valor para usarlo después. Se crea con el signo `=`, que en Python no significa "es igual", sino "guárdalo aquí".

```python
unidades = 30
precio = 2500
ingreso = unidades * precio
print(ingreso)          # 75000
```

**Reglas para los nombres:** solo letras, números y guion bajo; no pueden empezar con un número, y se distinguen mayúsculas de minúsculas (`Precio` y `precio` son variables distintas). En Python se usa el estilo `snake_case`: palabras en minúscula separadas por guion bajo, como `precio_unitario`. Evita las tildes y la ñ en los nombres.

### Los cinco tipos básicos

Son los mismos tipos que viste en la lección 1.2, ahora con su nombre en Python. La función `type()` te dice de qué tipo es un valor.

| Tipo en Python | Qué guarda | Ejemplo | Equivalente en la lección 1.2 |
| --- | --- | --- | --- |
| `int` | Números enteros | `45` | Entero |
| `float` | Números con decimales | `36.5` | Decimal |
| `str` | Texto, entre comillas | `"Medellín"` | Texto |
| `bool` | Verdadero o falso | `True`, `False` | Booleano |
| `None` | La ausencia de valor | `None` | Nulo |

En Python los decimales se escriben con **punto**, nunca con coma: `36.5`, no `36,5`.

### Convertir entre tipos

Las funciones `int()`, `float()` y `str()` convierten un valor a otro tipo. Al limpiar datos lo harás todo el tiempo, porque lo que llega de un archivo suele venir como texto.

```python
int("45") + 1      # 46
str(45) + "1"      # '451'  (une textos, no suma)
"45" * 3           # '454545'  (repite el texto)
int(3.9)           # 3  (corta los decimales, no redondea)
round(36.456, 1)   # 36.5
```

### Tres trampas que ya conoces

| Código | Resultado | Por qué importa |
| --- | --- | --- |
| `"45" + 1` | `TypeError: can only concatenate str (not "int") to str` | Un número guardado como texto no se puede sumar |
| `float("2.500")` | `2.5` | Python lee el punto como decimal. Un precio colombiano de $2.500 queda valiendo 2,5, sin ningún aviso |
| `0.1 + 0.2` | `0.30000000000000004` | El punto flotante es aproximado, como viste en la lección 1.2. Se redondea al mostrar: `round(0.1 + 0.2, 2)` da `0.3` |

> **Para curiosos:** `round(2.5)` da `2` y `round(3.5)` da `4`. Cuando hay un empate, Python redondea hacia el número par, para que al redondear muchos valores los errores no se acumulen hacia arriba.

## 2. Operadores

**Aritméticos:** devuelven un número.

| Operador | Qué hace | Ejemplo | Resultado |
| --- | --- | --- | --- |
| `+` `-` `*` | Suma, resta, multiplicación | `30 * 2500` | `75000` |
| `/` | División (siempre da decimal) | `7 / 2` | `3.5` |
| `//` | División entera | `7 // 2` | `3` |
| `%` | Residuo de la división | `7 % 2` | `1` |
| `**` | Potencia | `2 ** 10` | `1024` |

**De comparación:** devuelven `True` o `False`.

| Operador | Significado | Ejemplo | Resultado |
| --- | --- | --- | --- |
| `==` | Igual a | `"MEDELLIN" == "Medellín"` | `False` |
| `!=` | Distinto de | `clima != "Lluvioso"` | `True` si está soleado |
| `<` `>` `<=` `>=` | Menor, mayor, menor o igual, mayor o igual | `edad >= 13` | Depende de la edad |

El primer ejemplo resume la lección 1.4 en una línea: para Python, "MEDELLIN" y "Medellín" son valores distintos.

No confundas `=` (guardar un valor) con `==` (comparar dos valores). Es uno de los errores más comunes al empezar.

**Lógicos:** combinan comparaciones.

| Operador | Es verdadero cuando | Ejemplo |
| --- | --- | --- |
| `and` | Las dos condiciones se cumplen | `edad >= 13 and edad <= 17` |
| `or` | Al menos una se cumple | `ciudad == "Bello" or ciudad == "Envigado"` |
| `not` | La condición no se cumple | `not correo_valido` |

Python permite escribir los rangos como en matemáticas:

```python
edad = 15
13 <= edad <= 17     # True: cumple la regla del torneo
```

## 3. Texto (strings)

Gran parte de la limpieza de datos es trabajo con texto. Lo que en Excel hacías con `=ESPACIOS()` o `=NOMPROPIO()`, en Python se hace con métodos de texto.

### Mostrar resultados con f-strings

Una f-string es un texto con una `f` delante, donde lo que va entre llaves se reemplaza por su valor.

```python
producto = "Empanada"
unidades = 30
precio = 2500
print(f"Se vendieron {unidades} unidades de {producto}: ${unidades * precio:,}")
# Se vendieron 30 unidades de Empanada: $75,000
```

Dentro de las llaves puedes dar formato: `{valor:,}` agrega separador de miles, `{valor:.2f}` muestra dos decimales y `{valor:.1%}` lo muestra como porcentaje (`0.4567` se ve como `45.7%`). Ojo: el separador de miles de Python es la coma, al estilo de Estados Unidos.

### Métodos de texto para limpiar

Un método se escribe después del valor, con un punto: `texto.metodo()`. Los métodos de texto **no cambian el original**: devuelven un texto nuevo, que tienes que guardar.

<div class="tabla-ancha">

| Método | Qué hace | Ejemplo | Resultado |
| --- | --- | --- | --- |
| `.strip()` | Quita los espacios del inicio y del final | `"␣Medellín␣".strip()` | `"Medellín"` |
| `.lower()` / `.upper()` | Todo en minúscula o en mayúscula | `"MEDELLIN".lower()` | `"medellin"` |
| `.title()` | Primera letra de cada palabra en mayúscula | `"isabella zapata".title()` | `"Isabella Zapata"` |
| `.replace(a, b)` | Reemplaza un texto por otro | `"AURES #1".replace("#", "No.")` | `"AURES No.1"` |
| `.split(sep)` | Parte el texto en una lista | `"2026-10-01".split("-")` | `["2026", "10", "01"]` |
| `" ".join(lista)` | Une una lista en un texto | `" ".join(["LAS", "ESTANCIAS"])` | `"LAS ESTANCIAS"` |
| `.startswith(x)` | ¿Empieza con x? | `"SAN JAVIER".startswith("SAN")` | `True` |

</div>

Los métodos se pueden encadenar:

```python
ciudad = "  medellin "
ciudad_limpia = ciudad.strip().title()
print(ciudad_limpia)     # Medellin  (la tilde hay que corregirla aparte)

# Quitar los espacios dobles en medio del texto: partir y volver a unir
" ".join("LAS  ESTANCIAS".split())    # 'LAS ESTANCIAS'
```

### Otras operaciones útiles

```python
len("Medellín")            # 8  (cuántos caracteres tiene)
"Medellín"[0]             # 'M'  (el primer carácter)
"Medellín"[-1]            # 'n'  (el último)
"Medellín"[:3]            # 'Med' (los tres primeros)
"@" in "salome.a@correo"  # True  (¿contiene una @?)
```

**Python cuenta las posiciones desde 0, no desde 1.** Funciona igual en el texto, en las listas y, más adelante, en pandas.

## 4. Listas, diccionarios y conjuntos

Una variable guarda un valor. Para trabajar con datos necesitas estructuras que guarden muchos valores.

| Estructura | Se escribe con | Qué guarda | Piénsala como |
| --- | --- | --- | --- |
| Lista (`list`) | Corchetes `[ ]` | Valores en orden; se pueden repetir | Una columna de una tabla |
| Diccionario (`dict`) | Llaves `{ }` con `clave: valor` | Valores con un nombre cada uno | Una fila de una tabla, o un registro JSON |
| Conjunto (`set`) | `set( )` | Valores sin orden y sin repetir | Los valores distintos de una columna |

### Listas: una columna de datos

```python
empanadas = [30, 38, 32, 40, 45]   # unidades vendidas de lunes a viernes

empanadas[0]        # 30  (lunes: la posición 0 es la primera)
empanadas[-1]       # 45  (viernes: la última)
empanadas[1:3]      # [38, 32]  (de la posición 1 hasta antes de la 3)
len(empanadas)      # 5
sum(empanadas)      # 185
max(empanadas)      # 45
sum(empanadas) / len(empanadas)   # 37.0  (el promedio)

empanadas.append(41)              # agrega un valor al final
sorted(empanadas, reverse=True)   # [45, 41, 40, 38, 32, 30]
"Sábado" in ["Lunes", "Martes"]    # False  (¿está en la lista?)
```

### Diccionarios: un registro con nombre

Un diccionario guarda pares de **clave** y **valor**. Accedes a cada valor por su clave, no por su posición.

```python
venta = {"dia": "Lunes", "producto": "Empanada", "unidades": 30, "precio": 2500}

venta["producto"]                       # 'Empanada'
venta["unidades"] * venta["precio"]     # 75000
venta["clima"] = "Soleado"              # agrega una clave nueva
venta.get("fecha", "sin dato")          # 'sin dato'  (no existe, y no da error)
venta["fecha"]                          # KeyError: 'fecha'  (no existe, y sí da error)

for clave, valor in venta.items():      # recorrer todas las claves y valores
    print(clave, "->", valor)
```

> **Conexión con las API:** un registro JSON se lee en Python como un diccionario. Los datos anidados son diccionarios dentro de diccionarios, y las listas de JSON son listas de Python.
>
> ```python
> personaje = {"nombre": "Rick Sanchez",
>              "origin": {"name": "Earth (C-137)"},
>              "episode": ["e1", "e2", "e3"]}
>
> personaje["origin"]["name"]    # 'Earth (C-137)'
> len(personaje["episode"])      # 3
> ```

> **Conexión con la limpieza:** un diccionario es la forma natural de escribir una tabla de reemplazos.
>
> ```python
> correcciones = {"IE San José": "I.E. San José", "I.E. San Jose": "I.E. San José"}
> correcciones.get("IE San José", "IE San José")              # 'I.E. San José'
> correcciones.get("Colegio La Salle", "Colegio La Salle")    # 'Colegio La Salle' (no estaba: queda igual)
> ```

### Conjuntos: los valores distintos

Un conjunto elimina los repetidos. Es la forma más rápida de saber cuántos valores distintos tiene una columna, el primer paso para revisar la consistencia.

```python
ciudades = ["Medellín", "Bello", "Medellín", "Envigado", "Medellín"]
set(ciudades)        # {'Bello', 'Envigado', 'Medellín'}
len(set(ciudades))   # 3

sucias = ["Medellín", "Medellin", "MEDELLIN", " Medellín"]
len(set(sucias))     # 4  (para Python son cuatro ciudades distintas)
```

También existen las **tuplas**, como `(6.25, -75.56)`: listas que no se pueden modificar. Se usan para valores que van juntos, como unas coordenadas.

## 5. Condicionales

Un condicional ejecuta un bloque de código solo si se cumple una condición. Esta es la regla del torneo escrita en Python:

```python
edad = 18

if 13 <= edad <= 17:
    print("Puede participar")
elif edad > 17:
    print("Supera la edad máxima")
else:
    print("No alcanza la edad mínima")
# Supera la edad máxima
```

Python revisa las condiciones en orden y ejecuta solo el primer bloque que se cumple. `elif` ("si no, si...") y `else` ("en cualquier otro caso") son opcionales.

**La sangría es obligatoria.** Los espacios al inicio de la línea (cuatro, por convención) indican qué código está dentro del `if`. No es estética: si falta, el programa no se ejecuta. También son obligatorios los dos puntos `:` al final de las líneas del `if`, el `elif` y el `else`.

Para una decisión corta entre dos valores existe una forma de una línea:

```python
precipitacion_mm = 12.4
tipo_dia = "Lluvioso" if precipitacion_mm > 0 else "Seco"
```

## 6. Bucles

Un bucle `for` repite un bloque de código una vez por cada elemento de una lista. Con pocas líneas puedes procesar muchos datos.

```python
empanadas = [30, 38, 32, 40, 45]

for unidades in empanadas:
    print(unidades)
```

Se lee así: "para cada valor de la lista, guárdalo en `unidades` y ejecuta el bloque".

### El patrón del acumulador

El uso más común de un bucle en datos es ir acumulando un resultado: un total, un conteo o el valor más alto.

```python
# Un total
total = 0
for unidades in empanadas:
    total = total + unidades      # también se escribe: total += unidades
print(total)                      # 185

# El día con más ventas, recorriendo dos listas a la vez con zip
dias = ["Lunes", "Martes", "Miércoles", "Jueves", "Viernes"]
mayor = 0
for dia, unidades in zip(dias, empanadas):
    if unidades > mayor:
        mayor = unidades
        dia_mayor = dia
print(dia_mayor, mayor)           # Viernes 45

# Un conteo por categoría, con un diccionario
ciudades = ["Medellín", "Bello", "Medellín", "Envigado", "Medellín"]
conteo = {}
for ciudad in ciudades:
    conteo[ciudad] = conteo.get(ciudad, 0) + 1
print(conteo)                     # {'Medellín': 3, 'Bello': 1, 'Envigado': 1}
```

En el conteo, `conteo.get(ciudad, 0)` devuelve cuántas veces has visto la ciudad hasta ahora, o 0 si es la primera vez, y le suma 1. Es lo mismo que hace una tabla dinámica de Excel.

### Herramientas que acompañan a los bucles

| Herramienta | Qué hace | Ejemplo |
| --- | --- | --- |
| `range(n)` | Genera los números de 0 a n-1 | `for n in range(3):` recorre 0, 1 y 2 |
| `zip(a, b)` | Recorre dos listas a la vez | `for dia, unidades in zip(dias, empanadas):` |
| `enumerate(lista)` | Da la posición y el valor | `for i, dia in enumerate(dias, start=1):` |

### Comprensión de listas: un bucle en una línea

Cuando el bucle solo construye una lista nueva, hay una forma corta que verás mucho en código de otras personas:

```python
sucias = ["  medellin", "Bello ", "MEDELLIN"]
[c.strip().title() for c in sucias]    # ['Medellin', 'Bello', 'Medellin']

[u for u in empanadas if u > 35]       # [38, 40, 45]  (filtrar)
```

## 7. Funciones

Una función es un bloque de código con nombre que recibe datos, hace algo con ellos y devuelve un resultado. Sirve para escribir una regla una sola vez y usarla muchas veces. Ya has usado varias: `len()`, `sum()`, `print()`.

```python
def ingreso(unidades, precio):
    """Devuelve el ingreso de una venta."""
    return unidades * precio

ingreso(30, 2500)                    # 75000
ingreso(precio=2000, unidades=35)    # 70000  (con nombre, el orden no importa)
```

| Parte | En el ejemplo | Para qué sirve |
| --- | --- | --- |
| `def` y el nombre | `def ingreso` | Define la función. El nombre debe decir lo que hace |
| Parámetros | `(unidades, precio)` | Los datos que recibe |
| Docstring | `"""Devuelve el ingreso..."""` | Explica para qué sirve; es opcional, pero muy recomendado |
| `return` | `return unidades * precio` | El resultado que entrega |

### Funciones para limpiar datos

Las reglas de la lección 1.4 se convierten en funciones que puedes reutilizar en cualquier archivo:

```python
def limpiar_texto(texto):
    """Quita los espacios del inicio, del final y los dobles."""
    return " ".join(texto.split())

def puede_participar(edad, minima=13, maxima=17):
    """Aplica la regla de edad del torneo."""
    return minima <= edad <= maxima

limpiar_texto("  LAS  ESTANCIAS ")      # 'LAS ESTANCIAS'
puede_participar(15)                   # True
puede_participar(18)                   # False
puede_participar(18, maxima=18)        # True  (si el torneo cambia la regla)
```

Los parámetros `minima=13` y `maxima=17` tienen **valores por defecto**: si no los escribes, la función usa esos.

### `print` frente a `return`

```python
def saludo_con_print():
    print("hola")

resultado = saludo_con_print()   # muestra: hola
print(resultado)                 # None
```

`print` solo **muestra** un valor en pantalla. `return` lo **entrega** para que puedas guardarlo y usarlo después. Una función sin `return` devuelve `None`. Si tu función "funciona" pero el resultado sale vacío, revisa si usaste `print` en lugar de `return`.

## 8. Módulos y librerías

Python organiza sus herramientas en **módulos** (archivos con funciones relacionadas) y **librerías** (conjuntos de módulos, como pandas). Para usarlos hay que importarlos.

| Forma de importar | Ejemplo | Cómo se usa después |
| --- | --- | --- |
| El módulo completo | `import math` | `math.sqrt(16)` |
| Con un alias | `import pandas as pd` | `pd.read_csv(...)` |
| Solo una parte | `from datetime import date` | `date.today()` |

El alias `pd` para pandas es una convención que usa todo el mundo, igual que `np` para numpy y `plt` para matplotlib. Respétala: es lo que vas a encontrar en cualquier ejemplo.

```python
import math
import statistics
from datetime import date

empanadas = [30, 38, 32, 40, 45]
statistics.mean(empanadas)       # 37  (promedio)
statistics.median(empanadas)     # 38  (mediana)
math.sqrt(16)                    # 4.0

# Fechas: Python entiende el formato ISO de la lección 1.2
inicio = date.fromisoformat("2026-11-02")
fin = date(2026, 11, 6)
(fin - inicio).days              # 4  (días entre las dos fechas)
inicio.strftime("%d/%m/%Y")      # '02/11/2026'  (para mostrarla al estilo colombiano)
```

Una fecha bien guardada (en formato ISO) se puede restar, comparar y mostrar en cualquier formato. Una fecha guardada como texto, no.

> **Conexión con pandas:** todo lo de esta lección reaparece en pandas, que verás en la lección 4.3. Un DataFrame es como un diccionario de listas (una lista por columna), sus columnas tienen tipos (`int64`, `float64`, `str`) y sus métodos de texto (`.str.strip()`, `.str.title()`) son los mismos que aprendiste aquí.

## 9. Errores y cómo leerlos

Los errores no son fracasos: son Python diciéndote exactamente qué no entendió.

**Cómo leer un mensaje de error:** de abajo hacia arriba. La última línea dice el **tipo** de error y la **razón**. Las líneas de arriba señalan en qué línea del código ocurrió.

<div class="tabla-ancha">

| Error | Código que lo causa | Mensaje (última línea) | Qué significa |
| --- | --- | --- | --- |
| `SyntaxError` | `if edad > 17` | `expected ':'` | Falta algo en la escritura; aquí, los dos puntos |
| `IndentationError` | Un `for` sin sangría en la línea de abajo | `expected an indented block after 'for' statement` | Falta la sangría dentro del bloque |
| `NameError` | `print(precio_total)` | `name 'precio_total' is not defined` | La variable no existe: está mal escrita o su celda no se ejecutó |
| `TypeError` | `"45" + 1` | `can only concatenate str (not "int") to str` | Se mezclaron tipos que no se pueden combinar |
| `ValueError` | `int("quince")` | `invalid literal for int() with base 10: 'quince'` | El tipo es correcto, pero el valor no se puede convertir |
| `KeyError` | `venta["fecha"]` | `'fecha'` | La clave no existe en el diccionario |
| `IndexError` | `[30, 38, 32][5]` | `list index out of range` | La posición no existe en la lista |
| `ZeroDivisionError` | `sum([]) / len([])` | `division by zero` | Se dividió entre cero, por ejemplo al promediar una lista vacía |
| `AttributeError` | `(45).upper()` | `'int' object has no attribute 'upper'` | Se usó un método de texto sobre un número |

</div>

En los cuadernos, el `NameError` casi siempre aparece porque no se ejecutó la celda que crea la variable. Es la trampa del orden de ejecución de la lección 4.1.

### Atrapar un error esperado con `try` y `except`

Cuando sabes que un dato puede venir mal, puedes "atrapar" el error para que el programa no se detenga:

```python
def a_entero(texto):
    """Convierte un texto en entero; si no se puede, devuelve None."""
    try:
        return int(texto)
    except ValueError:
        return None

a_entero("15")       # 15
a_entero("quince")   # None
a_entero("")         # None
```

Atrapar un error no es lo mismo que resolverlo: "quince" queda como `None`, es decir, como un dato faltante que hay que revisar. Atrapa solo el error que esperas (`ValueError`), nunca todos.

**Cuando algo falla:** lee la última línea del error, ve a la línea que señala, revisa el tipo y el valor de tus variables con `print(type(x), x)`, y solo después busca en internet o pregúntale a una IA, pegando el mensaje completo.

## 10. Todo junto: limpiar las inscripciones con Python

Este programa junta todo lo de la lección: lee el archivo del torneo de la lección 1.4, lo recorre con un bucle, lo limpia con funciones, quita duplicados con un conjunto y resume con un diccionario.

```python
import csv

# 1. Leer el archivo: cada fila es un diccionario
with open("inscripciones_torneo_sucio.csv", encoding="utf-8") as archivo:
    filas = list(csv.DictReader(archivo))
print(len(filas), "filas leídas")      # 16 filas leídas

# 2. Funciones de limpieza
def limpiar_texto(texto):
    """Quita los espacios del inicio, del final y los dobles."""
    return " ".join(texto.split())

def limpiar_ciudad(texto):
    """Unifica la forma de escribir la ciudad."""
    correcciones = {"Medellin": "Medellín", "Itagui": "Itagüí"}
    ciudad = limpiar_texto(texto).title()
    return correcciones.get(ciudad, ciudad)

# 3. Recorrer las filas, limpiar y quitar duplicados por documento
limpias = []
documentos_vistos = set()
for fila in filas:
    documento = fila["documento"].replace(".", "")
    if documento in documentos_vistos:
        continue                      # ya estaba: se salta
    documentos_vistos.add(documento)
    limpias.append({
        "nombre": limpiar_texto(fila["nombre"]).title(),
        "documento": documento,
        "ciudad": limpiar_ciudad(fila["ciudad"]),
    })

# 4. Resumir
print(len(limpias), "inscritos únicos")   # 14 inscritos únicos

conteo_ciudades = {}
for persona in limpias:
    ciudad = persona["ciudad"]
    conteo_ciudades[ciudad] = conteo_ciudades.get(ciudad, 0) + 1
print(conteo_ciudades)
# {'Medellín': 6, 'Bello': 2, 'Envigado': 3, 'Itagüí': 3}
```

- `with open(...)` abre el archivo y lo cierra solo al terminar. `csv.DictReader` convierte cada fila en un diccionario cuyas claves son los encabezados.
- `continue` salta al siguiente elemento del bucle sin ejecutar el resto del bloque.
- `documentos_vistos` es un conjunto porque solo importa saber si un documento ya apareció.

Con pandas, que verás en la lección 4.3, el mismo conteo se hace en cuatro líneas. Pero esas cuatro líneas solo se entienden si antes entiendes el bucle, el diccionario y los métodos de texto.

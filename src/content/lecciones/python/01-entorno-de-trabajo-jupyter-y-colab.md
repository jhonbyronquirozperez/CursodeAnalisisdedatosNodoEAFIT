---
titulo: "Entorno de trabajo: Jupyter y Colab"
modulo: python
orden: 1
estado: por-preparar
---

Un **cuaderno** (notebook) es un documento donde escribes código, lo ejecutas y ves el resultado justo debajo, junto con tus explicaciones. Es la forma más común de trabajar en análisis de datos.

Un cuaderno tiene dos tipos de celdas:

- **Celdas de código:** se ejecutan y muestran su resultado.
- **Celdas de texto:** sirven para títulos, explicaciones y conclusiones.

## Colab y Jupyter

**Jupyter** es el programa original de cuadernos y se instala en tu computador. **Google Colab** es una versión de Jupyter que funciona en el navegador, sin instalar nada, y guarda tus cuadernos en Google Drive. En este curso usaremos **Colab**.

## Lo básico en Colab

- **Ejecutar una celda:** Shift + Enter.
- **Guardar tu copia:** **Archivo > Guardar una copia en Drive**.
- **Abrir un cuaderno descargado:** **Archivo > Subir cuaderno**.
- **Subir un archivo de datos:** ícono de carpeta en el panel izquierdo > **Subir**. Ojo: estos archivos se borran al cerrar la sesión.

## Cuidado con el orden

<div class="pregunta">

### Haz la prueba

Crea tres celdas y ejecútalas en orden:

```python
precio = 2500
```

```python
print(30 * precio)
```

```python
precio = 3000
```

Ahora ejecuta otra vez la segunda celda. ¿Qué número muestra?

<details>
<summary>Ver respuesta</summary>

Muestra **90000** y no 75000. Colab no lee lo que ves en pantalla: usa el último valor que guardó, y la tercera celda cambió el precio a 3000. Por eso el orden en que ejecutas las celdas importa.

</details>

</div>

**Antes de entregar un cuaderno**, usa **Entorno de ejecución > Reiniciar sesión y ejecutar todo**. Si funciona de arriba abajo sin errores, está listo.

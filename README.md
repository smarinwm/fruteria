# Frutería en Python — aplicación de consola modular

Proyecto educativo desarrollado en **Python** para practicar fundamentos de programación mediante una aplicación de consola que simula la compra de frutas.

El programa muestra un catálogo de productos, permite seleccionar una fruta, indicar la cantidad en kilos, calcular subtotales y generar un resumen final de la compra.

## Funcionalidades

La aplicación permite:

- Mostrar un menú de frutas disponibles.
- Consultar el precio por kilo de cada fruta.
- Seleccionar productos mediante un identificador numérico.
- Introducir la cantidad deseada en kilos.
- Calcular el subtotal de cada compra.
- Realizar varias compras en una misma ejecución.
- Mostrar un resumen final con todos los productos adquiridos.
- Calcular el importe total.
- Controlar selecciones no válidas mediante un límite de intentos.

## Tecnologías utilizadas

- **Python 3**
- Aplicación de consola
- Diccionarios
- Listas
- Funciones
- Bucles
- Condicionales
- Módulos e imports

## Estructura del proyecto

```text
fruteria/
├── coste_frutas.py
├── inventario.py
├── parametros_frutas.py
├── pedir_al_usuario.py
├── print_al_usuario.py
└── README.md
```

### `coste_frutas.py`

Es el punto principal de ejecución.

Coordina:

- La presentación del menú.
- La selección de productos.
- La entrada de kilos.
- El cálculo de subtotales.
- La acumulación de compras.
- El control de errores.
- La impresión del resumen final.

### `inventario.py`

Define el catálogo de frutas mediante un diccionario:

```python
frutas = {
    "1": {"nombre": "manzana", "precio": 10},
    "2": {"nombre": "banana", "precio": 15},
    "3": {"nombre": "naranja", "precio": 20},
    "4": {"nombre": "pera", "precio": 25},
    "5": {"nombre": "uva", "precio": 30},
    "6": {"nombre": "piña", "precio": 35},
}
```

### `pedir_al_usuario.py`

Agrupa las funciones relacionadas con la entrada de datos:

- Selección de fruta.
- Cantidad en kilos.
- Confirmación para continuar comprando.

### `print_al_usuario.py`

Contiene las funciones encargadas de mostrar información:

- Menú de frutas.
- Compra actual.
- Número de intentos fallidos.
- Mensaje de finalización.
- Resumen de la compra.

### `parametros_frutas.py`

Centraliza algunos valores de control de la ejecución:

```python
comprando = True
fallos = 0
limite_fallos = 3
```

## Ejecución

### Requisitos

- **Python 3**

No se necesitan dependencias externas.

### Clonar el repositorio

```bash
git clone https://github.com/smarinwm/fruteria.git
cd fruteria
```

### Ejecutar la aplicación

```bash
python coste_frutas.py
```

En algunos sistemas puede ser necesario utilizar:

```bash
python3 coste_frutas.py
```

## Ejemplo de uso

El programa muestra un menú similar a:

```text
--- Menú de Frutas ---
1. manzana (10 euros/kilo)
2. banana (15 euros/kilo)
3. naranja (20 euros/kilo)
4. pera (25 euros/kilo)
5. uva (30 euros/kilo)
6. piña (35 euros/kilo)
```

Después solicita el producto y la cantidad:

```text
Ingrese el número de la fruta que desea comprar del 1 al 6: 1
Ingrese la cantidad de manzana en kilos: 2
```

y calcula el subtotal:

```text
El costo de 2.0 kilos de manzana es: 20.0 euros.
```

Al finalizar se muestra el resumen completo y el total de la compra.

## Conceptos de Python que permite practicar

Este repositorio puede utilizarse como ejercicio introductorio para trabajar:

- Variables.
- Tipos de datos.
- Entrada y salida por consola.
- Condicionales.
- Bucles `while`.
- Funciones.
- Diccionarios.
- Listas.
- Acceso a estructuras anidadas.
- Operaciones aritméticas.
- Conversión de tipos.
- Importación de módulos.
- Separación del código por responsabilidades.

## Enfoque didáctico

Aunque se trata de un programa pequeño, el código está dividido en varios módulos para evitar concentrar toda la lógica en un único archivo.

Esta organización permite introducir de forma sencilla conceptos como:

- Modularización.
- Reutilización de funciones.
- Separación entre datos, entrada, salida y lógica.
- Mantenimiento de aplicaciones Python.

## Posibles mejoras

Como evolución del ejercicio podrían incorporarse:

- Validación de entradas no numéricas.
- Control de kilos negativos o iguales a cero.
- Uso de `Decimal` para importes monetarios.
- Gestión dinámica del inventario.
- Descuento de stock.
- Separación adicional de la lógica de negocio.
- Pruebas unitarias con `unittest` o `pytest`.
- Persistencia en JSON, CSV o base de datos.
- Interfaz gráfica o versión web.

## Autor

**Silverio Marín** — Docente TIC en Valencia, especializado en programación y desarrollo de software.

Más contenidos sobre **programación y desarrollo de software**:

**[silveriomarin.com/programacion](https://silveriomarin.com/programacion/)**

GitHub: **[@smarinwm](https://github.com/smarinwm)**

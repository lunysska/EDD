# Práctica 6: Sistema de inventario de una tienda

**Tema:** Búsquedas y ordenamientos<br>
**Lenguaje:** Java.<br>
**Entrega:** Individual a través del almacén privado asignado por el laboratorista.<br>
**Fecha de entrega:** No aplica.<br>
**Elaboró:** [Leonardo Gallo](https://github.com/lngallo)

## Contexto
Retomamos el contexto de la pequeña tienda, la cual ya cuenta con un pequeño sistema para administrar los productos disponibles en su inventario.
Por simplicidad, la tienda manejaba como máximo 50 productos, ya no se tendrá esta restricción y continuaremos incrementando las funcionalidades del sistema.

Cada producto tendrá:
- Código
- Nombre
- Precio
- Cantidad disponible

El sistema deberá utilizar archivos para guardar la información al cierre del sistema pero mientras se esté dentro del sistema ocuparemos listas.

## Objetivo

1. Diseñar e implementar en el sistema la búsqueda de productos, usando el algoritmo de _Búsqueda lineal_ o _Búsqueda binaria_ crea la clase _SearchAlgorithms_.
2. Mejorar el sistema ordenando alfabéticamente los productos usando el nombre, cuando se extraen de la base de datos y cuando se vuelven a registrar.
   Para esto en la carpeta _util_ crea una clase _SortingAlgorithms_ e implementa uno de cada grupo:

Algoritmos de orden O(n^2):
   - Bubble sort
   - Selection sort
   - Insertion sort
   - Shell sort
   
Algoritmos de orden O(n log n):
   - Quicksort
   - Merge sort
   - Heapsort
   - Bucket sort

Hint: Para que tus algoritmos funcionen no solo para cadenas en la firma usa tipos de datos genéricos donde especifiques que el tipo de dato debe ser de la interface _Comparable<T>_,
así en la fase de comparación usa el método _compareTo(T o)_.

## Problema

Completa el sistema que muestra el siguiente menú:

**INVENTARIO - Menú de opciones**

**_1. Registrar producto (De manera ordenada)_** <br>
**_2. Mostrar inventario (Ordenado alfabéticamente)_** <br>
**_3. Buscar producto (Búsqueda binaria o lineal)_** <br>
**_4. Actualizar producto_** <br>
**_5. Mostrar productos con existencia baja_**<br>
6. Calcular valor total del inventario<br>
**_7. Salir_** <br>

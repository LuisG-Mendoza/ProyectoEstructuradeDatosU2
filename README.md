# Proyecto 3 – Grafo por Lista de Adyacencia + Coloración Greedy

Materia: Estructura de Datos  
Instituto: Instituto Tecnológico de Software  
Alumno: Luis Mendoza  
Evaluación: 2  
Fecha: 27 de febrero  

---

## Descripción del Proyecto

Este proyecto implementa un grafo no dirigido utilizando una estructura de lista de adyacencia en Python.

Además, se desarrolla un algoritmo de coloración de vértices mediante el método greedy, asegurando que:

- No existan vértices adyacentes con el mismo color.
- Se asignen colores enteros (0, 1, 2, ...).
- Se pueda validar automáticamente si la coloración es correcta.

---

## Funcionalidades Implementadas

### Estructura del Grafo

Se implementaron los siguientes métodos:

- add_vertex(v)
- add_edge(u, v)
- neighbors(v)
- vertices()

El grafo se almacena como un diccionario con el siguiente formato:

{ vertice: [lista_de_vecinos] }

---

### Algoritmo Greedy de Coloración

Se implementaron los siguientes métodos:

- greedy_coloring(order=None)
- order_by_degree_desc()
- validate_coloring(coloring)

El algoritmo funciona asignando el color entero más pequeño disponible que no esté siendo utilizado por los vecinos del vértice actual.

Se implementaron dos órdenes de procesamiento:

1. Orden natural (por nombre o identificador del vértice).
2. Orden por grado descendente.

---

## Pruebas Realizadas

1. Grafo Completo K4  
   - Todos los vértices conectados entre sí.  
   - Resultado esperado: 4 colores.  
   - Validación correcta.

2. Ciclo C5  
   - Grafo en forma de ciclo con 5 vértices.  
   - Resultado esperado: 3 colores.  
   - Validación correcta.

3. Comparación de Órdenes  
   - Se ejecutó el algoritmo con orden natural y con orden por grado descendente.  
   - Se comparó el número total de colores utilizados.

---

## Salida del Programa

El programa muestra:

- Asignación de cada vértice a su color correspondiente (vertice > color).
- Número total de colores utilizados.
- Resultado de la validación de la coloración (True o False).

---

## Lenguaje y Entorno

Lenguaje: Python 3  
Entorno de desarrollo: Google Colab  
Repositorio: GitHub (público)

---

## Conclusión

La coloración greedy demuestra que el orden en el que se procesan los vértices puede influir en el número total de colores utilizados. Aunque este método no garantiza siempre la solución óptima, es eficiente y sencillo de implementar para grafos no dirigidos.

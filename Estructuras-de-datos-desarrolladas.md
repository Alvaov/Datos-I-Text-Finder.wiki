# Lista doblemente enlazada tipo T

Estructura de datos lineal compuesta por elementos llamados nodos los cuales funcionan como eslabones de una cadena real en los cuáles cada nodo posee un valor, una referencia al eslabón siguiente y al anterior. Se implementó una lista tipo T de manera que se pueda trabajar con cualquier tipo de dato. Se utilizó como estructura para almacenar las repeticiones de palabras encontradas en los diferentes archivos de la biblioteca y para guardar una lista de archivos con aquellos elementos que se encuentren en la raíz de la biblioteca.

Fuentes consultadas:

https://www.cs.wcupa.edu/rkline/cs3/generic-lists.html

https://youtu.be/8oCjWIJJI9c

# Nodo tipo T

Estructura de datos que posee tres elementos, una referencia al nodo anterior, una al siguiente y un valor de tipo T que es capaz de almacenar cualquier tipo de valor, es el componente de la lista doblemente enlazada que posee la misma característica de ser tipo T.

Fuente consultada:

https://youtu.be/8oCjWIJJI9c

# Árbol binario de Búsqueda

Es una estructura de datos jerárquica perteneciente a la familia de árboles con la diferencia que solo acepta un máximo de dos hijos y estos se colocan de manera que el izquierdo sea menor al padre y el derecho sea mayor al padre, de esta forma se hace posible realizar una búsqueda rápida en el árbol pues permite descartar la mitad de las opciones con una sola evaluación, es una estructura bastante eficiente que combina las ventajas de inserción rápida como las listas enlazadas y un acceso indexado como los arrays. En este contexto fue utilizado de manera que cada elemento del árbol es una palabra de los archivos indexados, realizando las comparación por palabras utilizando sus caracteres. Posee una raíz de la cual parten los demás archivos que se vayan a añadir.

# Nodo árbol 

Estructura de datos que posee dos referencias, una al hijo izquierdo y otra al hijo derecho, ambos son nodos. Este nodo posee un tipado T que le permite contener cualquier tipo de dato, fue creado con el fin de ser la estructura que compone el árbol binario de búsqueda.

# Stash

Estructura de datos creada debido a la implementación de la solución, contiene diversos elementos requeridos tales como el valor de la palabra, el File al cuál pertenece, y un índice que permite encontrar la palabra dentro del texto original
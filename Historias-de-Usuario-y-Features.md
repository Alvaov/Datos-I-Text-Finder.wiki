# Historias de Usuario

1. Yo como usuario quiero añadir archivos o carpetas a la biblioteca para buscar texto en ellos.

* Construir la interfaz donde se muestre la biblioteca.
* Añadir archivos de texto a la biblioteca.
* Añadir carpetas con archivos de texto a la biblioteca.
* Eliminar archivos de texto de la biblioteca.
* Eliminar carpetas de archivos de texto de la biblioteca.
* Actualizar el treeView con los nuevos elementos restantes.
* Recalcular el árbol con los documentos restantes.
* Validar formatos para los archivos de texto.

2. Yo como usuario quiero ver cual archivo o carpeta estoy agregando a la aplicación para así tener un control de que voy agregando.

* Crear e implementar TreeView.
* Mostrar los archivos que contiene la carpeta.
* Actualizar TreeView si se añaden elementos.
* Actualizar TreeView si se eliminan elementos.

3. Yo como usuario quiero ver cuales archivos están abiertos para no abrirlo 2 veces.

* Validar qué archivos hay en la biblioteca.
* Indicar al usuario que ya se encuentra el archivo que desea agregar.
* Impedir que se repitan documentos en la biblioteca.

4. Yo como usuario quiero poder aplicar la indización de los archivos de la biblioteca para identificarlos mejor.

* Crear el árbol binario.
* Implementación de una lista enlazada.
* Guardar la palabra en un nodo del árbol del documento.
* Guardar la lista de ocurrencias de una misma palabra en un solo nodo.
* Guardar el documento en el que aparece la palabra en la lista.

5. Yo como usuario quiero poder buscar por medio de palabras o frases para encontrar textos específicos.

* Permitir al usuario ingresar su búsqueda.
* Identificar si se busca una palabra, una frase o ambas.
* Permitir al usuario seleccionar palabras específicas de toda la frase digitada.
* Realizar la búsqueda de palabras.
* Realizar la búsqueda de frases.

6. Yo como usuario quiero ver extractos donde aparezca la palabra que busco para comprender el contexto en el que se utiliza la palabra. 

* Agregar el texto aledaño para cada coincidencia como parte del resultado.
* Resaltar en algún color la búsqueda del usuario.

7. Yo como usuario quiero ver todas las apariciones en todos los documentos de lo buscado para saber con detalle qué tanto se utiliza la palabra en los archivos de mi biblioteca.

* Colocar los resultados en la interfaz del usuario.
* Mostrar las coincidencias de todos los documentos indizados.

8. Yo como usuario quiero ordenar los archivos según su nombre para buscar por orden alfabético.

* Encontrar el criterio de ordenamiento para el quicksort.
* Desarrollar el algoritmo Quicksort.
* Implementar el algoritmo Quicksort para ordenamiento por nombre.

9. Yo como usuario quiero ordenar los archivos según su fecha de creación para identificar cuáles son los más recientes.

* Encontrar el criterio de ordenamiento para Bubblesort
* Desarrollar algoritmo de ordenamiento Bubblesort.
* Implementar el algoritmo de ordenamiento para ordenar por fecha.

10. Yo como usuario quiero ordenar los archivos según su tamaño para buscar conocer cuáles son de mayor tamaño.

* Encontrar el criterio de ordenamiento para Radix sort
* Desarrollar el algoritmo Radix Sort.
* Implementar Radix Sort para ordenamiento por tamaño de archivo.

11. Yo como usuario quiero abrir el archivo en la posición donde hayan ocurrencias para visualizar en qué fragmento del documento están los resultados de la búsqueda.

* Permitir al usuario abrir el archivo desde la aplicación.
* Accesar el documento respectivo desde el resultado que se solicite.
* Cargar el texto del documento correspondiente.
* Mostrar el texto en una nueva ventana al usuario.
* Mostrar en la primera posición de la coincidencia buscada.

12. Yo como usuario quiero editar archivos desde la aplicación para poder actualizar los archivos.

* Habilitar la opción al usuario de editar archivos.
* Mostrar el texto editable en una nueva ventana.
* Permitir guardar los cambios realizados.
* Realizar los cambios correspondientes en el archivo de la biblioteca editado.
* Permitir cancelar la edición al usuario.

# Features 
Ordenamiento de archivos:
	
	10,9,8

Funciones archivos en la biblioteca:

	5,4,1,12
Interfaz Visual de la biblioteca:

	7,11,6,3,2

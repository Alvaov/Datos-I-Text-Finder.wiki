* Al utilizar un TreeView se debe utilizar un setCellFactory que llame a una clase en la cuál a través de herencia sea la que indice cómo debe comportarse cada celda que se cree en el TreeView, es desde dicha clase que se especifican todos los comportamientos con diferentes teclas del mouse a través de las cuáles interactúa el usuario, sin este setCellFactory tan solo serán treeItems con una función meramente visual.

* La clase Files posee gran cantidad de métodos estáticos muy útiles para el manejo de archivos dentro de los cuáles está copiar, eliminar que fueron utilizados en la implementación de la aplicación, sin embargo estos métodos requieren el uso de Paths para funcionar correctamente.

* File es una clase que permite abstrar archivos de cualquier tipo en una ruta dada para así permitir manipular los archivos u obtener características de cada archivo en específico como el nombre, la ruta absoluta, el tamaño, la fecha de modificación, la lista de archivos que contiene y demás funciones útiles para la manipulación de archivos.

 
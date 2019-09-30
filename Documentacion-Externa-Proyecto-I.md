**Documentación externa**
***

**A)Breve descripción del problema:**

Se solicita Implementar una aplicación que permite la edición de diagramas lógicos construidos a partir de compuertas lógicas ofrecidas por el sistema y otras construcciones pre construidas por los usuarios. Esto, utilizando estructuras de datos, algoritmos y patrones de diseño, vistos en clase.

**B)Planficación y administración del proyecto:**

https://github.com/juanpcs/Editor-de-Diagramas-de-circuitos/projects/1

**C)Diagrama de clases:**

https://github.com/juanpcs/Editor-de-Diagramas-de-circuitos/blob/master/Diagrama%20de%20clases.png 

**D)Descripción de estructuras de datos desarrolladas:**

Para la realización de este proyecto,  el almacenamiento de objetos(datos) se ha desarrollado en una lista enlazada, la cual, como se sabe,  es una estructura de datos dinámica, que aumenta o disminuye su tamaño automáticamente conforme es necesario. 
Estas listas se componen de nodos los cuales tienen dos atributos: el primero es el item o elemento que va a contener este nodo y el segundo atributo es una referencia al siguiente elemento de la lista.

Básicamente, en cada uno de los nodos de la lista, será guardado un objeto del tipo compuerta lógica, con sus respectivos datos de entradas y salida. 

Se trabaja sobre una lista, debido a su versatilidad, además de poder guardar cualquier tipo de datos dentro de ella y como se dijo antes, ser una estructura dinámica. 

La idea era trabajar con una lista doble, pero al final por complicaciones, y por el hecho de que con una lista simple se logro acceder a los datos de las otras compuertas, se continuo trabajando con una lista simple.

Ya que para utilizar los datos de compuertas anteriores, lo que se realiza es un recorrido de la lista simple, hasta encontrar la compuerta de la cual queremos utilizar algún dato, y luego seleccionar el dato a utilizar.Y asi, es como se logro interconectar una compuerta con otra.

Para finalizar, podríamos resumir todo esto así, para representar el estado del circuito en memoria, se ha diseñado una lista que permita representar las compuertas y sus interconexiones. Es decir, conforme se agregan compuertas al diseño, se agrega un nuevo nodo en la lista el cual podrá utilizar los datos almacenados dentro de otros nodos, esto pudiendo variar de acuerdo al tipo de compuerta.

**E) Descripción detallada de los algoritmos desarrollados:**

Para la realización del proyecto, se llevaron a cabo los siguientes pasos:

Para empezar, se utilizo el patrón de diseño MVC, o modelo vista controlador. Por ende, el proyecto se organizo en tres paquetes.

Para el primer paquete, o sea, el Modelo, para empezar, fue necesario crear la clase principal, la cual es la clase compuerta lógica, con sus respectivos atributos que básicamente son 3, los cuales son las 2 entradas y una salida, excepto la compuerta Not que solo tiene una entrada, luego,a partir de esta clase, se crearon las clases hijas, las cuales son 7, una por cada tipo de compuerta a utilizar. Estas heredan los atributos y métodos de la clase padre, a partir de esto se sobreescriben los métodos de la clase principal, adaptándolos de acuerdo a cada compuerta. Ademas se crea la clase Nodo, la cual es necesaria para poder, crear la lista en el controlador.

Para el segundo paquete, Controlador,se procedió a implementar las clases creadas en en el Modelo, creando una lista para guardar las compuertas en ella, primero, se creo un método encargado de ingresar o almacenar las compuertas en la lista, luego un metodo para recorrer la lista y mostrar los datos de cada compuerta en ella, luego método para recorrer la lista y mostrar la tabla de verdad de la compuertas en ella, y por ultimo, un método para poder interconectar las compuertas. 

Para el ultimo paquete, Vista, que básicamente es la interfaz gráfica, encargada de la interacción del usuarios con las funciones creadas, se empezó por agregar las compuertas a utilizar, seguido de los métodos encargados dela interacción con las compuertas, y luego se crearon métodos encargados del movimiento de las compuertas, seguido por la creación de las funciones para las lineas de conexión que permitirán interconectar las compuertas gráficamente y por ultimo se crearon métodos encargados de mostrar los resultados de las compuertas con determinadas salidas y de generar y mostrar sus tablas de verdad. 

Así, siguiendo estos pasos secuencialmente, fue como se logro desarrollar la realización del proyecto efectivamente.  



**F)Problemas encontrados en forma de bugs de github:** 

https://github.com/juanpcs/Editor-de-Diagramas-de-circuitos/issues

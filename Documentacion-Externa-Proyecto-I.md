**Documentación externa**
***

**A)Breve descripcion del problema:**

Se solicita Implementar una aplicación que permite la edición de diagramas lógicos construidos a partir de compuertas lógicas ofrecidas por el sistema y otras construcciones pre construidas por los usuarios. Esto, utilizando estructuras de datos, algoritmos y patrones de diseño, vistos en clase.

**Diagrama de clases:**

https://github.com/juanpcs/Editor-de-Diagramas-de-circuitos/blob/master/Diagrama%20de%20clases.png 

**D)Descripción de estructuras de datos desarrolladas:**

Para la realización de este proyecto,  el almacenamiento de objetos(datos) se ha desarrollado en una lista enlazada, la cual, como se sabe,  es una estructura de datos dinámica, que aumenta o disminuye su tamaño automáticamente conforme es necesario. 

Básicamente, en cada uno de los nodos de la lista, será guardado un objeto del tipo compuerta lógica, con sus respectivos datos de entradas y salida. 

Se eligió trabajar sobre una lista, debido a su versatilidad, además de poder guardar cualquier tipo de datos dentro de ella. 

Pero esta no será solo una lista simple, si no que se usara una de sus variaciones,  la cual es la lista doblemente enlazada, esto debido a que si queremos enlazar la entrada de una compuerta con la salida de otra, necesitamos contar con una referencia al nodo anterior, el cual es el que contiene los datos que necesitamos, o sea, la salida del nodo anterior que usaremos. 

Analizando esto, se concluye que de fijo se necesita una lista doblemente enlazada, porque con la simple no podríamos acceder a los datos del nodo anterior. 

Descrito también de otra forma, Para representar el estado del circuito en memoria, se ha diseñado una lista que permita representar las compuertas y sus interconexiones. Es decir, conforme se agregan compuertas al diseño, se agrega un nuevo nodo en la lista lista. Dicho nodo puede tener uno o más enlaces a otros nodos dependiendo de las conexiones que soporta dicha compuerta.

**E) Descripción detallada de los algoritmos desarrollados:**



**F)Problemas encontrados en forma de bugs de github:** 

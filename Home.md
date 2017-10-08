Welcome to the APAW-ECP1_GuillermoSanz wiki!

Este proyecto está dividido en 6 paquetes
* models
     * project
     * student
     * size
* singleton
* builder
* composite
* strategy
* utils

En el paquete models se implementan las clases del enunciado: project, student y size.
El paquete utils se usa para resolver la inicialización de una fecha de tipo Calendar.
En los demás paquetes se implementan las clases necesarias para implementar los patrones. Las clases necesarias para implementar dichos patrones se pueden ver en las siguientes imágenes:

Singleton:

![singleton](https://image.ibb.co/gLfNWG/singleton.png)

Builder:

![builder](https://image.ibb.co/iLtLJw/builder.png)

Composite:

![composite](https://image.ibb.co/fH9wQb/composite.png)

El patrón strategy se utiliza cuando un objeto cliente utiliza distintos algoritmos según su contexto en ejecución.
Por ejemplo:
Calcular el área de una forma geométrica. En el ejemplo entregado en la práctica he usado las formas geométricas de círculo y triángulo como ejemplo para calcular sus áreas. Se podrían agregar muchas más.

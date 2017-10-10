# DIA Aplicacion de Diseño
Dia es una aplicación informática de propósito general para la creación de diagramas, desarrollada como parte del proyecto GNOME creada originalmente por Alexander Larsson. Está concebido de forma modular, con diferentes paquetes de formas para diferentes necesidades.

## Introduccion:

Para comenzar a trabajar con dia, es necesario seleccionar la paleta de componentes de UML, en el desplegable. Una vez hecho ésto, tendremos a nuestra disposición elementos para crear diagramas de clases, diagramas de secuencia y diagramas de casos de uso.

### Creacion de Diagrama de Clase:

Para comenzar a trabajar con dia, es necesario seleccionar la paleta de componentes de UML, en el desplegable. Una vez hecho ésto, tendremos a nuestra disposición elementos para crear diagramas de clases, diagramas de secuencia y diagramas de casos de uso. Haciendo doble-clic sobre ella, obtenemos el cuadro de propiedades, en el que es posible seleccionar los atributos y los métodos.
En las pestañas de "atributos" y "operaciones", colocamos todo aquello relativo a la clase. Es necesario especificar el nombre del atributo o método, su visibilidad, su tipo, y sus parámetros, por separado. En esta pestaña principal, marcamos los características de la propia clase, como que sea abstracta.

En un primer paso, creamos la clase Figura, marcada como abstracta. 
El segundo paso consiste en crear el círculo, con sus atributos  y métodos.
Finalmente, el rectángulo, también con sus atributos y métodos. No debemos olvidar marcar el método de Figura como abstracto.
Lo último que haremos será una clase que permitirá insertar nuevas figuras, para después listar las. Supone una relación de asociación con la clase Figura, tal y como se indica en el diagrama.

### Generar el Codigo:

Una vez creado el diagrama, para generar el código fuente es necesario emplear otro proyecto. Es capaz de generar, a partir de diagramas, código para C++, C, Python, C# o Java, entre otros.
El lenguaje por defecto es C++, lo que significa que la forma utilizará el directorio actual para generar las clases en C++, dado el archivo de diagrama, que es como se guardó el diagrama generado.

## Bibliografia:

http://jbgarcia.webs.uvigo.es/asignaturas/TO/usoDia/index.html

https://www.youtube.com/watch?v=ieeoTKt0YPs

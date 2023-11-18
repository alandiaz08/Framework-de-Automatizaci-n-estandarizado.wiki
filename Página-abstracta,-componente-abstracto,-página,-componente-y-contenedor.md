<p float="left">
  <kbd><img src="images/pageRepresent.png" width="400px" height="500px"  border="5"/></kbd>
  <kbd><img src="images/searchPageExampleFlow.png" width="400px" height="500px"  border="5"/> </kbd>
</p>

# Clases abstractas 

El propósito principal de una clase abstracta es hacer que las clases hijas utilicen los métodos dentro de ella sin necesidad de instanciación. La única manera de usar los métodos de una clase abstracta es extendiéndola. La palabra clave 'abstract' se agrega a la declaración de la clase para indicar que es una clase abstracta. También se utiliza para ocultar los detalles de implementación al resto de las clases.

## Página abstracta y componente abstracto 

* Según la definición anterior, la página abstracta y el componente abstracto en WNG se utilizan principalmente para implementar métodos que deben ser usados 
en todas las páginas y componentes sin necesidad de crear un objeto.

* Los métodos comunes a todas las clases de página y componente es asignar un driver y un contenedor respectivamente para la ejecución se implementan dentro de la página abstracta y el componente.

* Hay otras clases abstractas en nuestro marco de trabajo como AbstractBookingModal, AbstractRestaurantInfo y AbstractSideBarPage que son extendidas por los componentes y páginas relevantes.

Por ejemplo, en la siguiente página, los botones de cerrar y volver son comunes en todas las páginas del modal de reserva, lo cual se implementa en la clase padre AbstractBookingModal.

<p align="center">
<img src="images/AbstractBookingModal.png" width="500px" height="750px"/>
</p>

* ## Páginas

Una página es una parte de una aplicación web que contiene toda la información y elementos necesarios relacionados con la funcionalidad que sirve. Por ejemplo, una página de inicio de sesión ayuda al usuario a iniciar sesión en la aplicación y por lo tanto tiene cuadros de texto para el nombre de usuario, la contraseña y un botón para iniciar sesión que dirige a la página de usuario registrado.

En WNG, algunos ejemplos de páginas son:

1. Página de búsqueda - Contiene los resultados de búsqueda.
2. Página del restaurante - Contiene la información del restaurante.

* ## Componentes 

Los componentes son la parte funcional real de una página. Se puede realizar una acción específica sobre ellos y se pueden reutilizar en diferentes páginas. Ejemplo, searchComponent que permite al usuario buscar un restaurante específico y ciudad, está presente tanto en homePage como en SearchPage.

![SearchComponent](images/SearchComponent.png)

![SearchComponent2](images/SearchComponent2.png)


* ## Contenedores

Los contenedores se pueden definir como una caja que contiene los componentes de una página. Son simplemente un bloque de código. La principal ventaja de usar un contenedor es localizar la búsqueda del elemento al nivel del componente y no al nivel de la página. En el siguiente ejemplo, el bloque <div class='_2pjsk'></div> tiene el componente de búsqueda y podemos buscar el elemento comenzando desde este bloque.
 
![container](images/ContainerExample.png)

Una página puede tener múltiples componentes y cada componente se inicializa con un contenedor. El propósito principal de dividir una página en componentes es hacer que el código sea legible, mantenible y reutilizable.

* ### Ejemplo  

![searchPage](images/searchPageExample.png)

En WNG, el propósito principal de SearchPage es mostrar los resultados de búsqueda. Podemos acceder directamente a los elementos de la página como Mapas, Resultados de búsqueda y especificar la fecha, hora y el número de personas. Pero si lo hacemos, el código estará mal organizado y no habrá modularidad. Sería difícil modificar o actualizar los elementos si hay un cambio.

La mejor práctica es dividir la página entera en Header, Google Maps, DHP, searchComponent y footer, lo que los convierte en módulos independientes que realizan cada uno una acción específica. Cada componente debe ser inicializado en una página lo que nos permite usar los métodos y localizadores definidos dentro de ellos.

> Caso especial: En algunos casos, puede haber un componente dentro de otro componente como un elemento de reserva dentro de una lista de reservas. La necesidad de tal disposición es organizar y separar las acciones realizadas sobre ellos.

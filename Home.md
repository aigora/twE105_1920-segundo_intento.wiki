![](https://github.com/aigora/twE105_1920-segundo_intento/blob/master/logo.jpg?raw=true)

***

Cinetsidi se trata de un programa de manejo de datos para las taquillas de un cine. Está completamente enfocado para ayudar y facilitar el trabajo de un taquillero de un cine. TODOS los aspectos del código pueden ser editables desde los defines, desde el número de salas y películas hasta la contraseña o la dimensiones de cada sala.

# Funcionamiento
### 1.Diagrama de flujo general
En primer lugar se muestra el diagrama de flujo que representa el funcionamiento general del programa realizado.

![](https://github.com/aigora/twE105_1920-segundo_intento/blob/master/fotoswiki/_Diagrama%20de%20flujo.png)

 A continuación se explica el codigo del programa asociado a cada opcion del menu, que se puede ver en el diagrama anterior.

### 2.Inicio de sesión
El programa arranca pidiendo un nombre de usuario y la contraseña.

![](https://github.com/aigora/twE105_1920-segundo_intento/blob/master/fotoswiki/iniciosesion29.PNG)

A continuación, el programa está pensado para que el trabajador llegue, introduzca los datos del día y realice su trabajo bajo las indicaciones del código. Cuando el trabajador termine de introducir los datos de la película, saldrá un mensaje de confirmación para comprobar que todo es correcto.

![](https://github.com/aigora/twE105_1920-segundo_intento/blob/master/fotoswiki/peliculasyhora29.PNG)

Una vez finalizado este proceso, el programa comienza un bucle conocido como menú que consta de 2 opciones:
      1.Comprar entradas.
      2.Cerrar el programa.

![](https://github.com/aigora/twE105_1920-segundo_intento/blob/master/fotoswiki/2opciones.PNG)

### Opción 1(Comprar entradas):
Como taquillero, siguiendo las indicaciones del programa, tendrás que preguntar al cliente qué película quiere ver,

![](https://github.com/aigora/twE105_1920-segundo_intento/blob/master/fotoswiki/eleccionsala.PNG)

El número de entradas,

![](https://github.com/aigora/twE105_1920-segundo_intento/blob/master/fotoswiki/numerodeentradas29.PNG)

Y por último, la selección de asientos. Este proceso se realiza mediante una matriz almacenada en el vector de estructuras.

![](https://github.com/aigora/twE105_1920-segundo_intento/blob/master/fotoswiki/elecci%C3%B3nasientos.PNG)

Una vez elegidos los asientos, el programa calcula el precio y pregunta si el cliente posee algún tipo de descuento.

![](https://github.com/aigora/twE105_1920-segundo_intento/blob/master/fotoswiki/descuento29.PNG)

Una vez terminada la compra, se almacena toda la información de compra así como precios y descuentos de cada consumidor en un fichero llamado "recibo". Del mismo modo, con la ayuda de una estructura que ha ido almacenando todos los datos introducidos, se crea un segundo fichero de nombre "entrada" en el que se imprime toda la información que el cliente necesita para disfrutar de la película como la sala y hora, el número de asientos así como la fila y columna de cada uno de ellos individualmente.

Estos ficheros están hechos para que la información que se almacene ahí y una máquina rápidamente los imprima para que el taquillero pueda entregarselos al cliente. Los ficheros se limpian cada mañana automáticamente cuando el trabajador compila el código.

![](https://github.com/aigora/twE105_1920-segundo_intento/blob/master/fotoswiki/ticket.PNG)

***NOTA: He incluido un comentario grande al inicio de nuestro código que explica de manera muy superficial y resumida como hemos logrado y de que forma usamos las competencias exigidas para este proyecto; ficheros, vectores de estructuras y funciones.




***

## Registros
La programación de los microcontroladores PIC se basa en la configuración de los distintos registros de los que dispone. Todos los registros del PIC son de 8 bits y cada bit  del registro cumple una función específica, que se debe configurar para que el microcontrolador realice la tarea que se quiere llevar acabo. 

![](https://github.com/Borxo/Programming-PIC-Microcontrollers-MiniTutoriales/blob/master/Imagenes/registro.PNG)

Cada registro se configura poniendo a “0” o “1” los bit del registro que se quiere configurar. En los apartados siguientes se explicarán los registros más importantes que se pueden configurar en un PIC. 

Para saber los registros y lo que hace cada bit, es necesario tener siempre a mano el Datasheet, donde se especifica la función de cada registro. 

El datasheet del PIC16F1936 esta disponible para descarga, en la primera pagina de la Wiki. 
##  Bancos 
![](https://github.com/Borxo/Programming-PIC-Microcontrollers-MiniTutoriales/blob/master/Imagenes/Banco.PNG)

La memoria del PIC se divide en 31 Bancos, cada uno de estos Bancos contiene los registros con el que se va a configurar el PIC, también cuentan con partes de memoria que están reservadas por el microcontrolador y otras que son de uso general, lo que permite almacenar en ese apartado la información que desee el usuario. 

En cuanto al número de banco donde este cada registro o cuál es su posición de memoria no debe de preocuparnos, ya que no se va a trabajar a tan bajo nivel y toda esa tarea se va a encargar el compilador. 

## Memoria del PIC 
Los PIC cuentan con 3 memorias: memoria ROM, RAM y EEPROM. Cada una de ellas tiene un tamaño que suele ser definido por la gama del PIC, unas características y una función dentro del PIC.
![](https://github.com/Borxo/Programming-PIC-Microcontrollers-MiniTutoriales/blob/master/Imagenes/Esquema%20memoria%20general_Mesa%20de%20trabajo%201.png)

## Memoria ROM
Se trata de una memoria de tipo FLASH, las cuales se escriben de manera eléctrica. Su función es la de almacenar el programa de manera permanente dentro del PIC, ya que se trata de una memoria no volátil. 
## Memoria EEPROM
Permite al usuario y al microcontrolador guardar datos en ella, se trata también de una memoria no volátil por lo que cuando se desactiva la fuente de alimentación sigue toda esa información almacenada en el microcontrolador.
## Memoria RAM 
La memoria mas compleja e importante de los microcontroladores PIC, es donde se encuentran los registros de configuración del PIC, los cuales se dividen en dos bloques los registros de funciones especiales y los registros de propósito general.

![](https://github.com/Borxo/Programming-PIC-Microcontrollers-MiniTutoriales/blob/master/Imagenes/esquema%20memoria_Mesa%20de%20trabajo%201.png)
### Registros de funciones especiales (SFR)
Se tratan de registros ya determinados de fabrica y no pueden modificarse en cuanto a su posición de memoria o tamaño, ya que estos registros están interconectados con los distintos bloques del PIC como son los periféricos. En muchos casos el usuario podrá leer o escribir el valor de los bit de los distintos registros, esto se realizara de una manera simple, ya que tanto los registros como los bit del registro cuenta con un nombre para distinguirles. 

### 
Registros de propósito general 
Se utilizan para almacenar los valores de las variables y resultados que se han generado en la ejecución del programa. 

> Esta memoria es volátil, por lo que cuando se desactiva la fuente de alimentación se borra toda su configuración, por lo que debe ser configurada cada vez que se inicia el programa.

## Bancos 

Los registros que se han comentado anteriormente están distribuidos en distintos bloques de memoria dentro de la memoria RAM, estos bloques son los llamados bancos. Dependiendo del microcontrolador tiene mas o menos Bancos, por ejemplo, el PIC16F84 tiene solo dos bancos, mientras que el PIC16F1936 (que es el PIC que se va a utilizar), tiene 31 bancos. 
La información en que banco se encuentra cada registro es de vital importancia cuando se programa en ensamblador, ya que no se puede configurar un registro en un banco que no existe, pero en este caso no debe preocuparnos, ya que esa función se encarga el compilador. 
![](https://github.com/Borxo/Programming-PIC-Microcontrollers-MiniTutoriales/blob/master/Imagenes/Banco.PNG)

## Pila

Dentro de la RAM cuenta con un pequeño espacio destinado para lo que se denomina “Pila”. La pila sirve para cuando se realiza una interrupción o cuando se llama a una subrutina, antes de que se ejecute alguna de estas instrucciones, el CPU ejecuta una instrucción que coloca en la pila la dirección en la que se encuentra en ese momento en el programa, después se ejecuta la instrucción y cuando acaba la CPU lee el dato que ha guardado en la pila para volver donde se había quedado en el programa y seguir ejecutándolo. Cuando la CPU lee el dato que necesita de la pila, se borra automáticamente, ya que no lo necesita para nada, pero hay que tener cuidado ya que la pila tiene un tamaño muy limitado y si se van creando llamadas recurrentes, el microcontrolador puede sufrir un desbordamiento de la pila, haciendo que se sobrescriban los datos y haciendo que se cuelgue todo el programa, ya que cuando un dato se sobrescribe, al igual que cuando se borra, es irrecuperable. 
![](https://github.com/Borxo/Programming-PIC-Microcontrollers-MiniTutoriales/blob/master/Imagenes/Pila_Mesa%20de%20trabajo%201.png)
Otro error que puede aparecer cuando se trabaja con la pila, es que la CPU no ha guardado por alguna razón la información o que se ha perdido, entonces cuando vuelve para buscar esa información no la encuentra y hace que el microcontrolador se quede colgado, ha esto se le denomina Subdesbordamiento de la Pila. 

### Acceso a la pila 
El acceso a la pila se realiza por medio de los registro STKTPR y registro TOS, el registro STKTPR es de lectura y escritura y almacena el valor en el que se esta apuntando a la pila, en cuanto al registro TOS también es de lectura y escritura, se trata de un registro de 15 bits dividido en dos de 8, TOSH para la parte alta y TOSL para la parte baja, se almacena la posición mas alta que este ocupada de la pila, en definitiva sirven para la gestión de la pila. 
En el registro PCON, contiene los bit’s  STKOVF y STKUNF, que se tratan de los flag por desbordamiento o subdesbordamiento respectivamente, es decir, estos bit cuando ocurre un desbordamiento o subdesbordamiento en la pila pasa el valor bit a “1”.

![](https://github.com/Borxo/Programming-PIC-Microcontrollers-MiniTutoriales/blob/master/Imagenes/Registro_PCON.png)

Por medio de estos bits el sistema de organización de la pila va colocando los datos y también puede servir al usuario si se ha producido un desbordamiento o subdesbordamiento, pero no evitan que pase por lo que el microcontrolador se quedaría colgado.

 Como sistema de protección el PIC, tiene un mecanismo que revisa el estado de estos bits y si se activa uno de ellos realiza un reset del microcontrolador. Este mecanismo se activa a través de la palabra de configuración STVREN, que se explicaran mas adelante. 

#### Acceso al iniciar el microcontrolador
Cuando se inicia el microcontrolador la pila se encuentra vacía, por lo que el registro STKPTR apunta a 0x1F, en el caso de que este habilitado el sistema de reinicio por desbordamiento o Subdesbordamiento, posicionará la parte superior en la posición 0x00 y si esta desactivado mantendrá la posición en la parte mas alta 0x0F. Estos valores son almacenados en el registro TOS. 
![](https://github.com/Borxo/Programming-PIC-Microcontrollers-MiniTutoriales/blob/master/Imagenes/Pila_acceso_Mesa%20de%20trabajo%201.png)

#### Acceso cuando se a producido una carga 
Cuando se accede para recuperar la información almacenada en ella, el registro STKPTR se colocará en la posición 0x00, ya que es donde se encuentra la información que se necesita y disminuye el espacio de la pila, eliminando la posición 0x1F. 
![](https://github.com/Borxo/Programming-PIC-Microcontrollers-MiniTutoriales/blob/master/Imagenes/Pila_acceso_1_Mesa%20de%20trabajo%201.png)

#### Acceso pila completa 
Estos datos se irán almacenando consecutivamente cuando se produzca una llamada o interrupción, hasta llenar la pila. 

Cuando la pila está llena, el registro STKPTR apuntara a la posición 0x10, al carecer de esta posición, se toma como idéntica la posición 0x00 y dependiendo si se activado o no, el reinicio por desbordamiento o Subdesbordamiento realizara una u otra operación.
 En el caso de que esta activado se produce el reinicio y no sobrescribe la información y por el caso contrario esta deshabilitado sobrescribe el dato perdiendo toda esa información. 
![](https://github.com/Borxo/Programming-PIC-Microcontrollers-MiniTutoriales/blob/master/Imagenes/Pila_acceso_2_Mesa%20de%20trabajo%201.png)

> En el PIC16F1936 cuenta con 16 niveles de 15 Bits cada uno. 

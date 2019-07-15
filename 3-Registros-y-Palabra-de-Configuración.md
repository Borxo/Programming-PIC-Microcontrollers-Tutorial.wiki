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

## Palabra de Configuración 
También llamados los Bit de configuración, estos bits permiten el configurar los aspectos más generales del microcontrolador, estos bits se guardan en una localización especifica de memoria y se graban en el mismo momento que se graban el PIC. Cuanto mas complejos son los PIC disponen de muchas mas palabras de configuración, ya que se pueden configurar muchas mas cosas. 

Cuando se programe se deben incluir al inicio del programa y el compilador se encargará de configurar el microcontrolador según estos bits. 

### Configuración 1º Palabras

![](https://github.com/Borxo/Programming-PIC-Microcontrollers-MiniTutoriales/blob/master/Imagenes/1_2_Palabra_Tabla.png)
![](https://github.com/Borxo/Programming-PIC-Microcontrollers-MiniTutoriales/blob/master/Imagenes/1_1_Palabra_Tabla.png)
#### Config FOSC<2:0>
**Selección del oscilador:** Sirve para decir al microcontrolador el tipo y la velocidad del oscilador que se va a utilizar. 
![](https://github.com/Borxo/Programming-PIC-Microcontrollers-MiniTutoriales/blob/master/Imagenes/FOSC_Tabla.png)

#### Config WDTE<1:0>
**Activación del Watch dog (Perro guardian):** El perro guardián se trata de un mecanismo de seguridad que permite reiniciar el microcontrolador, cuando se queda bloqueado. Este se trata de un Timer que esta siempre contando en segundo plano, cuando este llega a desbordarse, es decir, llega a su valor máximo reinicia el microcontrolador.
![](https://github.com/Borxo/Programming-PIC-Microcontrollers-MiniTutoriales/blob/master/Imagenes/WDTE_Tabla.png)

#### Config PWRTE
**Activación del temporizador de encendido**: Se trata de un temporizador que hace que se retrase en un periodo muy corto el encendido del PIC, permitiendo así que la señal de alimentación se estabilice. 
![](https://github.com/Borxo/Programming-PIC-Microcontrollers-MiniTutoriales/blob/master/Imagenes/PWRTE_Tabla.png)

#### Config MCLRE
**Configuración del PIC MCLR:** Activando esta opción hace que el Pin MCLR funcione como un master Reset, en el caso de que se desactive el Pin funcionara como un Pin E/S de propósito general y el MCLR se conectara internamente a VCC, activando así el PIC. 
![](https://github.com/Borxo/Programming-PIC-Microcontrollers-MiniTutoriales/blob/master/Imagenes/MCLRE_Tabla.png)
> Si  la palabra de configuración LVP esta activado ignorara la configuración de este bit. 



#### Config CP
**Activación del código de la memoria flash:** Se trata de un mecanismo que solo permite la lectura del código cuando se está ejecutando el PIC, pero no permite extraer el código del PIC. 
![](https://github.com/Borxo/Programming-PIC-Microcontrollers-MiniTutoriales/blob/master/Imagenes/CP_Tabla.png)

#### Config CPD
**Igual que el anterior pero orientado a la memoria EEPROM.** 
![](https://github.com/Borxo/Programming-PIC-Microcontrollers-MiniTutoriales/blob/master/Imagenes/CPD_Tabla.png)

#### Config BOREN<1:0>
Reset por bajada de alimentación. Se trata de una configuración de protección, que se activa cuando la tensión de alimentación baja de cierto umbral. Cuando se activa realiza un reinicio del microntrolador y se activa automáticamente el temporizador de encendido, comentado anteriormente, esperando que se estabilice la fuente de alimentación, en el caso de que no se estabilice la fuente de alimentación el microcontrolador estará en modo reinicio hasta que se estabilice. 
![](https://github.com/Borxo/Programming-PIC-Microcontrollers-MiniTutoriales/blob/master/Imagenes/BOREN_Tabla.png)

#### Config CLKOUTEN
**Habilitación para conectar el reloj de trabajo al pin CLKOUT del PIC. **
![](https://github.com/Borxo/Programming-PIC-Microcontrollers-MiniTutoriales/blob/master/Imagenes/CLKOUTEN_Tabla.png)

#### Confing IESO
**Conmutación de los osciladores:** Se trata de un mecanismo que permite al PIC cambiar entre el oscilador interno al externo y viceversa, este proceso se realiza de manera automática según estime el microcontrolador. 
![](https://github.com/Borxo/Programming-PIC-Microcontrollers-MiniTutoriales/blob/master/Imagenes/IESO_Tabla.png)

#### Config FCMEN
**Seguridad de fallo del reloj:** Es un mecanismo que actúa de manera automática cuando deja de funcionar el oscilador externo que esta conectado al PIC. Cuando esta deja de funcionar, el microcontrolador hace una reconexión a uno de los osciladores internos del PIC para mantener el microcontrolador funcionando. 
![](https://github.com/Borxo/Programming-PIC-Microcontrollers-MiniTutoriales/blob/master/Imagenes/FCMEN_Tabla.png)

### Configuración 2º Palabras
![](https://github.com/Borxo/Programming-PIC-Microcontrollers-MiniTutoriales/blob/master/Imagenes/2_1_Palabra_Tabla.png)
![](https://github.com/Borxo/Programming-PIC-Microcontrollers-MiniTutoriales/blob/master/Imagenes/2_2_Palabra_Tabla.png)
#### Config WRT
**Habilitación de protección de escritura de la memoria flash.**
![](https://github.com/Borxo/Programming-PIC-Microcontrollers-MiniTutoriales/blob/master/Imagenes/WRT_Tablas.png)

#### Config PLLEN 
**Habilitación del modulo PLL (Phase Locked Loop):** Se trata de un multiplicador de frecuencia en este caso por X4, se suele utilizar para osciladores de baja frecuencias. Con este modo el PIC16F1936 puede alcanzar como frecuencia máxima 32 Mhz.
![](https://github.com/Borxo/Programming-PIC-Microcontrollers-MiniTutoriales/blob/master/Imagenes/PLLEN_Tabla.png)

#### Config STVREN
**Habilitación del reinicio por desbordamiento o subdesbordamiento de la Pila:** Cuando software genere una redirección de la solicitud del almacenamiento de la pila, ya que toda la pila se encuentra completa o se llama a un elemento de la memoria que no existe, el microcontrolador puede reescribir en lugares donde no debe y dar errores en la ejecución. Cuando esta opción está habilitada y detecta el desbordamiento o subdesbordamiento de la pila procede hacer un reinicio del microcontrolador. 
![](https://github.com/Borxo/Programming-PIC-Microcontrollers-MiniTutoriales/blob/master/Imagenes/STVREN_Tabla.png)

#### Config BORV
**Configuración del umbral de tensión:** Sirve para establecer el umbral tensión necesario para que vuelva a realimentarse el PIC, esta asociado al modo Brown-out. 
![](https://github.com/Borxo/Programming-PIC-Microcontrollers-MiniTutoriales/blob/master/Imagenes/BORV_Tabla.png)

#### Config LVP 
**Método de programación a bajo Voltaje:** Se trata de un método que permite programar el PIC con la tensión del dispositivo. No se suele utilizar
![](https://github.com/Borxo/Programming-PIC-Microcontrollers-MiniTutoriales/blob/master/Imagenes/LVP_Tabla.png)

#### Config VCAPEN <1:0> y DEBUG
Los bits VCAPEN<1:0> y DEBUG. Se han omitido, ya que no tiene funcionalidad en el PIC16F1936, por otro lado, los bit que están “vacíos” son bits reservados por el sistema y no se pueden ni leer y escribir. 











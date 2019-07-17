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
**Habilitación del reinicio por desbordamiento o subdesbordamiento de la Pila:** Cuando software genere una redirección de la solicitud del almacenamiento de la pila, ya que  la pila a sobreescrito la información, por desbordamiento o se llama a un elemento de la pila que no existe,sufriendo el subdesbordamiento. Cuando esta opción está habilitada y detecta el desbordamiento o subdesbordamiento de la pila procede hacer un reinicio del microcontrolador. 
![](https://github.com/Borxo/Programming-PIC-Microcontrollers-MiniTutoriales/blob/master/Imagenes/STVREN_Tabla.png)

#### Config BORV
**Configuración del umbral de tensión:** Sirve para establecer el umbral tensión necesario para que vuelva a realimentarse el PIC, esta asociado al modo Brown-out. 
![](https://github.com/Borxo/Programming-PIC-Microcontrollers-MiniTutoriales/blob/master/Imagenes/BORV_Tabla.png)

#### Config LVP 
**Método de programación a bajo Voltaje:** Se trata de un método que permite programar el PIC con la tensión del dispositivo. No se suele utilizar
![](https://github.com/Borxo/Programming-PIC-Microcontrollers-MiniTutoriales/blob/master/Imagenes/LVP_Tabla.png)

> Los bits VCAPEN<1:0> y DEBUG. Se han omitido, ya que no tiene funcionalidad en el PIC16F1936, por otro lado, los bit que están “vacíos” son bits reservados por el sistema y no se pueden ni leer y escribir. 

### Ejemplo de Palabra de configuración del PIC16F1936
~~~~C
//Palabras de configuración
// CONFIG1
#pragma config FOSC = INTOSC    // Oscillator Selection (INTOSC oscillator: I/O function on CLKIN pin)
#pragma config WDTE = OFF       // Watchdog Timer Enable (WDT disabled)
#pragma config PWRTE = OFF      // Power-up Timer Enable (PWRT disabled)
#pragma config MCLRE = OFF      // MCLR Pin Function Select (MCLR/VPP pin function is digital input)
#pragma config CP = OFF         // Flash Program Memory Code Protection (Program memory code protection is disabled)
#pragma config CPD = OFF        // Data Memory Code Protection (Data memory code protection is disabled)
#pragma config BOREN = OFF      // Brown-out Reset Enable (Brown-out Reset disabled)
#pragma config CLKOUTEN = OFF   // Clock Out Enable (CLKOUT function is disabled. I/O or oscillator function on the CLKOUT pin)
#pragma config IESO = OFF       // Internal/External Switchover (Internal/External Switchover mode is disabled)
#pragma config FCMEN = OFF      // Fail-Safe Clock Monitor Enable (Fail-Safe Clock Monitor is disabled)

// CONFIG2
#pragma config WRT = OFF        // Flash Memory Self-Write Protection (Write protection off)
#pragma config PLLEN = ON       // PLL Enable (4x PLL enabled)
#pragma config STVREN = ON      // Stack Overflow/Underflow Reset Enable (Stack Overflow or Underflow will cause a Reset)
#pragma config BORV = LO        // Brown-out Reset Voltage Selection (Brown-out Reset Voltage (Vbor), low trip point selected.)
#pragma config LVP = OFF        // Low-Voltage Programming Enable (High-voltage on MCLR/VPP must be used for programming)
~~~~












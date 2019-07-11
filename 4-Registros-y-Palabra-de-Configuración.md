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

















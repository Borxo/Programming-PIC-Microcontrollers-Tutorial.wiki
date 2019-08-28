## Modo Contador (Timer0)
Se va a realizar un circuito sencillo donde se utilizara el Timer0 como contador, se va introducir una señal de reloj de 50 Hz por el Pin RA4 que tiene la función T0CKL, a cada flanco de subida que entre por este pin incrementara uno al valor del Timer0. 

Cuando se desborde el Timer0 hará que conmute un led que esta conectado al pin RC2. El led conmutara ha una velocidad de 8 Hz, es decir, que se apagara o encendera cada 250 ms. 
## Circuito 
### Esquema
![](https://github.com/Borxo/Programming-PIC-Microcontrollers-MiniTutoriales/blob/master/Imagenes/Circuito_Timer0_Contador_Mesa%20de%20trabajo%201.png)
### Material
* El microcontrolador PIC (en este caso PIC16F1936).
* Generador de Señal externa. 
* Resistencia 330 Ohm (Resistencia típica para los leds).
* Led verde. 
### Explicación del circuito 
Se conectará el generador de señal externa con una frecuencia de 50hz al Pin RA4 y el led al Pin RC4 por medio de una resistencia de 330 Ohm. El led se conectará a la resistencia por medio de la patilla del ánodo y el cátodo se llevará a GND. 
## Calculo 
Para calcular el tiempo que tarda en desbordarse el Timer0 en modo contador, se utilizara la formula vista anteriormente. 
![](https://github.com/Borxo/Programming-PIC-Microcontrollers-Tutorial/blob/master/Imagenes/Formula_Timer0_Contador_Mesa%20de%20trabajo%201.png)
En este caso la frecuencia del reloj externo conectada al pin T0CKI, es de 50Hz que convertido en microsegundos son 20000us. El contador se iniciará en 250 y con un prescaler de 2. 

Para calcular el Reloj de trabajo (TCY) se obtiene por la siguiente formula. 
![](https://github.com/Borxo/Programming-PIC-Microcontrollers-Tutorial/blob/master/Imagenes/Formula_Timer0_Contador_Ejercicio1_3.png)
Fosc es la frecuencia que se utiliza para que funcione el microcontrolador. En este caso se utiliza el oscilador interno a una frecuencia de 1Mhz, este se divide por 4 obteniendo así la frecuencia del reloj de trabajo y se multiplica por 2 obteniendo así el resultado para la formula principal.  
![](https://github.com/Borxo/Programming-PIC-Microcontrollers-Tutorial/blob/master/Imagenes/Formula_Timer0_Contador_Ejercicio1_4.png)
Con toda la información recogida se sustituyen los valores en la formula y el resultado de la formula es lo que tarda en desbordarse el Timer0 en microsegundos. 
![](https://github.com/Borxo/Programming-PIC-Microcontrollers-Tutorial/blob/master/Imagenes/Formula_Timer0_Contador_Ejercicio1_2.png)
Si se pasa este valor a segundos se obtiene 0,25 Segundos, obteniendo así que el parpadeo del Led se realizara a la frecuencia de 4Hz. 
## Código 
~~~~C
/*
 * Programa: Timer0_Contador. 
 * Microcontrolador: PIC16F1936.
 * Autor: Borxo García.
 */

//Palabras de configuración
// CONFIG1
#pragma config FOSC = INTOSC    
#pragma config WDTE = OFF       
#pragma config PWRTE = OFF      
#pragma config MCLRE = OFF      
#pragma config CP = OFF         
#pragma config CPD = OFF       
#pragma config BOREN = OFF      
#pragma config CLKOUTEN = OFF   
#pragma config IESO = OFF       
#pragma config FCMEN = OFF      

// CONFIG2
#pragma config WRT = OFF        
#pragma config PLLEN = OFF       
#pragma config STVREN = OFF      
#pragma config BORV = LO        
#pragma config LVP = OFF        

//Velocidad del oscilador interno//
#define _XTAL_FREQ 1000000

//Librerias//
#include <xc.h>

void main (void)
{
    //Configuración de los Puertos//
    TRISA=0xFF;                 //Puerto A como Entradas.
    TRISC=0x00;                 //Puerto C como Salidas.
    
    //Configuración Timer0//
    OPTION_REG=0b10111000;      // Reloj Externo,Flanco de Subida y
                                // 2X prescaler. 
    T0XCS=0;                    // Desactivado en el Modo contador.
    
    //Oscilador//
    OSCCON=0b01011000;          //1Mhz.
    
    while (1)
        {
            TMR0=250;           //Valor de inicio del Timer0.    
            TMR0IF=0;           //Se borra el flag desbordamiento del Timer0.
            while(TMR0IF==0);   //Se espera desbordamiento del Timer0.
            RC2^=1;             //Conmutación del Pin RC2. 
        }    
}
~~~~
### Explicación del código
En primera instancia se incluirá la cabecera y las directivas de preprocesador donde se incluirán las palabras de configuración, la velocidad del oscilador que se va a utilizar y las librerías que se van utilizar dentro del código. 

De forma de recordatorio todo lo que está dentro de la función “void main(void)” , pero fuera de bucle “While(1)”, se ejecutara solo una vez y lo que haya dentro del bucle se ejecutara constantemente. 

Las primeras líneas dentro del main, servirán para configurar los puertos, el Timer0 que se va a utilizar y el oscilador interno. 

En este caso se va a utilizar el Puerto A y el Puerto C, se configurar el Puerto A como entradas ya que el pin RA4, se encuentra la función “T0CKL” que es por donde se va a introducir la señal de reloj externa, en cuanto el Puerto C se conectara un led al pin RC2 que conmutara cada vez que desborde el Timer0. Para ahorrar tiempo se configura todo el puerto con la misma configuración y en este caso de manera hexadecimal. 
~~~~C
    //Configuración de los Puertos//
    TRISA=0xFF;                 //Puerto A como Entradas.
    TRISC=0x00;                 //Puerto C como Salidas.
~~~~
A continuación, se encuentra la configuración del Timer0, que se realiza por medio del registro OPTION_REG y en forma binaria, facilitando la compresión del código. La configuración del Timer0 es bit TMR0CS a 1, haciendo que el reloj que le gobierne sea externo (Modo contador), el TMR0SE a 1, para que cuando detecte un flanco de subida incremente uno al Timer0 y por ultimo se activara el prescaler con el bit PSA a 1 y con un prescaler de 2, con los bit’s PS a 0 los 3 bit’s.
 
Para la utilización del Timer0 como contador se debe configurar el bit T0XCS del registro CPSCON0 a 0. 
~~~~C
    //Configuración Timer0//
    OPTION_REG=0b10111000;      // Reloj Externo,Flanco de Subida y
                                // 2X prescaler. 
    T0XCS=0;                    // Desactivado en el Modo contador.
~~~~
Se configura el oscilador interno a 1 Mhz por medio del registro OSCCON. 
~~~~C
    //Oscilador//
    OSCCON=0b01011000;          //1Mhz.
~~~~
Por ultimo se encuentra el bucle “while(1)”, que se va ejecutar de forma cíclica. La primera linea sirve para dar un valor inicial al Timer0, haciendo que tarde menos en desbordarse, ya que llegaría al máximo mucho mas rápido.El bit TMR0IF cambiara automáticamente a 1 cada vez que se desborde el Timer0, avisando así que se ha desbordado el Timer0. Como regla general hay que borrar de forma “manual” todos los Flag, en este caso si no hiciera el microcontrolador tomaría como que el Timer0 está continuamente desbordado.
~~~~C
     TMR0=250;           //Valor de inicio del Timer0.    
     TMR0IF=0;           //Se borra el flag desbordamiento del Timer0.
~~~~

El siguiente bucle, se trata de un bucle de espera, no contiene ninguna instrucción dentro del bucle, su función es dejar el programa dando vueltas en esa línea hasta que no se cumpla la sentencia. Como se ha borrado el flag TMR0IF anteriormente, no saldrá de dicho bucle hasta que de nuevo se desborde el Timer0. 
~~~~C
    while(TMR0IF==0);   //Se espera desbordamiento del Timer0.
~~~~
Cuando se desborda el Timer0, sale del bucle y pasa a la siguiente y ultima linea del código, esta hace que conmute entre encendido y apagado el Led conectado al pin RC2. Para hacer que conmute se realiza por medio del operador “^=”, que se trata de realizar una mascara XOR en el registro PORTC, haciendo que el bit RC2 cuando este a 0 cambie a 1 y al contrario. 
~~~~C
    RC2^=1;             //Conmutación del Pin RC2. 
~~~~
## Descargas
Circuito Simulado: [Timer0_Contador](https://github.com/Borxo/Programming-PIC-Microcontrollers-Tutorial/blob/master/Circuitos/Timer0_Contador.pdsprj)

Codigo: [Timer0_Contador.C](https://github.com/Borxo/Programming-PIC-Microcontrollers-Tutorial/blob/master/Codigos/Timer0_Contador.c)

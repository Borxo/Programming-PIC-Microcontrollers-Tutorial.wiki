## Configuración Del Oscilador
Para configurar el tipo de oscilador que se va a utilizar para el microcontrolador, tanto si es externo como interno, se debe especificar tanto en la palabra de configuración como se ha visto en apartados anteriores y en los registros SFR destinado al oscilador. 

### Palabra de Configuración 
Como se ha explicado anteriormente, se debe especificar al microcontrolador el tipo de oscilador y su velocidad y esto se realiza por medio de la palabra de configuración FOSC<2:0>, que se encuentra en las 1º palabras de configuración. 
![](https://github.com/Borxo/Programming-PIC-Microcontrollers-MiniTutoriales/blob/master/Imagenes/1_2_Palabra_Tabla.png)
#### Config FOSC<2:0>
**Selección del oscilador:** Sirve para decir al microcontrolador el tipo y la velocidad del oscilador que se va a utilizar. 
![](https://github.com/Borxo/Programming-PIC-Microcontrollers-MiniTutoriales/blob/master/Imagenes/FOSC_Tabla.png)

### Registros SFR del Módulo de oscilador. 
#### OSCCON 
Es el registro principal del módulo del oscilador, con él se configura el oscilador la frecuencia del oscilador interno, si se va a utilizar el PLL, o que oscilador se va utilizar. Estas dos últimas funciones están estrechamente relacionadas con la configuración en la palabra de configuración. 
![](https://github.com/Borxo/Programming-PIC-Microcontrollers-MiniTutoriales/blob/master/Imagenes/Registro_OSCON.png)

**SPLLEN (Bit de Habilitación del modulo PLL)**
* **1** -Habilitado el PLL.
* **0** -Deshabilitado el PLL.

**IRCF <3:0>  (Bit Selección de la frecuencia del oscilador interno)** 
![](https://github.com/Borxo/Programming-PIC-Microcontrollers-MiniTutoriales/blob/master/Imagenes/IRCF_Tabla.png)

**SCS<1:0> (Bit Selección de Reloj)**
![](https://github.com/Borxo/Programming-PIC-Microcontrollers-MiniTutoriales/blob/master/Imagenes/SCS_Tabla.png)

#### OSCSTAT 
Cuando se quiere realizar un cambio del oscilador, microchip recomienda ver el estado del oscilador. Esa acción se puede realizar por medio de este registro, el cual, todos sus bits son de lectura e indica el estado que se encuentra los osciladores internos del PIC. 
![](https://github.com/Borxo/Programming-PIC-Microcontrollers-MiniTutoriales/blob/master/Imagenes/Registro_OSCSTAT.png)

**T1OSCT  (Bit Estado de Timer1 como oscilador)**
* **1** -Timer1 como oscilador. **Activado.** 
* **0** -Timer1 como oscilador. **Desactivado.**

**PLLR (Bit Estado del Modulo PLL) **
* **1** -4XPLL **Activado.**
* **0** -4XPLL **Desactivado.** 

**OSTS (Bit Selección de oscilador al encender el microcontrolador)**
* **1** -Activa al encendido el Oscilador configurado en FOSC<2:0>.
* **0** -Activa al encendido el Oscilador Interno.

**HFIOFR (Bit Estado del oscilador interno de Alta Frecuencia)**
* **1** -Oscilador Interno de alta frecuencia. **Activo.**
* **0** -Oscilador Interno de alta frecuencia. **Desactivado.**

**HFIOFL (Bit de Bloqueo del oscilador interno de Alta Frecuencia)**
* **1** -Ajuste con un 2% al Oscilador Interno de alta frecuencia. **Activado.**
* **0** -Ajuste con un 2% al Oscilador Interno de alta frecuencia. **Desactivado.** 

**MFIOFR (Bit Estado del oscilador interno de Frecuencia Media)** 
* **1** -Oscilador Interno  de Frecuencia Media. **Activado.**
* **0** -Oscilador Interno de Frecuencia Media. **Desactivado.** 

**LFIOFR (Bit Estado del oscilador Interno de Frecuencia Baja)**
* **1** -Oscilador Interno  de Frecuencia Baja. **Activado.** 
* **0** -Oscilador Interno de Frecuencia Baja. **Desactivado.** 

**HFIOFS (Bit de Estabilidad del oscilador interno de Alta Frecuencia)**
* **1** -Ajuste de 0.5% al oscilador interno de Alta Frecuencia. **Activado.**
* **0** -Ajuste de 0.5% al oscilador interno de Alta Frecuencia. **Desactivado.** 

#### OSCTUNE 
EL registro OSCTUNE puede alterar la frecuencia de los osciladores internos HFINTOSC y MFINTOSC, entre +/- 0% a +/-12%, se realiza por medio de 6 Bits. 
![](https://github.com/Borxo/Programming-PIC-Microcontrollers-MiniTutoriales/blob/master/Imagenes/Registro_OSCTUNE.png)

**TUN<4:0>**

 **100000** = Frecuencia mínima (-12%)

 **011110** 

 *
 *
 *

 **000001**

 **000000** = Frecuencia del oscilador 

 **111111**

 *
 *
 *

 **011111** = Frecuencia Máxima (+12%)

## Configuración del Oscilador en XC8
Como se ha visto en apartados anteriores, al tratarse de un registro SFR, se puede programar de distintas formas: Binario, Hexadecimal o decimal. Siempre recordando que el programador debe optar por la opción donde el código quede mas legible y claro. 
~~~~C
//Configuración del Oscilador Interno 4Mhz (1us por ciclo de reloj)

//Palabra de configuración 
#pragma config FOSC = INTOSC   //Selecciona el Oscilador Interno. 

//Registros modulo Oscilador
OSCCON=0b01101000;  //Formato Binario.
OSCCON=0x68;        //Formato Hexadecimal.
OSCCON=104;         //Formato Decimal.
IRCF3=1;IRCF2=1;IRCF1=0;IRCF0=1; //Formato Nombrando los los bit's. 
~~~~
Cuando se programa en XC8 al comienzo del código hay que incluir a la frecuencia a la que va funcionar el microcontrolador, esto es obligatorio para que evitar errores cuando se ejecute el programa
~~~~C
#define _XTAL_FREQ 4000000 //Frecuencia de 4Mhz
~~~~














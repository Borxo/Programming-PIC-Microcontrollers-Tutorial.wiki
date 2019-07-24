## TIMER0
![](https://github.com/Borxo/Programming-PIC-Microcontrollers-MiniTutoriales/blob/master/Imagenes/Esquema%20Timer0_Mesa%20de%20trabajo%201.png)
Se trata del temporizador/contador, más sencillo que tienen los microcontroladores PIC. Su configuración es muy sencilla y fácil de usar, una de las ventajas que tiene este Timer0, es la variedad de utilidades que tienen. 
### Características Timer0 
Temporizador/contador de 8 bits (255).
* Prescaler de 8bit independiente (PIC16f1936), en algunos PIC es compartido con Watch Dog.
* Fuente de reloj interna o externa programable. 
* Selección de flanco de reloj externo programable. 
* Salta la interrupción por desbordamiento del Timer0. 
* Se puede usar como reloj del Timer1.

> Dependiendo de la gama del microcontrolador puede tener mas o menos utilidades. 
## Registro de Configuración
En el registro OPTION_REG se encuentran los bit’s necesarios para la configuración del Timer0. Donde se podrá configurar el tipo de flanco, el reloj que va utilizar, el prescaler..etc . Por medio del registro TMR0 de 8 bit, realizara la cuenta haciendo que ha cada ciclo de reloj se incremente el resultado de tal registro. 
### Registro Option_REG
![](https://github.com/Borxo/Programming-PIC-Microcontrollers-MiniTutoriales/blob/master/Imagenes/Registro_Option_Reg_Tabla.png)
**WPUEN (Bit Habilitación de las resistencias de Pull-Up del puerto B)**
* **1** -Deshabilitadas las resistencias Pull-Up.
* **0** -Habilitación de las resistencias de Pull-Up, según la configuración del registro WPUB. 

**INTEDG (Bit selección de flanco en la interrupción externa)**
* **1** -Interrupción por flaco de subida en el pin INT. 
* **0** -Interrupción por flanco de bajada en el pint INT. 

**TMR0CS (Bit Selección de reloj para Timer0)**
* **1** -Reloj externo conectado por el pin T0CKL. 
* **0** -Reloj de instrucciones (FOSC/4).

**TMR0SE(Bit Selección de flanco para T0CKL)**
* **1** -Flanco ascendente.
* **0** -Flanco descendente. 

**PSA (Bit Asignación del prescaler)**
* **1** -El prescaler no se asigna a Timer0.
* **0** -El Prescaler se le asigna al Timer0.

**PS<2:0> (Bits Selección del valor del prescaler)**
![](https://github.com/Borxo/Programming-PIC-Microcontrollers-MiniTutoriales/blob/master/Imagenes/Prescaler_Timer0_Tabla.png)


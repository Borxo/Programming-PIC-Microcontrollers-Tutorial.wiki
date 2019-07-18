## Oscilador 
Para que funcione el PIC debe estar conectado a un oscilador, que le marque la velocidad de trabajo que va a llevar, sin oscilador el PIC no va a funcionar nunca. 
En casi todos los PIC de gama media se puede conectar dos tipos de oscilador: 
* **Oscilador Externo:** Que se conectara a unos de los pines del PIC. 
* **Oscilador Interno:** Permitiendo dejar estos pines para el uso general o uno especial que se verá más adelante. 

### Oscilador Externo
Se encuentra fuera del microcontrador y se conecta a los pines OSC1 y OSC2 y pueden ser de tres tipos: 
#### Cristales de cuarzo (Los más usados)
![](https://github.com/Borxo/Programming-PIC-Microcontrollers-MiniTutoriales/blob/master/Imagenes/Cristal%20de%20cuarzo_Mesa%20de%20trabajo%201.png)
El más utilizado es el cristal de cuarzo ya que se consigue una señal de reloj buena, habitualmente tiene una limitación de 20 Mhz, en el caso del PIC15F1936 se podrán conectar hasta un cristal de 32Mhz. Su forma de conexión es muy simple ya que se puede conectar directamente a los pines OSC1 y OSC2, sin más conexiones. 
![](https://github.com/Borxo/Programming-PIC-Microcontrollers-MiniTutoriales/blob/master/Imagenes/oscilador_Esquema_Cuarzo_Mesa%20de%20trabajo%201.png)
Aunque microchip si recomienda el colocar dos condensadores en los externos del cristal de cuarzo para eliminar el ruido que pueda aparecer.
![](https://github.com/Borxo/Programming-PIC-Microcontrollers-MiniTutoriales/blob/master/Imagenes/Condensadores_Reloj_Cuarzo_tablas.png)
#### Circuito RC
Una opción muy barata y de baja calidad es la utilización de estos circuitos que se componen de una resistencia y un condesado. Este circuito solo se conecta al pin OSC1 dejando libre el pin OSC2 para utilizar como propósito general o como una salida de reloj de trabajo. 
![](https://github.com/Borxo/Programming-PIC-Microcontrollers-MiniTutoriales/blob/master/Imagenes/oscilador_Esquema_RC_Mesa%20de%20trabajo%201.png)
#### Entrada de Reloj Externa
Se basa en introducir una señal de reloj generada por un generador de funciones o cualquier otro aparato por el pin OSC1 y permitiendo dejar libre el pin OSC2 como en el caso de circuito resonante. 
![](https://github.com/Borxo/Programming-PIC-Microcontrollers-MiniTutoriales/blob/master/Imagenes/oscilador_Esquema_Reloj_Externo_Mesa%20de%20trabajo%201.png)

### Oscilador Interno
Los PIC cuentan suele contar con dos osciladores HFINTOSC y el LFINTOSC. 
HFINTOSC, se trata de un oscilador de alta frecuencia y esta calibrado de fábrica, dependiendo del PIC utilizado tiene unos límites tanto máximos como mínimos. 
LFINTOSC, es otro oscilador, pero de baja frecuencia y este no está calibrado de fábrica, por lo que debe ser ajustado en muchos casos por el usuario a través del registro de la configuración del oscilador, que es explicaran más adelante. 

En los PIC más avanzados y como es el caso del PIC16F1936, cuenta con un oscilador interno más, denominado MFINTOSC, que se trata de una oscilador para frecuencias medias y viene ajustado de fábrica. Lo que permite trabajar a frecuencias relativamente bajas de una manera sencilla.

![](https://github.com/Borxo/Programming-PIC-Microcontrollers-MiniTutoriales/blob/master/Imagenes/Esquema%20oscilador_Interno_Mesa%20de%20trabajo%201_Mesa%20de%20trabajo%201.png)

### Reloj de Instrucciones
El reloj de instrucciones no funciona a la velocidad elegida en el oscilador, siendo indiferente si es el oscilador es interno o externo. Este se genera dividiendo la frecuencia del oscilador entre 4. Es decir, si se escoge un oscilador 4MHz el reloj interno trabajará a **4Mhz/4= 1MHz,** por lo que cada ciclo de instrucción será 1 us. 











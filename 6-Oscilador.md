## Oscilador 
Para que funcione el PIC debe estar conectado a un oscilador, que le marque la velocidad de trabajo que va a llevar, sin oscilador el PIC no va a funcionar nunca. 
En casi todos los PIC de gama media se puede conectar dos tipos de oscilador: 
* **Oscilador Externo:** Que se conectara a unos de los pines del PIC. 
* **Oscilador Interno:** Permitiendo dejar estos pines para el uso general o uno especial que se verá más adelante. 

### Oscilador Externo
Se encuentra fuera del microcontrador y se conecta a los pines OSC1 y OSC2 y pueden ser de tres tipos: 
* **Cristales de cuarzo (Los más usados)**
![](https://github.com/Borxo/Programming-PIC-Microcontrollers-MiniTutoriales/blob/master/Imagenes/Cristal%20de%20cuarzo_Mesa%20de%20trabajo%201.png)
El más utilizado es el cristal de cuarzo ya que se consigue una señal de reloj buena, habitualmente tiene una limitación de 20 Mhz, en el caso del PIC15F1936 se podrán conectar hasta un cristal de 32Mhz. Su forma de conexión es muy simple ya que se puede conectar directamente a los pines OSC1 y OSC2, sin más conexiones, aunque microchip si recomienda el colocar dos condensadores en los externos del cristal de cuarzo para eliminar el ruido que pueda aparecer. 
![](https://github.com/Borxo/Programming-PIC-Microcontrollers-MiniTutoriales/blob/master/Imagenes/Prueba_2_Mesa%20de%20trabajo%201.png)


## Introducción 
Los microcontroladores PIC desarrollados por la empresa Microchip Technology, su nombre completo es PIC (Peripheral Interface Controller). En 1975 la compañía General Instruments, como se llamaba anteriormente la empresa Microchip, creo su primer controlador PIC1650, pero tendrían que pasar 10 años desde ese primer PIC para la creación del primer PIC como tal los conocemos en la actualidad. 
![](https://github.com/Borxo/Programming-PIC-Microcontrollers-MiniTutoriales/blob/master/Imagenes/Microchip%20logo_Mesa%20de%20trabajo%201.png) 

## Familias 
Existen distintas subfamilias de los microcontroladores PIC los cuales dependen de la palabra de programa que tengan se pueden diferenciar en gama Baja, Media y Alta, siendo 12 bits, 14 bits y 16 bits receptivamente. 

![](https://github.com/Borxo/Programming-PIC-Microcontrollers-MiniTutoriales/blob/master/Imagenes/tabla.jpg)

Como se puede observar en la anterior tabla dependiendo de la gama que se quiera utilizar contara con más o menos memoria, periféricos, pines o mucha más rapidez en los ciclos de trabajo. Para empezar a trabajar con PIC es recomendable utilizar los PIC de gama Media, ya que los de gama superior son mucho mas complejos y los de gama Inferior se quedan cortos tanto en memoria como en periféricos a programar. 

## Arquitectura de los PIC 
Los microcontroladores PIC cuentan con un Procesador con arquitectura  RISC y una memoria con  Arquitectura Harvard. 
### Arquitectura RISC 
La arquitectura RISC (Reduced Instruction Set Computer), su característica fundamental es que las instrucciones que se van a ejecutar tienen un tamaño fijo y que solo las instrucciones de carga y almacenamiento acceden a la memoria de datos, haciendo que la velocidad de ejecución de estas sea mucho más rápidas que otros modelos. 
#### Características principales 
* Pocas instrucciones (en el caso de los PIC, 35 instrucciones de tamaño fijo). 
* Instrucciones sencillas. 
* Las instrucciones se ejecutan en un ciclo de trabajo (Salvo la de salto que se ejecutan en dos).
* Incrementa el tamaño de los registros 
* Implementa paralelismo de las instrucciones (Pipeline) 
### Arquitectura Harvard 
La Arquitectura Harvard de una manera muy resumida, se trata de separar en dos buses, el bus de memoria y el bus de instrucciones permitiendo la CPU acceder a los dos buses al mismo tiempo permitiendo una mayor velocidad de procesamiento. Se utiliza con procesadores con una arquitectura RISC. 

![](https://github.com/Borxo/Programming-PIC-Microcontrollers-MiniTutoriales/blob/master/Imagenes/Harvard_Mesa%20de%20trabajo%201_Mesa%20de%20trabajo%201.png) 
## Instrucciones 
En principio en estos Mini Tutoriales no se va a tocar el tema de la programación en ensamblador, aunque en un futuro quien sabe. 
Pero si es interesante conocer como se ejecutan las instrucciones dentro del microcontrolador, como se ha comentado anteriormente todas las instrucciones se ejecutan en un ciclo de trabajo, exceptuando las de salto que lo hacen en dos. Cuando se configura un registro o se guarda un valor en un lugar de memoria, todas esas instrucciones duran un ciclo de trabajo, mientras las “instrucciones de Control de sistemas” pueden consumir dos ciclos de trabajo. 
Mas adelante se explicará como el tiempo que puede durar cada instrucción, pero de forma orientativa ya que por ahora no se va a tocar nada de código ensamblador en estos Mini tutoriales.





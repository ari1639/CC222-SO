# Introduccion
Un sistema operativo es un programa que administra el hardware de una computadora.
Actua como intermediario entre el usuario y hardware. Para entender la funcion de un SO
debemos comprender como funciona la **CPU, memory, I/O devices**. Una funcion importante
de un so es asignar esos recursos a los programas.

## Que hace un sistema operativo
Un sistema de computadora puede ser dividido en: hardware,SO, programas, usuarios.
No ejecuta funciones utiles por si mismo, proporciona un entorno dentro del cual otros 
programas hacen trabajo util.
### User view
Desde el punto de vista del usuario el SO debe maximizar el rendimiento del trabajo que
el usuario esta ejecutando. Debe estar designed para facilidad de uso.

### System view
Desde este punto de vista podemos ver al SO como un **asignador de recursos**.
El SO tiene muchos recursos que necesitan resolver problemas, CPU time, memory space,
I/O devices and so on. The SO acts as the manager of them.

El sistema operativo debe decidir como atender de manera eficiente y justa las peticiones
de numerosas solicitud de recursos.

### Definiendo un SO
No hay una definicion adecauada pa un SO, ellos existen para brindar una solucion a la
creacion de un sistema informatico **usable**. La meta fundamental de un sistema informatico
es ejectuar programas y hacer soluciones faciles. Una definicion un poco mas comun y que 
normalmente usamos es que el SO es el unico programa que se ejecuta todo el tiempo en la 
computadora, usualmente llamado **kernel**. Junto con el kernel existen dos tipos de
programas: **programas del sistema** que no necesariamente estan asociados con el kernel
y **programas de aplicaciones** que incluyen todos los programas no asociados al SO.

## Organizacion de Computadora-Systema
Sistemas de computadoras modernas constan de uno o mas CPUS, ademas de un numero
de controladores de dispositivos conectados entre si. Los controladores de dispositivos
son responsables de mover la informacion entre los perifericos que controla.
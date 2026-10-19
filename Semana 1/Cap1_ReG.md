# A. Mapa conceptual inicial

- **Finalidad del capitulo**: Establecer las bases sobre que es un SO, como se
organiza el hardware de un ordenador, como interactua el SO con el hardware
mediante mecanismos de bajo nivel (interrupciones, modos de ejecucion) y
que entornos de computacion modernos existen.

- **Problemas** que intenta resolver:
    1) Complejidad de gestionar directamente el hardware por aprte del usuario o de las aplicaciones.
    2) La necesidad de proporcionar un entorno seguro, eficiente y conveniente para la
    ejecucion concurrente de multiples programas sin que interfeiran entre si.

- **Conceptos fundamentales**: Kernel,hardware, interrupciones, modos duales, multiprogramacion,
multitarea, estructuras de datos de kernel y entornos informaticos.

- **Dependencias entre conceptos**: Las interrupciones permiten el hardware comunicarse con el
kernel; el paso de modo usuario a modod nucleo protege los recrusos medainte instrucciones
privilegiadas; la multiprogramacion maximiza el uso de la CPU manteniendo varios procesos
en memoria.


# B. Resumen teorico

+ Resumen del capitulo 1 del libro mencionado.

    ## 1.1 What Operating Systems Do

    - **Definicion formal** : Un SO es un software que gestiona el hardware del equipo,
    sirve de base para los programas de aplicacion y actua como intermediario entre 
    el usuario y el hardware.

    - **Componentes de un sistema informatico**:

        + Hardware (CPU, memoria, dispositivos de E/S)
        + SO
        + Programas de aplicacion
        + Usuarios

    + **Definicion ampliada del SO**: Incluye el kernel, frameworks de middleware que
    facilitan el desarrollo de aplciaciones programadas del sistema que ayudan a gestionarlo

    ## 1.2 Computer-Sustem Organization

    + ### 1.2.1 Interrupts:

        + Funcionamiento: El hardware puede activar una interrupcion enviando una señal a
        la CPU (a traves del bus del sistema). Cuando la CPI recibe una interrupcion,
        suspende lo que esta haciendo, transfiere la ejecucion a una direccion fija 
        (donde reside la **rutina de servicio de interrupcion**).
        + Vector de interrupciones: Tabla de direcciones de rutinas de servicio indexada
        por numeros de interrupcion.
        + Caputra de interrupciones: La CPU guarda el estado actual (registros, contador
        de programa) antes de asaltar el manejador y lo restaura al finalizar mediante
        retorno de interrupcion.
    
    + ### 1.2.2 Storage Structure:

        + Memoria principal(Main memory): Unica gran area de almacenamiento directo accesible por la CPU. Es volatil (pierde su contenido al apagarse). Esta basada en tecnologias de semiconductores (RAM).
        + Almacenamiento no volatil (secondary/Nonvolatile Storage): Extension de la
        memoria principal capaz de retener datos permanentemente (discos duros hdd,
        unidades de estado solido HDD).
        + Jerarquia de almacenamiento: Organizada por velocidad, costo y volatilidad. Desde
        la cuspide (registros de CPU, cache L1/L2/L3, memoria principal) hasta la base 
        (almacenamiento secundario y terciario). A mayor nivel, mayor velocidad y costo por
        bit, a menor nivel, mayor capacidad y menor costo por bit.

    + ### 1.2.3 I/O Structure:

        + Los controladores de dispositivo (device controllers) conectan cada dipositivo
        E/S con el bus comun. Cada controlador tiene un conjunto de registros locales.
        + Acceso directo a la memoria (Direct Memory Access-DMA): Utilizado para
        dispositivos de alta velocidad (como discos o tarjetas de red). El controlador DMA
        **transfiere bloques de datos** directamente entre el bufer del dispositivo y la memoria
        principal sin la intervencion de la CPU, generando una unica interrupcion al
        finalizar el bloque completo.

    ## 1.3 Computer-System Architecture

    + **Sistemas de un solo procesador**: Una sola CPU principal que ejecuta instrucciones
    de proposito general.
    + **Sistemas multiprocesador**: 
        + Hoy en dia predominan los istemas multinucleo, donde multiples nucleos de calculo
        residen en un mismo chip de silicio.
        + Ventajas: Mayor rendimiento, economia de escala y mayor fiabilidad.
        + Procesamiento simetrico: Cada procesador (o nucleo) ejecuta una copia identica
        del SO, y todos comparten la misma memoria y dispositivos de E/S mediante el bus.
        + Procesamiento asimetrico: A cada procesador se le asigna una tarea especifica;
        un procesador maestro contorla el sistema y asigna trabajos a los esclavos.
    
    ## 1.4 Multiprogramming and Multitasking

    + Multiprogramacion (Multiprogramming):
        + Objetivo: Mantener multiples trabajos en memoria al mismo tiempo para que la CPU
        nunca este inactiva. Cuando un trabajo debe esperar por una E/S, el SO cambia la CPU
        a otro trabajo.
    + Multitarea (Multitasking/Time sharing):
        + Extension logica de la multiprogramcion. La CPU alterna rapidamente entre procesos
        (CPU scheduling), brindando al usuario un tiempo de respuesta interactivo optimo,
        dando la ilusion de que multiples programas se ejecutan simultaneamente.

    ## 1.5 Dual-Mode and Multimode Operation

    + Necesidad: Proteger al sistema operativo a los demas usuarios de programas maliciosos
    o erroneos.
    + **User mode vs Kernel mode**:
        + Gestionado por un bit de modo en el hardware de la CPU (0 = kernel, 1=usuario)
        + Instrucciones privilegiadas: Solo pueden ejecutarse en modo kernel (ej, 
        desactivar interrupciones, operaciones de E/S directas, gestion de temporizadores.
        cambio de modo de ejecucion). Si un programa en modo usuario intenta ejecutar una
        instruccion privilegiada, el hardware la intercepta y genera una excepcion al SO.

    + Transicion de modo: Ocurre mediante llamadas al sistema, interrupciones de hardware o
    excepciones de software. Al invocar una llamda al sistema, se pasa de modo usuario 
    a modo kernel de forma controlada.

    ## Temas complementarios del capitulo

    + Gestion de procesos y memoria: El SO, crea destruye, suspende y reanuda procesos,
    ademas de asignar memoria directamente.
    + Estructuras de datos del kernel: Uso de listas enlazadas, colas (FIFO para colas 
    de listos), pilas, arboles y tablas hash o mapas para gestionar recursos y estados
    de procesos.

# C Algoritmos, Procedimientos y Mecanismos

+ **Mecanismo de transicion de modo usuario a modo kernel**
    1) Problema que resuelve: Evitar que aplicaciones de usuario corrompan el espacio
    de memoria del sistema o ejecuten instrucciones de hardware sin autorizacion.
    2) Entradas/Estado inicial: La CPU ejecuta codigo de usuario con el mode bit
    activado en 1 (modo usuario). El programa requiere un servicio del sistema (ej 
    leer un archivo del disco).
    3) Pasos sencuenciales:
        + El programa de usuario ejecuta una instruccion especial de interrupcion 
        software (a menudo llamada trap).
        + El hardware de la CPU cambia el mode bit de 1 a 0 (transicion a modo kernel)
        y guarda el contador de programa actual.
        + La CPU salta a una direccion fija en memoria administrada por el kernel
        (tabla de vectores de llamadas al sistema).
        + El Kernel examina el identificador de la llamada para determinar que servicio
        solicita.
        + El kernel ejecuta el codigo autorizado de la rutina de servicio.
        + El kernel restablece los registros necesarios, cambia el mode bit de vuelta a 1 y
        ejecuta una instruccion de retorno de llamada.
    4) Ventajas: Seguridad robusta, aislamiento de fallos y control centralizado del 
    hardware.
    5) Desventajas/sobrecarga: Cada cambio de modo implica guardar/restaurar contextos y 
    cambios en los registros de la CPU, lo que genera penalizaciones de rendimiento
    si se abusa de llamadas al sistema.
    
# E. Ejemplos

+ **Trazado temporal: Ciclo d euna interrupcion de E/S por hardware

+ Escenario: Un disco duro termina de leer un bloque de datos solicitado por un proceso.
1) La CPU esta ejecutando instrucciones en el proceso de usuario A
2) El controlador del disco finaliza la transferencia de datos al bufer de memoria y envia
una señal electrica de interrupcion a traves del bus de hardware.
3) La CPU completa la instrucion actual en curso, detecta la señal de interrupcion al examinar
la lina de interrupcion al final del ciclo de instruccion.
4) La CPU guarda el estado de los registros y el contador de programa del proceso A en la pila
del kernel, cambia el mode bit a 0 (modo kernel) y ocnsulta el vector de interrupciones.
5) Se ejecuta la **Rutina de servicio de interrupcion (ISR)** del disco. El kernel procesa
los datos y marca al proceso A como listo.
6) La ISR emite la instruccion de retorno de interrupcion. EL hardware restaura el contexto 
del proceso A (o realiza un cambio de contexto) y restablace el mode bit a 1. 


# F. Preguntas 
1) ¿Cual es la diferencia fundamental entre el almacenamiento volatil y no volatil en la
jerarquia de memoria?
2) Explique que sucede a nivel de hardware y software cuando un proceso de usuario intenta
ejecutar una instruccion privilegiada.
3) ¿Que funcion cumple el DMA y por que mejora el rendimiento frente a la E/S controlada
por interrupciones simples de CPU?
4) ¿Porque es necesario el ceontpo de "modo dual" en los sitemas operativos modernos?
5) ¿Que componente del sistema informatico s edefine como el unico gran almacenamiento de la
CPU que puede acceder de forma directa y rapida?
6) Explique brevemente la diferencia entre un sistema de procesamiento simetrico y un 
sistema asimetrico.
7) Si un programa de usuario en ejecucion requiere escribir datos en un archivo de 
almacenamiento secundario, ¿porque debe transicionar obligatoriamente a modo kernel?
8) Describa la secuencia cronologica exacta que sigue la CPU desde que un dispositivo de E/S
activa una interrupcion de hardware hasta que la rutina de servicio correspondiente comienza
a ejecutarse.
9) Verdadero o Falso: "Una interrupcion de software generada por una instruccion de trampa
se ejecuta siempre en modo usuario para garantizar la seguidad del sistema".

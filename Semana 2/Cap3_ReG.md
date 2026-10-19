# A. Mapa conceptual inicial
+ Finalidad del capitulo: Estudiar en profundida la abstraccion del proceso, como el kernel los administra
medainte estructuras de control, como cambian de estado y como interactuan o se comunican.
+ Problemas que intanta resolver: El control concurrente de multiples tareas, la asignacion dinamica de
recursos de CPU y memoria, y la seguridad en la creacion y destruccion de procesos.
+ Conceptos fundamentales: PCB, colas de planificacion, cambio de contexto, llamadas al sistema de proceso
, y mecanismos de comunicacion entre procesos.
+ Dependencias entre procesos: Un proceso padre crea procesos hijos, generando una jerarquia en forma de
arbol, los procesos pueden ejecutarse de forma independiente o cooperativa mediante IPC.

# B. Resumen teorico

+ Resumen del capitulo 3.

    ## 3.1 Process Concept

    + Un proceso es un programa en ejecucion cuya representacion incluye:
        + Codigo de la instruccion.
        + Actividad actual representada por el contador de programa y registros de la CPU.
        + La pila (stack) de ejecucion con datos temporales.
        + La seccion de datos (Data) con variables globales.
        + El monto (Heap) con memoria asignada dinamicamente.

    ## 3.2 Process Scheduling
    El objetivo de la multiprogramacion es mantener la CPU ocupada en todo momento. Para elloe el SO
    gestiona diversas colas de planificacion:

    1) Cola de procesados listos (Ready Queue): Procesos que esxtan en memoria principal listos y 
    esperando a ser aisgnados a un nucleo de CPU.
    2) Colas de espera (Wait Queue): Procesos que esperan la ocurrenciad de un evento especifico.
    + El planificador (Scheduler):
        + Long-term scheduler (Planificador de trabajos o de admision): Selecciona que procesos se
        traen desde almacenamiento secundario hacia la memoria principal. Controla el grado de
        multiprogramacion.
        + Short-term scheduler (Planificador de CPU): Selecciona que proceso en la cola de listos debe
        ejecutarse a continuacion en la CPU (se ejecutar muy frecuentemente por lo que debe ser
        extremadamente rapido).
        + Medium-term scheduler: Introduce la tecnica de intercambio (swapping), sacando temporalmente
        procesos de la memoria principal al disco para liberar espacio y reducir el grado de
        multiprogramacion.

    ## 3.3 Operations on Processes
    + Creacion de procesos: Un proceso padre puede crear procesos hijos mediante llamadas al sistema
    (ej. fork() en sistemas UNIX). El hijo puede duplicar los recursos del padre o recibir un 
    subconjunto de ellos.
    + Terminacion de procesos: Un proceso que termina cuando ejecuta su ultima sentencia y solicita al
    sistema operativo su cierre mediante exit().
        + Proceso Zombi (Zombie process): Un proceso que ha terminado, pero cuya entrada en la tabal de 
        procesos aun existe porque el padre no ha invocado exit().
        + Proceso Huerfano ( Orphan process): Un proceso cuyo padre termino sin invocar wait(). siendo
        adoptado habitualmente por el porceso raiz del sistema (init o systemd).

    ## 3.4 Interprocess Comunication (IPC)

    Dado que los procesos independientes no pueden afectar a otros, los procesos cooperantes requieren
    mecanismo de comunicacion:

    1) Memoria compartida (Shared Memory): Se establace una region de memoria compartida entre los
    procesos. La velocidad de comunicacion es alta, peor requiere mecanismos de sincronizacion 
    explicitos (como **semaforos** o mutex) para evitar condiciones de carrera.
    2) Paso de mensajes (Message passing): La comunicacion se realiza mediante un intercambio de 
    mensajes gestionado por el kernel. Es util para sistemas distribuidos y evita conflictos directos
    de memoria, aunque introduce mayor sobrecarga por las llamadas al sistema.

# C. Algirtmos (El Bloque de control de procesos)
+ Estructura del PCB (Process Control Block): Tambien conocido como bloque de tareas, es una estructura
de datos de kernel que contiene toda informacion asociada a un proceso especifico.
1) Estado del proceso (nuevo,listo en ejecucion, en espera,terminado).
2) Contador de programa (PC): Direccion de la siguiente instruccion a ejecutar para este proceso.
3) Registros de la CPU: Acumuladores, registros indice, punteros de pila y registros de condicion.
4) Informacion de planificacion de CPU: Prioridad, punteros a colas de programacion y parametros.
5) Informacion de gestion de memoria: Tablas de paginas, limties de segmentos.
6) Informacion de contbailidad: Cantidad de CPU y tiempo real utilziado, limties de timepo.
7) Informacion de estado de E/S: Lista de dispositivos de E/S asignados al proceso, archivos abiertos.

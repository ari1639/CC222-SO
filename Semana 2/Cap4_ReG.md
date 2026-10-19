# A. Mapa conceptual
+ Finalidad del capitulo: Estudiar la abstraccion del hilo de ejecucion (thread) como unidad basica de 
utilizacion de la CPU, explorar la programacion concurrente y paralela en arquitecturas multinucleo, y
comprender los modelos de hilso, bibliotecas y soporte a nivel de kernel.
+ Problemas que intenta resolver:
    + Alta sobrecarga (overhead) de tiempo y memoria que implica crear y conmutar procesos tradicionales
    completos.
    + La incapacidad de un proceso monohilo para aprovechar el paralelismo real en arquitecturas modernas
    de multiple snucleos de CPU.
    + Complejidad de comparir datos e informacion entre fulos de ejecucion dentro del mismo espacio
    de direcciones.

+ Conceptos fundamentales: Hilo de control (thread), proceso multihilo, concurrencia vs paralelismo,
paralelismo de datos vs paralelismo de tareas, modelos de hilos, bibliotecas de hilos y llamadas al
kernel en linux.
+ Dependencias entre conceptos: Un proceso aloja uno o mas hilos; los hilos comparte condigo, datos y
archivos abiertos, pero mantienen sus propios registros, contador de programa y pila; la relacion entre
hilos de usuario e hilos de kernel determina como se planifican en las CPU fisicas.

# B. Resumen

+ Resumen cap 4

    ## 4.1 Overview
    + Definicion formal de hilo (thread): Unidad basica de utilizacion de la CPU. Comprende:
        + Identificador de hilo (Thread ID).
        + Contador de programa.
        + Conjunto de registros de la CPU.
        + Pila de ejecucion.
    + Recursos compartidos: Un hilo comparte con los demas hilos que pertenecen al mismo proceso:
        + La seccion de codigo (code section).
        + La seccion de datos (data section).
        + Los recursos del sistema operativo (archivos abiertos y señales).
    + Diferencia estructural: Un proceso tradicional (single-thread) posee un unico hilo de control,
    mientras que un proceso multihilo (multithread) posee multiples contadores de programa, conjunto de
    registros y pilas independietnes dentro de un espacio de memoria comun.

        ### Beneficios multihilo
    
        1) Capacidad de respuesta (Responsiveness): Permite que una aplicacion continue ejecutandose incluso
        si parte de ella esta bloqueada o realizando una operacion de E/S prolongada (ej. un navegador web
        que carga una imagen mientras permite la interaccion en la interfaz).
        2) Comparticion de recursos: A diferencia de los procesos que requieren memoria compartida o paso
        de mensajes (IPC) configurados explicitamente, los hilos comparten por defecto la memoria y
        los recursos del proceso al que pertenecen.
        3) Economia: Crear un hilo y realiza un cambio de contexto entre hilos es mucho mas economico
        que en tiempo y memoria que crear un proceso y conmutar entre procesos.
        4) Escalabilidad: Los beneficios aumentan exponencialmente en arquitecturas multiprocesador, donde
        multiples hilos pueden ejecutarse en paralelo real en diferentes nucleos de procesamiento.

    ## 4.2 Multicore Programming

    + Concurrencia vs Paralelismo:
        + COncurrencia: Existencia de mas de una tarea haciendo progresos. En una CPU con un solo
        nucleo, la concurrencia se lgora entrelazando la ejecucion de los hilos en el timepo.
        + Paralelismo: Ejecucion fisica simultanea de mas de una tarea al mismo tiempo. Requiere hardware multinucleo o multiprocesador.
    + Tipos de paralelismo:
        1) Paralelismo de datos: Distribuye subconjuntos de los mismos datos entre multiples nucleos de 
        computo y ejecuta la misma operacion en cada uno.
        2) Paralelismo de tareas: Distribuye diferentes tareas entre multiples nucleos; cada hilo ejecuta
        una funcion unica sobre datos iguales o distintos.

    ## 4.3 Multithreading Models

    + Los hilos pueden existir a nivel usuario o a nivel de kernel. Existen tres modelos de mapeo entre
    ambos:

        ### 4.3.1 Many-to-One Model
        + Muchos a uno:
            + Funcionamiento: Mapea multiples hilos a nivel de usuario a un solo hilo de kernel.
            + Ventajas: La gestion de hilos la realiza la biblioteca de espacio de usuario, por lo que
            es extremadamente rapida y eficiente.
            + Desventajas: Si un hilo realiza una llamada al sistema bloqueante, todo el proceso se 
            bloquea. No se logra el paralelismo real en sistemas multinucleo porque el kernel solo puede
            planificar un hilo a la vez.

        ### 4.3.2 One-to-One Model
        + Uno a uno:
            + Funcionamiento: Mapea cada hilo de usuario directamente a su propio hilo de kernel.
            + Ventajas: Proporciona mayor concurrencua. Si un hilo se bloquea, otro hilo puede continuar
            su ejecucion. Permite la ejecucion en paralelo en sistemas multiprocesador.
            + Desventajas: Crear un hilo de usuario requiere crear su correspondiente hilo de kernel, lo
            que puede sibrecargar el rendimiento del sistema si se crean demasiados hilos.
            + Adopcion: Usado por linux y windows.
        ### 4.3.3 Many-to-Many Model
        + Muchos a muchos:
            + Funcionamiento: Multiplexa muchos hilos de nivel de usuario a un numero menor o igual 
            de hilos de nivel de kernel.
            + Ventajas: Combina eficiencia de crear tantos hilos de usuario como sean necesarios con el
            soporte de paralelismo real y resistencia a llamadas bloqueantes.
            + Modelo de dos niveles: Variante que permite que un hilo de usuario especifico este enlazado
            permanentemente a un hilo de kernel determinado.
            + Estado actual: Complejo de implementar. Con el aumento de nucleos fisicos en hardware
            moderno, limitar hilos de kernel a perdido importancia, por lo que la mayoria de SO 
            utilizan el modelo Uno a uno.
    
    ## 4.4 Implicaciones del kernel e hilos en Linux
    + Pthreads, Windows y Java Threads: Bibliotecas de programacion que proporcionan APIs para la
    creacion y sincronizacion de hilos.
    + Hilos de kernel en Linux:
        + Linux no distingue explicitamente entre procesos e hilos; utiliza el termino unificado
        de tarea (task).
        + La llamada al sistema fork() duplica una tarea sin compartir recursos.
        + La llamada al sistema clone() permite crear una tarea especificando un conjunto de banderas
        que dictan exactamente que recursos se comparte con la tarea padre.
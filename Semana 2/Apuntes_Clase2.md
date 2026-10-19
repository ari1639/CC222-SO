# Procesos
+ Vocabulario:
    + Memoria principal (MP), RAM: son sinonimos.
    + SO, sistema: son sinonimos.
    + Procesador (CPU).
    + Proceso: Programa en ejecucion alojado memoria.
    + Bus: Cable (fisico) que conecta componentes de hardware, tiene n hilos paralelos por los
    cuales fluyen n bits simultaneos.
    + Palabra: Capacidad minima de transmision simultanea de informacion por los buses = n bits.
    Aloja una instruccion de proceso.

    > **Conversion de una instruccion de programa en instrucciones de proceso**: Una instruccion
    de programa se convierte en una o mas instrucciones de proeso. ejemplo: 1 instruccion
    compleja de programa -> 5 instrucciones de proceso, cada una de una palabra.

    + DMA: Memoria auxiliar a la RAM de gran capacidad, tiene inteligencia y se ubica: 
    CPU <-> DMA <-> RAM, DMA <-> Devices

    ***Un proceso se puede dividir en 1 o mas subprocesos llamados hilos, hebras o threads***.

    ## Concepto de proceso

    + Un **programa fuente** es una **coleccion de instrucciones** para ejecutar una tarea, se guarda
    en una carpeta con un nombre.
    + Un **programa ejecutable**  es el **resultado de compilar un programa fuente y ensamblarlo**.
    + Un **proceso** es una abstraccion que hace referencia a cada caso de ejecucion de un
    programa ejecutable.
    + Concurrencia: Su ejecucion parece simultanea pero, en realidad, la CPU salta de uno a otro
    es lo que llamamos SO multiproceso.
    + Multitarea: caso particular de concurrencia, en el que se establece criterio para 
    intercambiar la ejecucion de los procesos.

    ## Tipos de proceso

    Podemos clasificarlos en funcion de distintos criterios.

    + Segun su diseño:
        + Reutilizables: se cargan en memoria cada vez que se usan.
        + Reentrantes: se carga una sola copia del codigo en memoria.
    + Segun su acceso a CPU y recursos:
        + Apropiativos: Acceden a los recursos y solo los abandonan de forma voluntaria.
        + No apropiativos: Permiten a otros procesos apropiarse de los recursos que ahora poseen.
    + Segun su permanencia en memoria:
        + Residenes: Tienen que permanecer en memoria durante toda su evolucion.
        + Intercambiables: Es lo mas normal. El SO puede decidir llevarlos a disco a lo largo
        de su evolucion.
    + Segun su nivel de privilegio:
        + Privilegiados: Se ejecutan en modo supervisor.
        + No privilegiados: Se ejecutan en modo usuario.A
    + Segun su propietario:
        + Procesos de usuario: Son los diseñados por los usuarios.
        + Procesos del sistema: Son los que forman parte del SO.

    ## Estructura de datos

    ¿Que necesita el SO para gestionar los procesos?

    + Cargar codigo en memoria.
    + El mismo programa puede dar lugar a varios procesos. Necesutara identificarlos: descriptor
    de proceso.
    + Si no esta siendo ejecutado, necesitara guardar informacion de ejecucion: registros pila,
    recursos que esta usando, etc.

    > **Cola**: entra al final, salida el inicio.
    >
    > **Pila**: entrada al inicio, salida el inicio.
    >
    >**Heap**: entrada/salida aleatoria.
    >
    >**Lista**: entrada al final, salida aleatoria.
    >
    >**Registro**: Informacion de una instruccion a ejecutarse en el CPU.

    + Se requiere saber los procesos en cola y su estado.

    ### Bloque de Contorl del Sistema (BCS)

    Un primer grupo de datos es general para todos los procesos.

    + Definicion (BCS): COnjunto de estructuras de datos que usa el SO para gestionar la
    ejecucion de los procesos.

    El BCS incluye:

    + Lista de descriptores de procesos.
    + Puntero a descriptor de proceso que esta usando la CPU.
    + Punteros a colas de procesos que se encuentran en distintos estados.
    + Punteros a cola de descriptores de recursos.
    + Identificadores de las rutinas para tratar interrupciones hardware o software y errores.

    **Las interrupciones permiten al SO tomar el control del CPU**

    ### Bloque de COntrol de Proceso

    Ademas, el SO gestiona una tabla de procesos donde guarda la informacion de cada uno. Cada
    entrada de esta tabla se llama BCP, son los datos particulares de cada procesos que usa
    el SO para gestionarlo.

    EL BCP incluye:
    + Identificacion:
        + id del proceso
        + id del proceso padre
        + id del usuario y grupo de propietario
    + Planificacion:
        + Estado del proceso
        + Si estado=bloqueado, el evento por el que espera el proceso.
        + Prioridad del proceso
        + Contadores, colas...
    + Punteros a segmentos de memoria asignados:
        + Segmentos de datos
        + Segmentos de codigo
        + Segmentos de pila
    + Recursos asignados:
        + Archivos abiertos
        + Puertos de comunicacion asignados
    + Punteros para organizar los procesos en colas
    + Informacion para comunicacion entre procesos.

    ### Mapa de memoria de un proceso

    >               Codigo

    >                Datos con valor inicial

    >               Datos sin valor inicial

    >                Archivos proyectados

    >               Pila

    >               Heap

    
    ## Vida de un proceso

    + Estados de un proceso
        + Listo: preparado.
        + Corriendo: en ejecucion.
        + Bloqueado: esperando una E/S.
        + Swap: disco o memoria rapida.
        + Swap out: Eliminar el BCP de un proceso en RAM y enviarlo al SWAP.
        + Swap in: Traer el proceso desde area SWAP.

    Transiciones de estado.
    + Paso a preparado: puede haber 4 causas.
        + Creacion: Acaba de cargarse el programa en memoria e inicial el proceso.
        + Desde ejecucion: Porque la CPU va a realizar un cambio de contexto.
        + Desde bloqueado: Acabo una operacion E/S.
        + Desde suspendido-listo: El SO decide trerselo a memoria y ya estaba preparado.
    + Paso a ejecucion: Se toma el primero de la cola para preparados cuando el reloj haya
    interrumpido al que estaba en ejecucion.
    + Paso a bloqueado: desde ejecucion al solicitar E/S o bien desde suspendido-bloqueado porque
    volvio a memoria.
    + Paso a suspendido-listo o suspendido-bloqueado: El SO puede decidir suspender un proceso
    parado.

    ## Creacion de un proceso

    Un proceso puede ser creado por distintas causas:
    + Inicializacion del sistema: al iniciar se crean muchos procesos:
        + Procesos en primer plano.
        + Procesos en segundo plano.
    + LLamada al sistema realizada por otro proceso para crear uno nevo.
    + Peticion del usuario.

    ***Todos ellos realizan una llamada al sistema***.

    ### Creacion de un proceso en UNIX

    En unix tenemos dos formas de crear procesos: La llamada **fork** y las llamadas **exec***.
    + fork: Crea un clon (proceso hijo) del proceso que hace la llamda (proceso padre).
    + Comportamiento: Logicamente el hijo recibe una copia del estado del padre (pc, variables
    heap,stack), UNIX ituliza Copy-on-write (COW) para evitar copiar la memoria en RAM hasta que
    sea estrictamente necesario, el proceso padre e hijo comparten.

    + fork devuelve:
        + 0 si estamos en el hijo.
        + un valor >0 si estamos en el padre.
    + vfork: idem que fork pero no cpia la pila ni los datos, se suspende el proceso padre
    hasta que el proceoso hijo termine.

    + En las llamadas exec* el codigo ejecutable se toma de un archivo.
    + Con exec* el nuevo proceso reemplaza al que llama. El que hace llamada desaparece.
    + EL proceso nuevo reusa el espacio virtual creado para el antiguo.

    Habitualmente llamamos a fork para crear un hijo e inemdiatamente hacemos execve para
    ejecutar lo que queramos. El padre se queda en espera: llamada **wait**.

    + Al iniciar el sistema se lanza un proceso especial **init** presente en la imagen de
    arranque.
    + El proceso init se enecarga de ir lanzando otros procesos (demonios, UI,etc).
    + En UNI la jerarquia de procesos es un arbol cuya raiz es el proceso init.

    ![i1](../assets/c2_n2_1.jpg)

    ### Destruccion de un proceso

    Formas de terminacion:
    + Normal: Voluntaria y causada por el fin esperado del proceso.
    + Por error: Voluntaria pero causada po una situacion anormal.
    + Por error fatal: Involuntaria y causada por operacion no posible.
    + Por señal de terminacion (kill): Enviada desde otro proceso con permisos.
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
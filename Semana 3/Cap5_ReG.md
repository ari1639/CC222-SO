# A. Resumen teorico
+ El pepe
    ## 5.1 Conceptos basicos
    + Ciclo de rafaga de CPU y E/S: La ejecucion de los procesos consiste en un ciclo alterno dos fases:
    1. Rafaga de CPU: El proceso realiza calculos computacionales utilizando procesador.
    2. Rafaga de E/S: El proceso espera a que se complete una operacion de entrada salida.

    + Los programas se clasifican tipicamente en dos tipos segun sus rafagas:
    1. I/O-bound programs: Tienen rafagas de CPU cortas y frecuentes rafagas de E/S.
    2. CPU-bound programs: Tienen rafagas de CPU largas y muy pocas operaciones de E/S.

    + El planificador de CPU (CPU scheduler): Selecciona un proceso de la cola de listos (ready queue) y le asigna un nucleo de CPU cuando
    este queda libre.
    + Planificacion Expropiativa vs No Expropiativa:
        + No expropiativa: Una vez que la CPU se le asigna a un proceso, este la retiene voluntariamente hasta que termina su ejecucion o
        pasa al estado de espera.
        + Expropiativa: El SO puede interrumpir y despojar por la fuerza al proceso de la CPU en plena ejecucion (por ejemplo, al expirar
        un cuanto de tiempo o cuando llega un proceso con mayor prioridad). Es el estandar en los SO modernos para garantizar la
        interactividad.
    + El despachador: Es el modulo que cede formalmente el control de la CPU al proceso seleccionado por el planificador a corto plazo.
    Sus funciones son:
    1. Realizar un cambio de contexto (guardar registros del proeso anterior, cargar los del nuevo).
    2. Cambiar a modo usuario.
    3. Saltar la ubicacion adecuada en el programa usuario para reanudar su ejecucion.
    4. Latencia de despacho: El tiempo que tarde el despachador en detener un proceso y arrancar otro.
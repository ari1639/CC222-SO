# A. Resumen
+ Pilin
    ## 10.1 Background
    + Principio de localidad: Los programas tienden a acceder a un conjunto relativamente pequeño de
    direcciones de memoria de manera repetida durante ciertos intervalos de tiempo. Esto hace que la
    memoria virtual sea altamente eficiente.
    + Definicion de **Memoria virtual**: Permite que la ejecucion de un proceso ocurra incluso si este 
    se encuentra parcialmente cargado en memoria fisica.
    + Ventajas:
        + Los programas pueden ser mucho mas grandes que la memoria fisica.
        + Se incrementa el grado de multiprogramacion porque cabe una mayor cantidad de procesos
        concurrentes en la RAM.
        + Se reduce la E/S necesaria para cargar o intercambiar (swap) programas enteros, ya que solo
        se cargan las paginas estrictamente necesarias.
    ## 10.2 Demand Paging
    + Funcionamiento: Es un esquema de memoria virtual donde las paginas se cargan en la memoria fisica 
    unicamente cuando son referenciadas durante la ejecucion, en lugar de cargarlas todas de golpe al
    inicio.
    + Bit de Validez/Invalidez:
        + v (valida): La pagina esta en memoria fisica y es legal.
        + i (invalida): La pagina es legal pero no esta en memoria fisica (resude en el almacenamiento
        secundario o backing store), o bien es completamente ilegal.
    + El mecanismo de fallo de pagina (Page fault):
    1. Cuando la CPU intenta acceder a una direccion cuya pagina en la tabla tiene el bit de validez en i,
    se genera una trampa al SO por fallo de pagina.
    2. El kernel verifica si la referencia a memoria fue valida o invalida. Si es invalida, termina el
    proceso (segmentation fault). Si es valida, procede a traer la pagina desde el disco.
    3. Inicia la operacion de E/S desde el almacenamiento secundario (backing store) para leer la
    pagina faltante y ubicarle en el marco libre.
    5. Una vez completada la E/S, el kernel actualiza la tabla de paginas del proceso cambiando el
    bit de la pagina a v (valida) y asociandola al marco correspondiente.
    6. Se reanuda la instruccion del proceso que fue interrumpida originalmente.

    ## 10.3 Page Replacement
    + Problema: Si el nivel de multiprogramacion es alto, la memoria fisica puede quedarse completamente
    sin marcos libres. Cuando ocurre un fallo de pagina y no hay marcos disponibles, el SO debe liberar
    uno.
    + Marco victima: Es el marco seleccionado en la memoria fisica para ser desalojado y enviado de vuelta
    al almacenamiento secundario con el fin de dejar espacio para la nueva pagina.
    + Algortimos de Reemplazo de paginas:
    1. FIFO: Remplaza la pagina que lleva mas tiempo en la memoria. (Sugre de la Anomalida de Belady, 
    donde aumentar el numero de marcos de memoria puede incrementar paradojicamente el numero de fallos
    de pagina).
    + Optimo: Remplaza la pagina que no sera utilizada durante el periodo mas largo en el futuro. Ofrece
    la tasaminima de absoluta de fallos de pagina, pero es irrealizable en la practica porque requiere
    conocer el futuro de las referencias.
    + LRU: Asocia a cada pagina el tiempo de su ultimo uso. Remplaza la pagina que no ha sido 
    referenciada durante mas timepo. Es una excelente aproximacion basada en el principio de localidad.

    ## 10.4 Allocation of frames
    + Define cauntos marcos de memoria fisica se le deben asignar a cada proceso.
    + Asignacion Fija vs Proporcional:
        + Asignacion fija: Divide equitativamente a los marcos disponibles entre los procesos activos.
        + Asignacion proporcional: Asigna marcos en funcion del tamaño relativo de cada proceso.
    + Reemplazo local vs Global:
        + Local: Cada proceso selecciona un marco victima unicamente entre sus propios marcos asignados.
        + Global: Permite que un proceso seleccione un marco victima de cualquier otro proceso en el 
        sistema, ajustando dinamicamente la memoria segun las necesidades globales.
    ## 10.5 Trashing
    + Definicion: Un proceso se encuentra en estado de trashing si esta gastando mas tiempo en operaciones de
    paginacion (intercambiar paginas entre memoria y disco) que la ejecucion real de instrucciones.
    + Causa: El sistema operativo sobreasigna memoria al incrementar demasiado el grado de multiprogramacion
    Los procesos necesitan mas paginas que las que caben colectivamente en la RAM, generando un ciclo continuo
    de fallos de pagina masivos que colapsan el rendimiento de un sistema.
# C. Algoritmos, Procedimientos y Mecanismos
+ Secuencia completa de Atenciona a un fallo de Pagina
1. La CPU genera una referencia a una direccion virtual.
2. La MMU consulta la tabla de paginas y detecta el bit en estado i.
3. Se genera una interrupcion por fallo de pagina.
4. El kernel guarda los registros y el estado actual del proceso en su PCB.
5. El sistema operativo localiza la pagina solicitada en el almacenamiento secundario.
6. Se ubica un marco libre en la memoria fisica:
    + Si hay marcos libres, se utiliza.
    + Si no hay marcos libres, se ejecuta un algoritmo de remplazo de paginas para selecciona una pagina
    victima, escribiendo contenido a disco si ha sido modificada y actualizando su tabla.
7. El contorlador de disco inicia una operacion de lectura para cargar la pagina requerida en el marco
libre.
8. El proceso pasa temporalmente a estado de espera mientras ocurre la E/S en disco (permitiendo que la
CPU ejecuta otros procesos si hay multiprogramacion).
9. Al completarse la E/S en el disco, el controlador genera una interrupcion de hardware.
10. El kernel actualiza la tabal de paginas del proceso cambiando el bit a b y asignando el numero de
marco fisico correcto.
11. El proceso devuelve a la cola de listos y, al recuperar la CPU, restaura los registros y reanuda la instruccion exacta que genero el fallo de pagina.
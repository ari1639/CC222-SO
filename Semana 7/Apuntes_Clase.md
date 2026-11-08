# Memoria virtual
+ Algunas areas de la memoria logica del proceso se encuentran en memoria pincipal y otras en almacenamiento
secundario.
+ Es el sistema operativo el que se encarga de gestionar que areas estan en memoria secundaria.
+ El SO intenta que en memoria principal se encuentren las zonas de codigo y de datos que se vayan a usar de 
manera frecuente en cada momento.
+ 
    ## Localidad
    + La mayoria de los programas exhibe una fuerte localidad en cada momento, los accesos a codigo y a datos se
    concentran sobre areas pequeñas del espacio de memoria.
    + Esta es la base para que funcione la memoria virtual -> en cada momento, si conseguimos traer a memoria
    principal solo esas pequeñas areas, los accesos al disco seran minimos.

    ## Memoria virtual paginada
    + Espacio logico paginado
    + Algunas paginas en MP y otras en disco
    + En la tabla de paginas se marca que paginas estan en memoria principal -> **bit de validez**

    ## Bit de validez + fallo de pagina
    + Cada entrada de la tabla de paginas tiene anotado si es valida = esta en memoria principal
    + Si la pagina es invalida y se intenta acceder a ella, se genera una excepcion -> **fallo de pagina**

    # Fallo de pagina (page fault)
    + Si la CPU intenta acceder a una pagina marcada como no valida, la MMU genera una excepcion llamada fallo
    de pagina.
    + El fallo de pagina activa una rutina del SO, que hace lo siguiente:
        1. Busca un marco fisico libre para la pagina solicitada.
        2. Copia del disco la pagina solicitada, en el marco elegido.
        3. Actualiza la tabla de paginas (marca la entrada como valida y anota en que marco fisico se copio)
        4. Entrega el control al proceso -> se reintanta la instruccion que provoco el fallo de pagina.

    ## Gestion de un fallo de pagina
    + Mientras el SO va leyendo del disco la pagina que origino el fallo, se puede entregar la CPU a otros 
    procesos que esten disponibles.

    ## Que paginas cargamos inicialmente
    + Que paginas del proceso cargamos inicialmente
    + Solucion minimalista: NINGUNA -> paginacion bajo demanda
    + Las paginas se van cargando a medida que se necesitan

    ## Si no hay marcos libres
    + Hay que elegir una pagina victima de las que estan en memoria fisica y sustituirla con la pagina solicitada.
    + ¿ Cual elegimos?
        1. ¿La menos usada?¿La mas vieja?
        2. ¿Elegimos una pagina del proceso que causo el fallo o elegimos de entre toda la memoria?
    3. ¿que pasa si la victima es una pagina que se ha modificado?

# Algoritmos de reemplazo

+ Politicas de asignacion de marcos
    + Cuantos marcos se asignan a cada proceso
+ Politicas de reemplazo de paginas
    + Que paginas sustituimos cuando hay un fallo de pagina y la memoria fisica esta llena

    ## Reemplazo de paginas
    + Algoritmo general:
        1. Ocurre fallo de pagina
        2. Se observa que no hay marcos libres
        3. Se elige una pagina victima
        4. Si la victima ha sido modificada, guardarla en disco.
        5. Leer la nueva pagina del disco.
        6. Marcar la pagina victima como invalida en la t.pag
        7. Actualizar la entrada de la nueva pagina (bit de validez y marco fisico al que apunta)

    ## Bit de modificacion

    + ¿Como sabemos si la pagina victima se ha modificado?
    + Añadimos un bit de modificacion en las entradas de la tabal de paginas
    + Inicialmente el bit de modificacion esta en 0
    + La MMU pone a 1 ese bit cada vez que se hace una escritura sobre la pagina correspondiente

    ## Objetivos
    + Tratar de minimizar la frecuencia de fallos de pagina.
        + Por tanto, hay que leegir paginas victimas que no se vayan a utilizar mucho en el futuro.
    + Algunas ideas:
        + La menos recientemente usada (LRU)
        + La menos frecuentemente usada (LFU)
        + La mas vieja (FIFO)

    ## Algunos algoritmos de reemplazo
    + ALgoritmos canonicos:
        1. FIFO
        2. OPT/MIN-algoritmo optimo
        3. LRU-least recently used
        4. LFU-least frequently used
    + Aproximaciones realistas:
        + NRU-not recently used
        + segunda oportunidad o reloj
        + aging
        + NFU-not frequently used
        + WSClock
    
    ## Algoritmo FIFO
    + Primer algoritmo que se utilizo en sistemas comerciales.
    + Se sustituye la pagina residente que lleve mas tiempo en memoria.
    + Muy facil de implementar.
    + No requiere hardware adicional.
    + **Problema**: AL no tener en cuenta el uso real de las paginas, FIFO puede prescindir de paginas a las 
    que se accede con muchas frecuencia (ej. paginas del nucleo).
    + ### Anomaia de BELADY
        + Si aumentamos en numero de marcos fisicos, puede aumentar la cantidad de fallos de pagina    
    
    ## Algoritmo optimo (OPT o MIN)
    + Belady demostro que si se escoge como victima la pagina mas tarde en volver a ser accedida, el numero
    de fallos de pagina es minimo.
    + **Problema**: No implementale en el caso genera, se requiere saber como se va a comportar el proeso
    en el futuro.

    ## Como podemos aproximarnos al reemplazo optimo
    + Queremos adivinar cual va a ser la pagina que mas tarde vamos a acceder.
    + Dos estrategias clasicas para adivinar:
        1. La usada menos recientemente -> LRU
        2. La usada menos frecuentemente -> LFU

    ## ALgoritmo LRU

    + LRU = Least recently used
    + Tomamos como victima la pagina que lleva mas tiempo sin usarse
    + Intuitivamente, parece buena aproximacion a OPT, no padece de la anomalia de Belady.
    + Se puede implementar de dos maneras:
        + Poniendo marcas de tiempo en cada pagina
        + Manteniendo las paginas ordenadas segun su tiempo de acceso -> cada vez que se accede a una pagina,
        pasa al primer puesto de la lista
    + Requiere hardware adicional y es costoso

    + ## Aproximacion a la LRU: bit de referencia
        + Cada entrada de la tabla de paginas tiene un bit de refencia
        + Inicialmente todas las paginas con el bit a 0.
        + La MMu pone el bit a  cuando se hace referencia a la pagina
        + Las paginas con el bit de referencia a 0 son paginas "recientemente accedidas"...no es exacto
        pero sirve para tener un conjunto de paginas cantidatas a ser victimas.
        + Este mecanismo es mas sencillo de implementar y mas rapido que la lista ordenada que requiere LRU

    + ## Ejemplo con bit de referencia: Algoritmo NRU
    + NRU = Not recently used
    + Cada cierto tiempo T, se interrumpe el sistema y se ponen a cero todos los bits de referencia
    + CUando ocurre un fallo de pagina, el SO distingue estas cuatro clases de paginas:
        + 0-no refenciada,no modificada
        + 1-no referenciada, modificada
        + 2-referenciada, no modificada
        + 3-referenciada, modificada
    + Se escoge una pagina de la clase mas baja posible (al azar o FIFO, segun variantes del algoritmo)

    ## Recapitulando: bits en la tabla de paginas
    + Para gestionar la memoria virtual, los fabricantes de MMU han inventado estos tres bits para la tabla
    de paginas:
        + **bit de validez**: Nos dice si la entrada en la tabla apunta a una pagina residente en memoria.
        + **bit de modificacion**: Nos dice si la pagina se ha modificado
        + **bit de refernecia**: Nos dice si la pagina se ha accedido recientemente
    + Aparte la MMU suele ofrecer bits para establecer permisos de acceso a cada pagina:
    **R|W|X|vali|modf|ref|Marco**

    ## Algoritmo de la 2da oportunidad / del reloj
    + FIFO + bit de referencia
    + Cuando hay un fallo de pagina, recorremos los marcos en orden de llegada. Para cada pagina:
        + Si REF=0, la escogemos como victima
        + Si REF=1, le damos una segunda oportunidad: ponemos REF=0 y seguimos buscando
        + Si llegamos al final de la lista, seguimos buscando desde el principio
    + Si REF=1 en todas las paginas, degenera en un FIFO.

    ## Aging
    + Objetivo: Tener algo mas de informacion que un simple bit de refernecia.
    + El SO va tomando muestras del bit de referencia a intervalos regulares. En cada muestreo pone a cero el bit.
    + Para cada pagina, se guarda un historico de sus ultimos K valores. Esto fomra un numero binario
    + Tomamos coom victima la pagina con el historico mas pequeño (esa pagina sera la menso recientemente
    accedida)

    ## Algoritmo LFU
    + LFU = Least frecuently used
    + Mantenemos un contador del numero de referencias
    + Escogemos como victima la que tenga el valor mas bajo
    + Implementacion costosa
    + Evidencia empiria: mucho pero que LRU
    + Ningun sistema real lo implementa

    ## Aproximacion a LFU:NFU
    + NFU = Not frequently used
    + Mantenemos un contador de software por cada pagina.
    + Periodicamente muestreamos los bit de referencia.
    + Si para una pagina R=1, incrementamos su contador.
    + Cuando hay un fallo de pagina, tomamos como victima la que tiene el contador mas bajo.
    + Requiere que la MMU ofrezca el bit de referencia.

# Asignacion de marcos

+ Es conveniente definir un sistema de reparto de los marcos fisicos a los procesos en ejecucion.
+ Todo proceso deberia tener una reserva minima de marcos.
+ ¿Como asignar los amrcos a los proceso?
    + Todos los procesos por igual
    + Reparto proporcional (por tampao y prioridad)
+ Reemplazo global o local
    + Si hay un fallo de pagina, reemplazamos una pagina del mismo proceso que provoco el fallo, o de
    cualquier proceso del sistema

# Teoria del conjunto de trabajo (working set)

+ Si el sistema tiene un grado de multiprogramacion excesivo, puede ocurrir que se generen muchos fallos
de pagina, porque ninguno de los procesos tiene "suficiente memoria para vivir tranquilo".
+ Ejemplo: Un proceso tiene un fallo de pagina y se le elige como victima la pagina de otro proceso que a
su vez la necesita. Esto puede causar una reaccion en cadena que hace que todo el sisema este paginando
continuamente.
+ Los sistemas primitivos se tropezaron con este problema y no se sabia muy bien como darle solucion.

    ## Frecuencia de fallos de pagina (PFF)
    + Tecnica indirecta para resolver la hiperpaginacion.
    + Podemos establecer limites superiores e inferiores.
    + Si la PFF de un proceso es muy baja, le quitamos paginas, si es muy alta, le damos paginas.
    + Si la PFF global aumenta y no hay marcos libres, seleccionamos un proceso y lo suspendemos.
        + Los marcos de pagina liberados se repartiran entre los proceso que tengan fallos de pagina
        muy frecuentes.

    ## Teoria del conjunto de trabajo (Peter Denning 1968-1970)
    + Cada proceso trabaja en cada momento con unas zonas de codigo y datos bien delimitadas: la llamaremos
    su **localidad**.
    + La localidad va cambiando a medida que el proceso se ejecuta.
    + Si un proceso tiene toda su localidad en MP, no genera fallos de pagina.
    + No hace falta darle al proceso mas paginas de las que contiene su localidad actual.

    ## Conjunto de trabajo (Working set,WS)
    + Aproximacion a la localidad actual de un proceso.
    + Es el conjunto de paginas con el que ha trabajado un proceso en un pasado reciente d:
        WS(t,d)=paginas accedidas entre t y t-d
    + Si d tiene el tamaño adecuado, es una fiel aproximacion de localidad actual.
    + Otra forma de definirlo: Las paginas accedidas en los K ultimos accesos a memoria.

    + ### Estimacion del WS
    + Usamos una ventana temporal d
    + Cada pagina tiena una marca de tiempo de "ultimo uso" = u
    + Periodicamente revisamos los bits de refernecia. A las paginas con R=1 se lespone U=reloj actual y se
    les vuelve a poner R=0
    + El WS seran las paginas del proceso que cumplan U>=reloj actual-d

    + ### Asignacion de marcos basada en WS
    + Cada proceso recibe un numero de marcos igual al tamaño estimado de WS.
    + Si la suma de los WS supera los marcos fisicos disponibles, el SO envia proesos a disco hasta que la
    suma esta por debajo.
    + Con eso se evita la hiperpaginacion.
    + Cuando se reanuda un proceso que estabe en swap, hay que restituirle todo su WS.

    ## Algoritmo WSClock: reemplazo de paginas basado en el WS
    + Parecido al algoritmo de 2da oportunidad, pero con marcas de tiempo U.
    + Si R=1, fijamos U=reloj actual, R=0 y seguimos buscando.
    + Si R=0 y U>reloj - d -> seguimos buscando
    + Si R=0 y U<reloj - d :
        + Modificada=1 -> ordenamos guardarla en el disco y seguimos buscando
        + Modificada =0 -> es la victima
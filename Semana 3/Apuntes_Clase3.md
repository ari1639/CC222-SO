# Planificacion de procesos

+ Se tiene 3 planificaciones: largo,mediano y corto plazo. El mas importante y complejo es
  el de corto plazo: acceso al CPU.

    ## Planificacion
    
    + Los procesos se suelen comportar alternando rafagas de CPU y de E/S.

    + El modulo de planificacion a corto plazo (scheduler) decide a que proceso preparado se
    le da paso a CPU.

    - Planifiacion no apropiativa: Deja de ejecutar al proceso en CPU hasta que se bloquea,
    espera por otro proceso o terminacion volunaria.
    - Planificacion apropiativa: El planificador puede desalojar al proceso en CPU durante
    su ejecucion y cambiarlo por otro.

    ## Objetivos del planificador

    Los objetivos de un planificador varian dependiendo del entorno de ejecucion:
    + **En todos los entornos**: 
        + Justicia: Cada proceso obteng auna porcion de CPU justa.
        + Politica: Satisfaga un determinado criterio establecido.
        + Equilibrio: Todas las partes del sistema esten haciendo algo.
    + **En sistemas batch**
        + Productividad o rendimiento. Intenamos maximizar el numero de trabajos/unidad
        de tiempo.
    + **Entornos interactivos**:
        + Minimizar el timpo de respuesta: Tiempo que transcurre entre que el usuario da
        una orden y se obtiene alguna respuesta.
        + Proprocionalidad: Cumplir expectativas de usuario.
        + Mantener un maximo de usuarios interactivos.
    + **Sistemas de tiempo real**:
        + Fiabilidad: Evitar perder datos, reaccionar en tiempo limite.
        + Predectibilidad: Evitar degradacion de calidad para multimedia. 
    
    ## Medidas de tiempo

    + Tiempo de paso o retorno (Tr) = el total transucrrido desde que se inicia (Ti) hasta
    que finaliza (Tf), incluye:
        + Tiempo de carga en memoria
        + Tiempo en cola de preparados
        + Tiempo de ejecucion en CPU (Tcpu)
        + Tiempo en bloqueado (TE/S).
    + Tiempo de espera (TE) es el tiempo de retorno quitando CPU y E/S.
    + Tiempo de servicio (Ts): Tiempo que consumiria si fuese el unico existente.
    Ts = TR - TE
    + Indice de servicio (i) Is = Ts/TR

    ## Evaluacion de planificacion

    Modelos deterministas (utilizan indicadores medibles directamente).
    + Toman una carga de trabajo concreta y evaluan los algoritmos sobre ella.
    + Comparan los algoritmos en funcion de alguna medida de rendimiento.
    + Ventaja: Sencillos. Proporcionan medidas exactas.
    + Desventajas: Engañosos si la carga de trabajo no es representativa.

    Modelos no deterministas:
    + El computador se describe como una red de servidores. Cada servidor tiene una cola
    de trabajos en espera.
    + Si conocemos los ritmos de llegada y de servicio, podemos calcular la utilizacion,
    la longitud media de cola, el tiempo de espera medio, etc. Anlisis de colas.

    **Simulacion**: Modelaje en computadora
    + Los datos de procesos y rafagas generan se generan aleatoriamente o se obtienen
    de trazas reales.
    + Permiten evaluacion cercana a casos reales.
    + Tienen alto coste.

    ## Algoritmos no apropiativos
    + Algoritmo Fist-Come-First-Served: Primero en llegar, primero en ser servido
        + Ventaja:
            + Facil de implementar. Cola FIFO.
            + Bastante justo, si entendemos que todos los procesos tienen el mismo derecho
            a usar la CPU.
        + Desventaja: Puede provocar baja productividad (efecto convoy).
    + Algoritmo Shortes Job First: Primeor el mas corto.
        + Tiene solo utilidad teorica, ya que precisa conocer el tiempo que va a usarse la 
        CPU antes de usarla.
        + Optimo para minimizar el tiempo de paso a CPU o de retorno con varios procesos 
        listos en llegada simultanea.
    + Prioridades: La prioridad de un proceso es un valor numero que se usa como factor para
      determinar si se debe entrar en CPU antes que otros.
        + Tipos de prioridades:
            + Prioridad interna: Asignada por el SO a partir de informacion de los procesos.
            + Prioridad externa; Aisgnadas al SO: privilegios del usuario o por refernecias
            del propietario.
        + Desventaja: Inanicion. Un proceso queda siempre esperando.
        + Se suele resolver mediante asignacion dinamica de prioridades.
    
    ## Algoritmos apropiativos
    + Algoritmo Shortest Remainig Time First
        + Version apropiativa de SJF.
        + Cada vez que enrtan trabajos, se interrumpe el actual y se compara con el timepo
        restante de este con el de los entrantes.
        + Si hay un trabajo nuevo mas corto de lo que falta al actual en CPU, sale el
        actual y entra el nuevo.
        + De nuevo, se supone que se conocen los tiempos de uso futuro de CPU de antemano.
    + Algoritmo Round-Robin: Es una cola LIFO, entra al CPU el primero, cuando sale se
      coloca al final de la cola y se continua.
        + Podemos traducirlo como asignacion circular.
        + Cada proceso tiene un timepo limite de uso de CPU llamado quantum.
        + Los procesos preparados se organizan en una cola LIFO.
        + Un temporizador (interrupcion de reloj) se encarga de despertar al planificador 
        para que compurbe si debe actuar o no.
        + Venatajas: Facil de implementar. Algoritmo mas justo, todos los procesos
        tienen garantizada su porcion de CPU.
        + Problema: FIjar el valor de q es **critico**, empiricamente: 20ms <= q <= 50ms
    + Algoritmo Colas multinivel
        + Elaboracion de algoritmo por prioridades.
        + Tenemos una cola por cada nivel de prioridad. Cada cola puede tener su propio
          algoritmo de planificacion.
        + Ademas para evitar inanicion, se suele calcular dinamicamente la prioridad
        permitiendo cambio de cola.

        >        Prioridad 3 -> [] [] [] Round-Robin q=8
        
        >       Prioridad 2 -> [] [] [] [] Round-Robin q=10

        >       Prioridad 1 -> [] [] FCFS

        + Tipicamente:
            + Mayores prioridades para procesos del sistema.
            + Menor prioridad para procesos backgrounds usando FCFS.
            + Si entra un trabajo con mayor prioridad, desbanca a los de menor.
    + Planificacion en Sistemas de Tiempo Real (STR)
        + en STR el tiempo juega un papel crucial.
        + Uno o mas dispositivos fisicos generan eventos y el computador debe reaccionar
          a ellos dentro de un tiempo limitado.
        + Ejemplo: Un reproductor de CD toma informacion del disco y debe irla convirtiendo
        en sonido al ritmo del preciso.
        + Tiempo real estricto: El plazo de timepo limite es obligatorio.
        + Tiempo real no estricto: Perde un plazo limite es indeseable, pero aveces
        es tolerable.
        + Un programa se suele dividir en distintos procesos cortos y predecibles.
        + El planificador debe organizar los procesos de modo que se cumplan los plazos
        limite.
        + En un STR podemos tener eventos:
            + Periodicos: Sucede a tiempo regulares.
            + Aperiodicos: Suceden de forma impredecible.
        + Un STR puede tener que repsonder a varios flujos (streams) de eventos periodicos.
        Si cada evento requiere mucho tiempo, puede incluso ser inmanejable.
        + Supongamos 1,..,m flujos dee eventos periodicos, y encada flujo i:
            + CI: tiempo CPU para atender evento, ej 30min
            + PI: Periodo de tiempo de ocurrencia del evento ej 60min
            + Fraccion de utilizacion Ci/Pi = 0.5 <=1
        + Un STR con M flujos es planificable si satisface:
        Sumatoria de i hasta m de Ci/Pi <= 1

        > Su objetivo es la **supervivencia**. Ninguna tarea pierde su fecha limite. Los STR no son
        comutadoras. Sons sistemas embebidos, diseñados para una tarea especifica y cerrada.

    + Planificacion con Hebras
        + Las hebras de un proceso comparten: segmetno de codigo, segmento de datos.
        + Por cada hebra tenemos, identificador, registros, pila.
        + Ventajas:
            + Mayor capacidad de respuesta: Si una hebra se bloquea, las demas pueden seguir
            ejecutandose.
            + Puede haber varias hebras compartiendo los mismos recursos.
            + Menos costoso que crear procesos, el cambio de contexto es mas ligero.
            + Aprovechar arquitecturas multiprocesador.
        + La planificacion se separa a dos niveles: procesos y hebras.
        + Un planificador de procesos eliege el proceso.
        + Despues un planificador de hebra se escoge la hebra.
        + No existe apropiacion entre hebras. SI l ahebra agota el quantum del proceso,
        se salta a otro proceso. Cuando vuelva, seguira con la misma hebra.
        + Si la hebra no agota el quantum, el planificador de hebra puede saltar a otra
        hebra del mismo proceso.

    > El so decide que procesos ocupan la CPU, cada proceso tiene una hebra, cada proceso
    tiene un quantum, el planificador de hebras
    distribuye este quantum para cada hebra (cada proceso crea sus propias hebras de forma
    dinamica). Cada hebra hace una determinada instruccion (ocupa un tiempo en la CPU)
    en ese tiempo repartido. Si se agota el quantum se hace un cambio de contexto a nivel 
    de proceso. Luego se regresa al proceso y el planificador de hebras sabe en que hebra
    se quedo, y asi hasta que cada hebra termine su tarea.

    + Planificador con multiprocesadores
        + CUando tenemos varios procesadores la planificacion se complica.
        + Asignar trabajos de distintas duraciones a varios procesadores de forma optima
        es un problema combinatorio (O(NP)).
        + Cada procesador puede procesar procesos multi-hebra.
        + Se ejecutan multiples procesos simultaneamente.
            + Multiprocesamiento simetrico, los procesadores comparten la misma memoria.
            + Multiprocesamiento asimetrico, hay un procesador maestro que contorla la
            estructura de datos del sistema.
        + EN el simetrico, todos los procesadores son gestionados por el SO, en el 
        asimetrico, solo el maestro es gestionado por el SO y los otros asisten en
        las tareas asignadas.
        + SI hebra A lleva mas tiempo en CPU 1, la cache 1 esta llena de datos de A. A
        esto se le llama afinidad.
            + Nivel ALto : EL so decide a que procesador mandar un grupo de hebras.
            + Nivel Bajo : Dentro de ese procesador, un planificador decide que hebra
            de ese grupo usa el nucleo en ese momento.
        >  Si una hebra A lleva mucho tiempo en procesador 1 (Cache 1) ya esta llena de 
        datos. Si de repente se mueve a Procesador 2, tendra que volver a hacer todo 
        desde cero. **Penalizacion por perdida de cache**.

        + La afinidad es la tendencia natural del sistema a mantener una herba en el mismo
        procesador donde estaba porque ya tiene todo listo ahi, es mas rapido.
        + Problema: Si se usa afinidad estricta, Procesador 1 puede tener 10 hebras ahi y
        procesador 2 ninguno, dejando CPUs ociosas.

        Para evitar tener procesadores vacios mientras otros estan saturados, los SO
        utilizan el **Equilibrio de carga**. Cuyo objetivo es que todos los nucleos tengan
        aproximadamente la misma cantidad de trabajo. Para lograrlo el sistema usa
        la migracion de dos formas (mover hebras de un procesador a otro):
        + Migracion imperativa(Push):
            + El SO cada cierto tiempo revisa lo procesadores. SI ve que procesador 1 esta
            colapsada y cocina 2 vacia, obliga a una herba a mudarse a procesador 2. EL SO
            empuja la tarea.
        + Migracion solicitada(pull):
            + Si una hebra de procesador 2 termino su trabajo. Solicita un pedazo de trabajo
            para procesador 1.
        + En SO modernos como linux o windows, el SO mantiene afinidad por defecto, pero
        si un procesador se sobrecarga demasiado y otro esta libre, se activa la migracion
        para quilibrar el trabajo.
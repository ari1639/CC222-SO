# Vocabulario
+ Mecanimos: Dado un problema, un mecanismo es cualquier elemento externo, artificio, que
ayuda a resolver el problema.
+ Multiplexar comunicacion: Interminencia rotativa rapida de comunicaciones que da la 
impreison de que las comunicaciones se desarrollan en paralelo.

# Concurrencia

+ Vista general:

    ## Proceso concurrente:
    + Dos procesos con concurrentes cuando se ejecutan de manera que sus intervalos de
    ejecucion se solapan.
    ## Tipos de concurrencia:
    + Concurrencia aparente: Hay mas procesos que procesadores.
            - Los procesos se multiplexan en el tiempo.
            - Pseudoparalelismo.
        + Concurrencia real: Cada proceso se ejecuta en un procesador.
            - Se produce una ejecucion en paralelo.
            - Paralelismo real.
    ## Modelos de programacion concurrente
    + Multiprogramacion con un unico procesador
            + El SO se encarga de repartir el tiempo entre los procesos (Multiplexacion:
            planificacion apropiativa).
        + Multiprocesador
            + Se combinan paralelismo real y multiplexacion.
            + Normalmente mas procesos que CPUs.
    ## Ventajas de la ejecucion concurrente
    - Facilita la programacion.
    - Acelera calculos.
    - Mejora la interactividad de aplicaciones.
    - Mejora aprovechamiento de la CPU.
    ## Tipos de procesos concurrentes
    + Independientes: Procesos que se ejecutan concurrentemente pero sin ninguna relacion.
        + No necesitan comunicarse.
        + No necesitan sincronizarse.
    + Cooperantes: Procesos que se ejecutan concurrentemente con alguna interaccion.
        + Pueden comunicarse entre si.
        + Pueden sincronizarce.
    ## Interacciones entre procesos
    + Acceso a recursos compartidos
        + Procesos que comparten un recurso
        + Procesos que compiten por un recurso
    + Comunicacion
        + Procesos que intercambian informacion
    + Sincronizacion
        + Un proceso debe esperar a un evento en otro proceso

# Condiciones de carrera

+ Es un posible error de calculos que se puede producir en concurrencia a causa de fallas
  en la sincronizacion del uso de memoria.

    ## Solucion a Condiciones de carrera
    + Es necesario garantizar que el orden de ejecucion de los procesos no afecte 
    al resultado.
    + El funcionamiento de un proceso y su resultado debe ser independiente de su velocidad
    relativa de ejecucion con respecto a otros procesos.

    > Solucion: COnseguir que un conjunto de instrucciones se ejecute de forma atomica:
    se ejecuta todo o nada: **Exclusion mutua**.

# Exclusion mutua y seccion critica

+ Seccion critica: Segmento de codigo que manipula un recurso y debe ser ejecutado atomicamente.
+ Se asocia a un recurso, un mecanismo de gestion de exclusion mutua: solamente un proceso
  puede ejecutar la seccion critica.

    ## Problema 1 de la seccion critica
    + Puede producir **interbloqueos**.
        + Se produce cuando los procesos requieren mas de un recurso, y los recursos se
        asignan a un solo proceso.
    ## Problema 2 de la seccion critica
    + Puede haber **inanicion**
        + Un proceso queda indefinidamente bloqueado an espera de entrar en una seccion
        critica.
    ## Condiciones para la solucion de la exclusion mutua
    + Un solo proceso ejecuta la seccion critica de un recurso.
    + No debe ser posible que un proceso que solicite acceso a una seccion critica sea
    postergado indefinidamente.
    + Cuando ningun proceso este en una seccion critica, cualquier proceso que solicite
    su entrada lo hara sin demora.
    + No se puede hacer suposiciones sobre la velocidad relativa ni el numero de procesadores.
    + Un proceso permanece en su seccion critica duranteun tiempo finito.
    ## Seccion critica: Mecanismo de sincronizacion
    + Cualquier mecanismo que solucione el problema de las eccion critica debe proporcionar
      sincronizacion entre procesos:
        + Cada proceso debe solicitar permiso para entrar en la seccion critica.
        + Cada proceso debe indicar cuando abandona la seccion critica.
    ## Alternativas de implementacion
    + Desactivar interrupciones
        + El proceso no seria interrumpido.
        + Solanebte sera valido en sistemas monoprocesador.
    + Instrucciones maquina 
        + Test de prueba and set y swap.
        + Implica espera activa.
        + Son posibles inanicion e interbloqueo.
    + Soporte del sistema operativo: que responde a instruccion maquina.
    
# Semaforos

+ So: La planificacion de procesos optimiza la cantidad de procesos en ejecuion; pero
  genera el problema de condicion de carrera -> solucion:
    + Programacion: Exclusion mutua en seccion criticas; pero genera problema de 
      interbloqueo de procesos y de inanicion -> solucion:
        + Gestion de recursos: Interbloqueo e inanicion.

    ## Semaforos de Dijkstra

    Sincronizacion de procesos mediante un mecanismo de señalizacion -> semaforo. Un
    semaforo es un mecanismo de sincronizacion de acceso a una seccion critica qie opera
    recursos compartidos por varios procesos. Se puede implementar con una variable
    entera s = n (n : capacidad maxima de la seccion critica) y tres operaciones:
    + init : s = n 
    + wait : S=S-1 ; if(s<0) este proceso se bloquea; else: este proceso entra a seccion 
    critica.
    + signal: s = s + 1; if (s<=0) este proceso sale de seccion critica y desbloquea otro
    proceso; else: no hace nada.

    + Si s>0 : La seccion critica puede alojar s procesos
    + Si s=0 : la seccion critica esta llena y no hay procesos en cola de espera.
    + Si s<0 : la seccion critica esta llena y hay |s| procesos en cola de espera.

# El problema del productor consumidor
+ El productor produce elementos de informacion.
+ El consumidor consume elementos de informacion.
+ Se tiene un espacio de almacenamiento intermedio.
>       Producto -> Buffer -> consumidor

+ Conflicots:
    + El productor no puede meter datos si el bufer esta lleno (debe esperar)
    + El consumidor no puede sacar datos si el bufer esta vacio (debe esperar)
    + Ambos no pueden tocar el bufer al mismo tiempo (exclusion mutua)

+ Solucion...3 semaforos:
    + mutex = 1 :Proteje el acceso a la caja para que solo uno toque los indices a la vez.
    + vacios = n :Cuenta con los espacios libres (inicialisa el tamaño del bufer)
    + llenos = 0: Cuenta los datos guardados (inicia en 0)

# El problema de los lectores-escritores
+ Problema que se plantea cuando se tiene un area de almacenamiento compartida.
    + Multiples procesos leen informacion.
    + Multiples procesos escriben informacion.
+ Condiciones:
    + Cualquier numero de lectores pueden leer de la zona de datos concurrentemente.
    + Solamente un escritor puede modifciar la informacion a la vez.
    + Durante una escritura ningun lector puede realizar una consulta.
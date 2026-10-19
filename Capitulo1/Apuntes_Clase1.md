# Funciones
+ Glosario:
    + Proceso: Programa en ejecucion por el computador.
    + Procesador: CPU.
    + Periferico: Hardware distino al CPU, memoria y placa madre.
    + RAM: (Random Access Memory) memoria principal.
    + Abstraccion: Muestra lo que interesa y oculta lo que no.
    + Virtual: Parece que existe pero no.
    + Transparente: Existe pero no aparece.

    ## Control (SO)

    Conjunto de programas que controlan el proceso de utilidades y aplicaciones en el hardware.

    **Como determinar las funciones de un sistema cualquiera**

    1) Identificar componentes importantes uno por uno.
    2) Identificar funciones importantes de los componentes.
    3) Describir componentes y funciones.

    **Componentes Operativos importantes**
    1) Usuario
    2) SO
    3) Hardware
    4) Datos

    - **Identificar las funciones**
    
        Usuario <-> SO <-> Hardware | SO <-> Datos

    - **Descripcion de modulos**
        + Usuario/programas: Ingresa datos, recibe informacion y opera la computadora.
        + SO: Proceso que gestiona la ejecucion de otros procesos.
        + Hardware: Ejecuta tareas solicitadas por el SO.
        + Datos de entrada y salida se almacenan en archivos.

    **Objetivos del SO**

    1-2: Facilitar el uso del cpmutador.

    2-3: Uso eficiente del hardware.

    2-4: Proteccion de datos y gestion eficiente de ellos.

    + **Principales recursos que gestiona el SO**
        + Procesador
        + La memoria
        + E/S
        + Archivos y directorios

    **Capas del SO = Kernel + shell**
    
    + Kernel: Modulo dirigido al hardware.
    + Shell: modulo de comunicacion entre usuario y apps.
    + ***Un kernel puede trabajar con distintos shell***.

    ## Evoluciones del SO
    
    ***Evolucion por versiones**
    
    Las empresas liberan persiones con licencia y un costo, se suele llamar software privado.

    **Evolucion por distribuidores**

    Distribucion: Copia del kernel + mejoras y especializaciones en el shell.

    **Arranque**

    Al encender el computador:

    - El gestor de arranque (ubicado en la BIOS) pregunta por el SO a utilizar y localiza su ubicacion en disco.
    - Se realiza el test de memoria RAM y detecta los dispositivos conectados.
    - Se carga en la **RAM** el programa cargador inicial de SO.
    - Se carga en la RAM el modulo residente del SO.
    - Se muestra la GUI.

# Introduccion a los SO

+ ¿Que son y que hacen?
+ Historia y evolucion

    # ¿Que es un SO?

    - Sistema base de una computadora.
    - El programa que siempre corre.
    - Gestor de los recursos del sistema.
    - Lo que define que es compatible y que no dentro de una determinada arquitectura.
    - El programa menos importante de todos.

    ***No realiza trabajo util, permite que otros programas lo hagan***.

    # ¿Que brinda al programador?

    - Abstraccion: Embellecimiento y virtualizacion.

        Proporciona abstracciones consistentes y simplificaciones a los procesos de usuario.

    - Gestion de recursos.

        Administra los recursos existentes en la computadora permitiendo la ejecucion a los diveros procesos.

    - Aislamiento y proteccion.

        Proteccion de los datos, de los recursos, de los procesos.
    
    ## Historia y evolucion

    + Repaso de la historia de la computacion...

        ### **En principio...**

        + Arquitectura Von Neumann (programa almacenado en la RAM)
        + Programacion directa y explicita para el hardware (Assembler)
        + Tiempo de programacion -> Tiempo no productivo -> desperdicio de recursos.

        ### **Sistemas de proceso por lotes (batch processing)**

        + Los programadores codifican en un medio de almacenamiento (tarjetas perforadas)
        + Entregan programas (batches) a los operadores.
        + Los operadores cargan secuencialmente los trabajos, entregan resultados conforme se presentan.

        ### **Sistemas monitor en proceso por lotes**

        + Implementan proteccion evitando la corrupcion de otros trabajos.

            + Interactuar con el lector de tarjeta (corrompiendo el sigueinte programa)
            + Temporizadores y alarmas para evitar ciclos infinitos.

        + Estas medidas de proteccion requieren **modificacion del hardware**

        ### Sistemas en lotes con spool (bobina,carrete)

        + Spool o Simultaneous Peripheral Operations On-Line
        + Cintas magneticas
        + Carga intermedi de tarjeta a cinta
        + Resultados a cinta para posterior impresion
        + Liberando los trabajos mas lentos
        + Empleo de equipos perifericos especializados

        ### Sistemas multiproceso

        + Diferentes etapas en la vida de un proceso: limitado por CPU, limitador por E/S.
        + Para maximizar el uso de los recursos, ejecutar simultaneamente varios proceso:
            + Cambios fuertes en el hardware
            + Proteccion de recuros-Espacio de memoria
            + Recursos estrictamente secuenciales requieren bloqueos para ofrecer acceso exclusivo
            + El monitor de ejecucion en el CPU es invocado con mucha mayor frecuencia por los temporizadores
                + **Cambios de contexto** al entrar/salir al CPU
            + Interracion con el equipo: Se mantiene modelo en lotes
        
        ### Sistemas de tiempo (CPU) compartido

        + 1960: Sistemas interactivos y **multiusuarios**
        + Manejo de terminales para la interaccion
        + Abstracciones de almacenamiento: Archivos, directorios en disco
        + Ventajas al programador:
            + Interaccion directa con el equipo
            + Edicion interactiva
            + Compilacion parcial
            + Ejecucion inmediata
            + Bibliotecas del sistema
        + Complejidad tecnica
            + Requisito de multiples **cambios de contexto** por segundo
        
    ## Tipos de multitarea segun el modo de acceso al CPU

    + **Cooperativa** o no apropiativa del CPU: Cada proceso tiene control del CPU hasta que efectua una llamada
    al SO para que pueda tomar el control.

    + **Preventiva** o apropiativa del CPU: El reloj del sistema interrumpe la ejecucion de cada proceso transfiriendo
    forzosamente el control al sistema operativo.


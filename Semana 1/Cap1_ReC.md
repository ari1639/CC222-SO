# A Resumen teorico
## 0 Vocabulario:


## 1.1 What Operating Systems Do

Un computador se divide en cuatro componentes: hardware (CPU,memoria,E/S), sistema operativo, programas de aplicacion y usuario.

- Definicion: Un so es un software que gestiona el hardware de un computador, ofrece una base para los programas de
aplicacion y actual como intermediario entre el usuario y el hardware.

- Analogia: Un SO es como un gobierno: por si mismo no realiza ninguna funcion util; solo crea el entorno donde 
otros programas hacen trabajo util.

+ ### 1.1.1 Vista del usuario

Depende de la interzas:

- PC/laptop (un usuario monopoliza recursos): El SO diseña sobretodo para ***facilidad de uso***, con algo de atencion al
rendimiento y la seguridad, y ***ninguna utilizacion de recursos***.

- Moviles (pantalla tactil, voz como Siri).

- Sistemas embebidos (autos,electrodomesticos): Casi sin vista de usuario; opera sin intervencion.

- ### 1.1.2 Vista del Sistema

Dos perspectivas:

- Aisgnador de recursos (resource allocator): Decide como repatir CPU, memoria, alamcenamiento y E/S entre peticiones
en conflicto, de forma eficiente y justa.

- Programa de control (control program): Gestiona la ejecucion de programas de usuario para evitar errores y usos 
indebidos, con enfasis en el control de dispositivos E/S.

- ### 1.1.3 Definicion de SO

No existe una definicion universalmente aceptada. La mas comun es : ***EL so es el unico programa que se ejecuta todo el tiempo, el kernel***.
Ademas existen:

- Programas del sistema: Asociados al SO pero no necesariamente parte del kernel.

- Programas de aplicacion: todo lo demas.

En moviles aparece el **middleware**: Marcos de software que ofrecen servicio adicionales a los desarrolladores en iOS y 
android. En resumen el so incluye el kernel, middleware y otros programas del sistema.

> Casi todo el codigo corre sobre un SO; entenderlo permite programar de forma correcta, eficiente y segura.

 ## 1.2 Computer-System Organization

Un computador moderno tiene una o mas CPU y varios **controladores de dispositivos** conectados por un bus comun 
con acceso a  memoria compartida.

- Cada controlador gestiona un tipo de dispositivo, tiene **bufer local** y **registros de proposito especial**, y mueve
datos entre el periferico y su bufer.

- El so tiene un **device driver** por controlador, que le da al resto del SO una interfaz uniforme.

- CPU y controladores se ejecutan en paralelo compiten por ciclos de memoria; un **controlador de memoria** sincroniza el acceso.

    ### 1.2.1 Interrupciones

    Flujo de una E/S :

    - El driver carga los registros del controlador.

    - El contorlador examina los registros y decide la accion.

    - Transifere los datos del dispositivo a su bufer local.

    - Al terminar, avisa al driver mediante una interrupcion.

    - El driver devuelve el control al SO.

    #### Mecanimo basico:

    - El hardware activa una señal en la **Interrupt-reques line**, que la CPU revisa depues de ejecutar cada instruccion.

    - La CPU lee el numero de interrupcion, lo usa como indice de vector de interrupciones y salta a la rutina de servicio (ISR).

    - El hanlder **guarda el estado** que va a modificar, determina la causa, procesa, **restaura el estado** y 
    ejecuta return from interrupt.

    - Terminologia: el controlador **genera (raise)** la interrupcion, la CPU **la captura(catch)** y la despacha,
    y el handler la **limpia(clear)** atendiendo el dispositivo.

    > Por que un vector y no una rutina generica: Las interrupciones son muy frecuentes; una tabal de punteros permite llamar
    a la rutina especifica de forma directa y rapida. El vector suele estar en memor baja(las peimeras 100 posiciones). 
    Windows y UNIX lo despachan asi.

    ##### Caracteristicas en un SO moderno:

    - Poder **diferir** el manejo durante procesamiento critico.

    - Despacho eficiente al handler correcto.

    - Interrupciones multinivel.

        ##### Detalles que suelen evaluarse:

    - Dos lineas: **No enmascarable** (errores irrecuperables) y **enmascarable** (la CPU puede desactivarla antes de
    secuencias criticas; la usan los contorladores).

    - **Interrupt chaining**: Hay mas dispositivos que posiciones del vector; cada elemento apunta  a una **lista** de handlers
    que se llaman uno a uno hasta que alguno atiende. Es un compromiso entre una tabla enrome y un unico handler ineficiente.

    - En Intel: Eventos **0-31 no enmascarables** (errores p,ej. 0=divide error, 14= page falut); **32-255 enmascarables**(devices).

    -Los **niveles de prioridad** permiten posponer las de baja prioridad sin enmascarar todas y que una de alta propridad expropie a una de baja.

    ### 1.2.2 Estructura de almacenamiento

    - La CPU solo carga instrucciones desde la memoria; los programas deben estar en memoria principal (**RAM**).

    - **Bootstrap program**: Primer programa al encender; no puede estar en RAM (volatil), asi que reside en **firmware(EEPROM)**
    , no volatil, de baja velocidad y de escritura proco frecuente.

    - **Unidades**: bit; byte=8 bits, **word**=unidad nativa de la arquitectura. KB=1024B. Las redes se miden en **bits**.

    - **Instrucciones load/store**: Mueven datos entre memoria y registros: La CPU ademas carga instrucciones desde la direccion
    del **program counter**.

    - **Ciclo de instruccion**: Fetch (a registro de instruccion)->decode->fetch de operandos->ejecutar->posible store del
    resultado. La memoria solo v euna **secuencia de direcciones**, no sabe como se generan ni si son instrucciones o datos.

    - La memoria principal no puede ser permanente porque es **demasiado pequeña** y es **volatil**. De ahi el 
    **almacenamiento secudario** .

    - **Almacenamiento terciario**: Muy lento y grande, para respaldos.

    - Jerarquia: registros->cache->MP->NVM->HDD->opticos->cintas. Hacia abajo mayor capacidad, menor velocidad y menor costo por bit.

        + Los primero cuatro niveles usan semiconductores. Volatil: registros, cache, memoria. No volatil: NVM en adelante.

        + **Primario** (registros-memoria), **secundario** (NVM,HDD), **terciario** (opticos, cintas).

    - **Caches**: Se instalan dond ehay gran disparidad de tiempo de acceso o de tasa de transferencia entre dos coponentes.

    ### 1.2.3 Estructura E/S

    - Gran parte del codigo del SO gestiona E/S (importancia para fiabilidad y rendimiento, y variedad de dispositivos).

    - La E/S por interrupciones sirve para pocos datos, pero tiene **alto overhead** en transferencias masvias (como NVS).

    - **DMA**: Tras configurar buferes, punteors y contadores, el controlador transfiere un **bloque completo** directo entre
    el bufer del dispositivo y memoria **sin la CPU**. Se genera **una interrupcion por bloque** (en vez de una por byte).

    - Sistemas de gamma alta usan **switch** en vez de bus: varios componetnes se comunican a la vez; DMA es aun mas eficaz.

 ## 1.3 Computer-System Architecture

+ EL PEPEPEPEPEPPE

    ### 1.3.1 SIstemas de un procesador

    Una CPU con un solo core (el componente que ejecuta instrucciones y tiene registros). Existen **procesadores de proposito especial**
    (disco,teclado,graficos) con conjunto limitado de instrucciones que **no ejecutan procesos**. Su uso **no convierte** el
    sistema en un multiprocesador.

    ### 1.3.2 Sistemas Multiprocesador

    - Ventaja principa: **mayor throughput**. El speed-up con N procesadores es **menor que N** por el overhead de cooperacion
    y la contencion de recursos compartidos.

    - SMP (symmetric multiprocessing): Cada procesador pa ejecuta todas las tareas (SO y procesos de usuario). Cada CPU tiene sus
    **registros y cache local**, comparten la memoria fisica por el bus. Permite que eN procesos corran a la vez con N CPU, pero
    una CPU puede estar ociosa mientras que otra esta sobrecargada; se mitiga compartiendo estructuras.

    - **Multicore**: Varios cores en un mismo chip; la comunicacion de un chip es mas rapida y consume menos energia. Cada core
    tiene sus registros cache **L1**, y suele haber una **L2 compartida** en el chip. Un procesador de N cores parece al SO como
    N CPU estanar.

    - CPU = hardware que ejecuta instrucciones, procesador = chip con una o mas CPU, core = unidad basica de computo, 
    multicore = varios cores en la misma CPU, multiprocesador = varios procesadores.

    - Limite de escalabilidad: Al añadir demasiada CPU, la contencion del bus se vuelve cuello de botella y el rendimiento cae.

- ### 1.3.3 Sistemas en cluster.


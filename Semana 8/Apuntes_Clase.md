# Clase: Entrada/Salida

**Curso:** Sistemas Operativos
**Referencias:** Silberschatz (cap. 11 *Mass-Storage Structure* y cap. 12 *I/O Systems*) y apuntes del profesor (00 y 01 Entrada/Salida, basados en Carretero)

> **Aviso de alcance.** El capítulo 11 de Silberschatz (10.ª ed.) trata sobre discos, planificación de disco, formateo y RAID. Dispositivos, interrupciones, DMA, buffering y spooling están en el **capítulo 12**. El profe mezcla ambos, así que esta clase cubre los dos. Los PDFs de los caps. 11 y 12 no están en el proyecto, por lo que esta clase se basa en los apuntes del profe y en el contenido conocido del libro.

---

## Índice

1. [¿Para qué existe el sistema de E/S?](#1-para-qué-existe-el-sistema-de-es)
2. [Hardware de E/S](#2-hardware-de-es)
3. [Software de E/S: las capas](#3-software-de-es-las-capas)
4. [Estructura física del disco](#4-estructura-física-del-disco)
5. [Planificación de disco](#5-planificación-de-disco-silberschatz-112)
6. [Formateo de discos](#6-formateo-de-discos)
7. [Almacenamiento terciario y RAID](#7-almacenamiento-terciario-y-raid)
8. [El reloj](#8-el-reloj)
9. [Linux, Windows y POSIX](#9-linux-windows-y-posix)
10. [Práctica](#10-práctica)

---

## 1. ¿Para qué existe el sistema de E/S?

El **sistema de E/S** es la parte del SO que da una **visión lógica simplificada** de los dispositivos y **oculta sus detalles físicos**. Un programa dice "lee este archivo" sin saber si debajo hay un disco, un SSD o una red.

Tiene dos problemas de fondo:

- Los dispositivos son muy lentos comparados con la CPU, así que la E/S es el **cuello de botella** del sistema.
- Hay muchísimos tipos de dispositivos, y el SO debe poder añadir nuevos sin rehacerse.

Por eso el sistema de E/S persigue cuatro objetivos:

1. Facilitar el manejo de los dispositivos.
2. Optimizar la E/S.
3. Ofrecer dispositivos virtuales.
4. Permitir conectar dispositivos nuevos.

**Jerarquía de almacenamiento.** Es la clasificación de la memoria según velocidad, capacidad y costo. Cuanto más abajo, más grande, más barato y más lento.

| Nivel | Tipo | Acceso (diapositiva) |
|---|---|---|
| Registros | Primario, volátil | 10–60 ns |
| RAM | Primario, volátil | |
| Disco (HDD/SSD) | Secundario, no volátil | 20–70 ms |
| Cintas, ópticos | Terciario | 150–500 ms |

La RAM es **volátil**: pierde su contenido sin energía. Por eso todo lo permanente baja al disco.

---

## 2. Hardware de E/S

### 2.1 Dispositivos de bloque y de carácter

Esta clasificación sale siempre.

| Tipo | Cómo maneja la información | Ejemplos |
|---|---|---|
| **Por bloques** | Unidades de tamaño fijo (bloques), con acceso a un bloque concreto | Discos, cintas |
| **Por caracteres** | Flujo lineal de caracteres, sin estructura de bloque ni tamaño fijo | Teclado, pantalla, impresora, módem, tarjeta de red |

### 2.2 Controlador, driver y puertos

**Controlador (controller).** Es la parte **electrónica** del dispositivo. Controla en detalle la E/S: inicio, flujo de datos y fin. Un controlador puede manejar uno o varios dispositivos. Sus funciones son:

- Transferir información entre la RAM y el periférico.
- Sincronizar la velocidad del procesador con la del periférico.
- Detectar errores de acceso.

El controlador se comunica con el SO mediante **registros** en tres "puertos":

- **Control:** recibe la orden.
- **Estado:** indica cómo fue la orden, con un código.
- **Datos:** entrada y salida.

**Driver (manejador, gestor del periférico).** Es **software** que complementa al SO. Traduce las peticiones lógicas ("leer bloque 100") a órdenes concretas para ese controlador, y las respuestas del dispositivo de vuelta al SO.

> El controlador es **hardware** y el driver es **software**. Esta confusión es muy común en exámenes.

La cadena completa de una operación es:

```
Proceso ↔ Rutinas de E/S del SO ↔ Driver ↔ Controlador ↔ Periférico físico
```

### 2.3 Tres formas de hacer E/S

**Polling (espera activa).** La CPU pregunta una y otra vez al registro de estado "¿ya terminaste?". Es simple, pero desperdicia CPU, igual que el *busy waiting* del capítulo 6.

**Interrupciones.** La CPU lanza la orden y se dedica a otra cosa. Cuando el dispositivo termina, envía una señal (interrupción) y la CPU ejecuta el *manejador de interrupción* y luego retoma su trabajo. Sirve bien para poco volumen de datos, pero con transferencias masivas genera una interrupción por byte y satura a la CPU.

**DMA (Direct Memory Access).** Es un dispositivo auxiliar que permite a dispositivos masivos (discos, tarjetas gráficas, tarjetas de sonido) transferir **grandes bloques directamente a la RAM sin pasar por la CPU**. La CPU solo configura el DMA (dirección en RAM, cantidad de bytes, sentido) y sigue trabajando. El DMA genera **una sola interrupción al terminar el bloque**, en lugar de una por byte.

| | Quién mueve los datos | CPU durante la transferencia | Ideal para |
|---|---|---|---|
| Polling | CPU | Ocupada preguntando | Dispositivos rapidísimos y operaciones cortas |
| Interrupciones | CPU | Libre, pero interrumpida por cada dato | Poco volumen (teclado) |
| DMA | Controlador DMA | Libre | Volumen masivo (disco) |

---

## 3. Software de E/S: las capas

El software de E/S se organiza en capas. Cada capa usa solo la inmediata inferior.

| Capa | Qué hace |
|---|---|
| **1. Programa de usuario** | Hace la petición. El SO **bloquea** al proceso y llama al gestor del dispositivo. |
| **2. SW independiente del dispositivo** | Interfaz común. Hace nombrado, protección, asignación, errores y planificación. |
| **3. Organización física** | Usa las particularidades de cada periférico. Hace caché de disco y convierte direcciones lógicas a físicas. |
| **4. Driver** | Genera las órdenes concretas (patrones de bits) y atiende las interrupciones. En la interrupción final el SO pone el proceso en *ready*. |
| **5. Hardware** | Controlador y dispositivo. |

### 3.1 SW independiente del dispositivo

Esta capa ejecuta las funciones comunes a **todos** los dispositivos mediante una interfaz común. Eso permite que `read()` funcione igual sobre un disco, un teclado o un archivo.

- **Nombrado.** Traduce el nombre simbólico del archivo a identificativos del sistema. En UNIX los dispositivos aparecen como archivos especiales (`/dev/hda`, `/dev/rmt0`).
- **Protección y control de acceso.** Contraseña y permisos.
- **Asignación y liberación** de dispositivos no compartibles.
- **Almacenamiento intermedio** en memoria del SO (buffering).
- **Planificación de la E/S** y **gestión de errores**.

### 3.2 Manejador de interrupción vs. manejador de dispositivo

- El **manejador de interrupción** trata la interrupción del controlador y avisa al manejador de dispositivo.
- El **manejador de dispositivo (driver)** hace lo siguiente:
  1. Acepta peticiones de la capa superior.
  2. Las traduce al formato del controlador.
  3. **Planifica** el acceso.
  4. Envía las órdenes al controlador.
  5. Espera (se bloquea) hasta la interrupción.
  6. Lee el registro de estado.
  7. Si hay error, **reintenta** o prepara una respuesta de error.
  8. Si no hay error, opera sobre los datos y contesta a la petición.

### 3.3 Servicios del subsistema de E/S del núcleo

Estos son los términos de Silberschatz cap. 12 que debes dominar.

**Buffering.** Un *buffer* es una zona de memoria intermedia donde se guardan datos mientras se transfieren. Se usa para tres cosas:

- **Adaptar velocidades** distintas entre productor y consumidor.
- **Adaptar tamaños de transferencia** (por ejemplo, de bloques a bytes).
- Dar **semántica de copia**: lo que el usuario escribe se copia al buffer, y el usuario puede modificar su memoria sin afectar la escritura pendiente.

**Caché.** Es una copia de datos en memoria más rápida. Se distingue del buffer en que el buffer puede contener la *única* copia del dato, mientras que la caché guarda una copia de algo que está en otro lado. Dos tipos aparecen en los apuntes:

- **Caché de disco en la RAM:** bloques de disco, reemplazo generalmente **LRU** y lecturas anticipadas por el principio de **localidad de referencias** (si acabas de leer el bloque *n*, probablemente leerás el *n+1*).
- **Caché en el controlador de disco:** guarda pistas enteras en la memoria interna del controlador.

**Spooling.** Es una cola en disco para un dispositivo que solo atiende a un trabajo a la vez. El ejemplo clásico es la impresora: los documentos de varios procesos se encolan en disco y se imprimen uno por uno. Así el dispositivo **no compartible** se comporta como uno **virtual y compartido**.

**Planificación de E/S.** Es decidir en qué orden se atienden las peticiones pendientes de un dispositivo. En disco es crítica (sección 5).

**Gestión de errores y protección.** Los errores pueden ser transitorios (reintento) o permanentes. Las instrucciones de E/S son **privilegiadas**, es decir, solo el kernel las ejecuta, y el usuario accede a la E/S siempre mediante llamadas al sistema.

**Mecanismos de incremento de prestaciones** (lista del profe):

- Acceso directo a la RAM (DMA).
- Caché de disco para extender la RAM.
- Caché en el controlador de disco.
- Solapamiento de búsquedas y transferencias.

---

## 4. Estructura física del disco

### 4.1 Geometría

Un disco tiene **platos** con **caras**, cada cara con **pistas** (círculos concéntricos), y cada pista dividida en **sectores**. El conjunto de pistas del mismo radio en todas las caras forma un **cilindro**.

Cada **sector** tiene tres partes:

| Parte | Contenido |
|---|---|
| **Cabecera** | Número de sector |
| **Área de datos** | 256, 512 o 1024 bytes |
| **Apéndice (CRC)** | Código de detección y corrección de errores, calculado cada vez que se lee o escribe el sector |

La cabecera y el CRC son para el controlador y el usuario no las ve.

Características físicas de los sistemas de disco:

- **Caras:** simple o doble.
- **Platos:** uno o múltiples.
- **Portabilidad:** extraíble o no.
- **Cabezal:** fijo (uno por pista) o móvil (uno por superficie).
- **Mecanismo del cabezal:** contacto (disquetes), hueco fijo, o hueco aerodinámico (discos Winchester).

### 4.2 Capacidad y tiempo de acceso

```
Capacidad = N.º caras × N.º pistas × N.º sectores × tamaño de sector

Tiempo de acceso = espera + posicionamiento (seek) + latencia + transferencia
```

- **Posicionamiento (seek):** mover el cabezal hasta el cilindro. Típico 5–10 ms, y **0 en cabezales fijos**.
- **Latencia rotacional:** esperar a que el sector pase bajo el cabezal. Típico 3–5 ms.
- **Transferencia:** copiar los datos entre dispositivo y memoria.

> **Ojo:** en el glosario del profe "tiempo de latencia" es el tiempo desde una solicitud hasta que se empieza a entregar. En la parte de discos, "latencia" es la **rotacional**. En el examen usa la definición según el contexto.

**El SO solo puede influir en el posicionamiento**, reordenando las peticiones. La latencia depende de las RPM y el SO no la controla. Esa es la razón de ser de los algoritmos de la sección 5.

### 4.3 Ejemplo resuelto (Seagate de la lámina 34)

Datos: 1023 cilindros, 256 cabezas, 83 sectores, 7200 RPM, 512 B por sector.

- **Capacidad:** 1023 × 256 × 83 × 512 ≈ 11,13·10⁹ bytes ≈ 10,4 GiB. La lámina dice 10,2 GB, y una diferencia así es normal por redondeos y unidades.
- **Latencia rotacional media:** una vuelta dura 60/7200 s = 8,33 ms. En promedio se espera media vuelta: **4,16 ms**, que coincide con la lámina.

### 4.4 Intercalado de sectores

El **intercalado (entrelazado)** numera los sectores de forma **no consecutiva** para dar tiempo al controlador a procesar un sector antes de que pase el siguiente.

Con 8 sectores y **factor 2**, el orden físico sería `0, 4, 1, 5, 2, 6, 3, 7`. El dibujo de la lámina 33 muestra `0, 3, 6, 1, 4, 7, 2, 5`, que corresponde a factor 3. Consúltalo con el profe porque puede preguntarlo. Hoy el intercalado está casi en desuso porque los controladores tienen buffers de pista.

Otras observaciones de la lámina 32:

- En discos modernos el número de sectores **varía de una pista a otra**, con más sectores en las pistas externas.
- Los **controladores inteligentes** que manejan varios discos permiten **búsquedas solapadas**: mientras un disco mueve el cabezal, otro transfiere.

---

## 5. Planificación de disco (Silberschatz 11.2)

Hay que atender varias peticiones pendientes y el orden afecta al total de cilindros que recorre el cabezal. Usaremos el ejemplo clásico del libro:

- Disco con cilindros 0–199.
- Cola de peticiones: **98, 183, 37, 122, 14, 124, 65, 67**.
- Cabezal inicial en **53**.

**FCFS.** Se atiende en orden de llegada. Es justo, pero ineficiente.

```
53→98→183→37→122→14→124→65→67
= 45+85+146+85+108+110+59+2 = 640 cilindros
```

**SSTF (Shortest Seek Time First).** Se atiende la petición más cercana al cabezal. Es parecido a SJF y tiene el mismo defecto: puede provocar **inanición** de las peticiones lejanas.

```
53→65→67→37→14→98→122→124→183 = 236
```

**SCAN (algoritmo del ascensor).** El cabezal barre en un sentido hasta el extremo del disco, atendiendo lo que encuentra, y luego invierte. Hacia el cilindro 0 primero:

```
53→37→14→0→65→67→98→122→124→183 = 236
```

**LOOK.** Es como SCAN, pero el cabezal solo llega hasta la última petición en cada sentido, sin ir hasta el extremo:

```
53→37→14→65→67→98→122→124→183 = 208
```

**C-SCAN (SCAN circular).** Barre solo en un sentido. Al llegar al final regresa al otro extremo **sin atender** y vuelve a barrer. Esto da un tiempo de espera más uniforme. Hacia arriba: 53→…→183→199 (146), retorno a 0 (199), y 0→14→37 (37), total 382 si se cuenta el retorno. **C-LOOK** hace lo mismo pero sin ir a los extremos.

| Algoritmo | Total | Idea | Riesgo |
|---|---|---|---|
| FCFS | 640 | Orden de llegada | Mucho recorrido |
| SSTF | 236 | Más cercano | Inanición |
| SCAN | 236 | Ascensor | Espera desigual en extremos |
| LOOK | 208 | Ascensor sin ir a los extremos | |
| C-SCAN / C-LOOK | 382 (C-SCAN contando retorno) | Barrido unidireccional | Retorno sin atender |

**Cuál elegir.** SCAN y C-SCAN rinden mejor con carga alta, porque no hay inanición. Además el rendimiento depende de la **ubicación de los archivos**, y el algoritmo debería poder reemplazarse como módulo independiente.

**Nota para SSD:** las memorias no volátiles (NVM) no tienen cabezal, así que no sufren posicionamiento. Basta con FCFS, y el rendimiento depende de cómo se manejan las escrituras.

---

## 6. Formateo de discos

Hay **tres fases**, y el examen suele pedir el orden y qué hace cada una.

### 6.1 Formateo físico (bajo nivel)

Divide el disco en sectores y crea la estructura de cada sector (cabecera, datos, CRC) para que el controlador pueda leer y escribir. Normalmente lo hace el **fabricante**. En UNIX: `fdformat`.

### 6.2 Particiones

**Partición (volumen):** porción **contigua** de sectores del disco. Las hay primarias, una extendida y una **activa (de arranque)**, que permite arrancar un SO.

La **tabla de particiones** guarda la distribución lógica del disco y está en el **sector 0** (primer sector de la primera pista del cilindro más externo). El `fdisk /dev/hda` de la lámina 38 muestra, por ejemplo:

| Dispositivo | Tipo | Id |
|---|---|---|
| hda1 | Linux swap | 82 |
| hda2 | Linux extended | 85 |
| hda5, hda6, hda7 | Linux | 83 |

### 6.3 Formateo lógico

Crea un **sistema de archivos (SF)** dentro de la partición. En Windows se usa `format`, en UNIX `mkfs`. Sus tareas son:

1. Construir el **bloque de carga (sector de arranque)**.
2. Crear la **estructura lógica del SF**.
3. Crear la **lista de bloques defectuosos**.
4. Crear la **lista de bloques de repuesto**.

**Bloque de carga.** Contiene información de la partición y el **programa cargador del SO**: iniciación básica del hardware más un bucle que carga el SO en memoria, y al terminar salta a la dirección del núcleo.

**Estructura lógica de un SF con inodos** (lámina 42), en orden:

1. Bloque de carga
2. **Superbloque** (información del SF)
3. **Mapa de bits de bloques libres**
4. **Mapa de bits de inodos**
5. **Bloques de inodos**
6. **Bloques de datos** (de directorio, de fichero, de indirección y libres)

Un **mapa de bits** usa 1 bit por recurso (libre/ocupado), lo que lo hace muy compacto (lo viste en el capítulo 1).

**Bloques defectuosos.** Un bloque es defectuoso si alguno de sus sectores lo es, y se detecta por la paridad/CRC. Se marca como **ocupado** y no se libera nunca. Los **bloques de repuesto** permiten sustituir un bloque que falle durante la vida del dispositivo.

**Dos significados de "bloque".** El profe los distingue:

1. Unidad mínima de transmisión, con capacidad potencia de 2.
2. Conjunto de sectores físicamente consecutivos, con capacidad variable.

---

## 7. Almacenamiento terciario y RAID

**Terciario.** Es de alta capacidad, bajo costo y más lento, y se usa para datos que no se necesitan de inmediato. Incluye disquetes, ZIP/JAZZ, discos magneto-ópticos, CD/DVD y **cintas magnéticas**. Las cintas son ideales para respaldos y almacenamiento masivo, y pueden manejarse con robots cambiadores.

Con `tar` en UNIX:

| Comando | Qué hace |
|---|---|
| `tar -cvf /dev/rmt0 /usr/castano` | Copia **global** |
| `tar -uvf /dev/rmt0 /usr/castano` | Copia **incremental** (solo lo nuevo o modificado) |
| `tar -tvf /dev/rmt0` | Lista el contenido |
| `tar -xvf /dev/rmt0` | Extrae la información |

**RAID (Redundant Array of Independent Disks).** Es un conjunto de discos que trabajan como uno solo para ganar **rendimiento** (en paralelo) y/o **fiabilidad** (con redundancia). El profe lo menciona como función de "alto nivel" de la organización física. Los niveles más típicos:

- **RAID 0 (striping):** reparte datos entre discos, rápido y sin redundancia.
- **RAID 1 (espejo):** copia exacta, tolera la caída de un disco.
- **RAID 5:** reparte datos y paridad, tolera un fallo.

---

## 8. El reloj

Tiene tres acepciones: reloj del procesador, reloj del sistema (mantiene fecha y hora) y **reloj temporizador** (activa periódicamente al SO). Funciona como dispositivo de E/S porque usa registros de E/S e interrupciones.

**Hardware.** Un circuito temporizador genera una señal periódica (**tic**) conectada a una interrupción de **alta prioridad**, con frecuencia programable. El **reloj CMOS** (con batería) conserva la fecha con la máquina apagada y el SO lo consulta al arrancar.

**Frecuencia.** Si es demasiado alta, hay sobrecarga por interrupciones. Si es demasiado baja, hay poca precisión. Lo típico es 100 Hz, es decir, un tic cada 10 ms. La rutina de interrupción debe ser **mínima**: lo urgente dentro, el resto después. Esto conecta con `HZ` y `jiffies` del capítulo 1.

**Funciones del manejador de reloj:**

- **Fecha y hora.** UNIX cuenta desde 1-1-1970, Windows desde 1-1-1601, y el SO guarda en **UTC**.
- **Temporizadores.** Lista con plazo restante en tics y función a ejecutar.
- **Contabilidad** de CPU por proceso (distinguiendo usuario y sistema).
- **Apoyo a la planificación.** Round-Robin descuenta la rodaja en cada tic, y los algoritmos de prioridad recalculan prioridades.

---

## 9. Linux, Windows y POSIX

**Linux.** El gestor de ficheros se apoya en la **caché de buffers de bloques**. Debajo están los dispositivos por caracteres y por bloques, y luego los drivers, sobre el control del HW.

**Windows NT/2K.** El **gestor de E/S** agrupa gestor de caché, controladores del SF, controladores de red y controladores de dispositivos HW.

**Llamadas POSIX de las láminas:**

| Llamada | Para qué |
|---|---|
| `time(&t)` | Segundos desde 1-1-1970 (con `localtime` se convierte a fecha) |
| `stime(&t)` | Fija la hora (solo superusuario) |
| `alarm(n)` | Envía `SIGALRM` al proceso tras n segundos |
| `times(&info)` | Tiempos de usuario/sistema del proceso e hijos; se hacen dos llamadas y se resta |
| `ioctl(fd, req, arg)` | Operaciones específicas sobre un dispositivo (no definida en POSIX) |

**POSIX** (Portable Operating System Interface) es una familia de estándares IEEE que facilita la portabilidad entre SO tipo UNIX.

---

## 10. Práctica

### Ejercicio 1

Un disco tiene 8 caras, 5000 pistas por cara, 200 sectores por pista y sectores de 512 B. Gira a 10 000 RPM y su seek medio es 6 ms. Halla la capacidad y el tiempo medio de acceso a un sector (sin espera ni transferencia).

<details>
<summary>Solución</summary>

- Capacidad = 8 × 5000 × 200 × 512 = 4 096 000 000 B ≈ **4,1 GB**.
- Una vuelta = 60 / 10 000 = 6 ms, así que latencia media = **3 ms**.
- Acceso = 6 + 3 = **9 ms**.

</details>

### Ejercicio 2

Con cabezal en 100, cola 30, 150, 60, 180, 10, y disco de 0–199. Calcula el recorrido de FCFS, SSTF y LOOK (inicialmente hacia arriba).

<details>
<summary>Solución</summary>

- **FCFS:** 100→30→150→60→180→10 = 70+120+90+120+170 = **570**.
- **SSTF:** 100→60→30→10→150→180 = 40+30+20+140+30 = **260**.
- **LOOK hacia arriba:** 100→150→180→60→30→10 = 50+30+120+30+20 = **250**.

</details>

### Preguntas de examen frecuentes

1. Diferencia entre controlador y driver.
2. Cuándo conviene DMA y qué ventaja tiene sobre interrupciones.
3. Qué hace cada capa del software de E/S.
4. Diferencia entre buffer, caché y spooling.
5. Qué tiempos componen el acceso a disco y cuál puede mejorar el SO.
6. Orden y propósito de formateo físico, particiones y formateo lógico.
7. Por qué SSTF causa inanición y cómo lo resuelve SCAN.
8. Por qué la rutina de interrupción del reloj debe ser corta.


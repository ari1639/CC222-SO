# Guía de estudio: Semáforos + Gestión de almacenamiento (E/S)

Sistemas Operativos, UNI. Basada en los apuntes del profesor (01Semáforos, 00GestionAlmacenamiento) y Silberschatz cap. 11 y 12.

Cada término nuevo se explica en un párrafo aparte la primera vez que aparece.

---

# PARTE 1: SEMÁFOROS

## 1.1 El problema de fondo: la condición de carrera

**Proceso e hilo concurrente:** varios programas (o hilos) corren "al mismo tiempo" (o intercalándose tan rápido que parece), y a veces comparten variables en memoria.

**Condición de carrera (race condition):** ocurre cuando varios procesos leen y modifican el mismo dato a la vez, y el resultado final depende del orden exacto en que se ejecutaron.

Ejemplo clásico: una variable `count = 5`. El productor hace `count++` y el consumidor `count--`. Lo que parece una sola instrucción en realidad son tres en el procesador:

```
count++                      count--
r1 = count                   r2 = count
r1 = r1 + 1                  r2 = r2 - 1
count = r1                   count = r2
```

Si se intercalan así:

| Paso | Quién | Acción | Resultado |
|---|---|---|---|
| 1 | Productor | r1 = count | r1 = 5 |
| 2 | Productor | r1 = r1 + 1 | r1 = 6 |
| 3 | Consumidor | r2 = count | r2 = 5 |
| 4 | Consumidor | r2 = r2 − 1 | r2 = 4 |
| 5 | Productor | count = r1 | count = 6 |
| 6 | Consumidor | count = r2 | **count = 4** |

El resultado correcto era 5 y quedó en 4. Por eso necesitamos que **solo uno a la vez** toque ese dato. La parte del código que toca el dato compartido se llama **sección crítica**.

## 1.2 La espera activa

**Espera activa (busy waiting):** un proceso que espera algo dando vueltas en un `while` que consume CPU sin hacer nada útil. Ejemplo: `while (buffer_lleno) ;`. Es como quedarte parado frente a la puerta preguntando "¿ya abrieron? ¿ya abrieron?" mil veces por segundo.

Lo ideal es que el proceso **se duerma** (se bloquee) y alguien lo despierte cuando pueda continuar. Eso lo logra el semáforo.

## 1.3 ¿Qué es un semáforo?

**Semáforo:** una variable entera especial `s` que solo se toca con dos operaciones **atómicas** (indivisibles, nadie las interrumpe a la mitad):

- **wait(s)** (también llamada P): quiero entrar o consumir un permiso.
  ```
  s--
  si s < 0  →  este proceso se BLOQUEA (se duerme en la cola del semáforo)
  ```
- **post(s)** (también llamada signal o V): libero o doy un permiso.
  ```
  s++
  si s <= 0 →  se DESBLOQUEA a otro proceso que estaba dormido
  ```

**Cómo leer el valor de s:**
- `s > 0`: hay `s` permisos disponibles.
- `s = 0`: no hay permisos, el siguiente que haga wait se duerme.
- `s < 0`: hay `|s|` procesos dormidos esperando.

Es como un estacionamiento con `s` espacios libres. wait = entro (si no hay espacio, espero en la puerta). post = salgo y libero un espacio (si había alguien esperando, entra).

Los apuntes dicen que el semáforo sirve para **dos usos**:
1. **Eliminar la condición de carrera** (exclusión mutua: solo uno en la sección crítica).
2. **Eliminar la espera activa** (sincronización: "espera a que haya algo que consumir" sin gastar CPU).

## 1.4 El problema Productor-Consumidor con buffer circular

**Buffer:** una zona de memoria temporal donde se guardan datos de paso. **Circular:** cuando llegas al final del arreglo, vuelves al inicio (con el operador módulo `%`).

Un **productor** fabrica datos y los pone en el buffer; un **consumidor** los saca. El buffer tiene capacidad **CB**. Hay que cuidar tres cosas:

1. Si el buffer está **lleno**, el productor espera.
2. Si el buffer está **vacío**, el consumidor espera.
3. Los dos no deben tocar el buffer **al mismo tiempo** (condición de carrera).

**Solución: tres semáforos** (los de los apuntes):

| Semáforo | Valor inicial | Para qué sirve |
|---|---|---|
| `scc` | **1** | Condición de carrera. Funciona como "llave": solo uno entra a tocar el buffer. |
| `seaC` | **0** | Espera activa del **C**onsumidor. Cuenta los ítems **disponibles**. Empieza en 0 porque no hay nada que consumir. |
| `seaP` | **CB** | Espera activa del **P**roductor. Cuenta los espacios **libres**. Empieza en CB porque todo está vacío. |

Truco para recordar: `seaP` = espacios libres (el productor los necesita para producir); `seaC` = ítems llenos (el consumidor los necesita para consumir).

**Código (versión limpia de los apuntes):**

```c
// Productor
for (i = 0; i < TR; i++) {
    x = producir();
    sem_wait(&seaP);      // ¿hay espacio libre? si no, me duermo
    sem_wait(&scc);       // pido la llave del buffer
        b[fin] = x;
        fin = (fin + 1) % CB;   // circular
    sem_post(&scc);       // devuelvo la llave
    sem_post(&seaC);      // aviso: hay un ítem más
}

// Consumidor
for (i = 0; i < TR; i++) {
    sem_wait(&seaC);      // ¿hay ítem? si no, me duermo
    sem_wait(&scc);       // pido la llave
        y = b[inicio];
        inicio = (inicio + 1) % CB;
    sem_post(&scc);       // devuelvo la llave
    sem_post(&seaP);      // aviso: hay un espacio libre más
    consumir(y);
}
```

(En los apuntes aparece `fin++` e `inicio++` sin módulo y con typos como `sem_post[&scc]`. La idea es esa, pero un buffer circular real necesita el `% CB`.)

**Por qué funciona:**
- El productor hace wait sobre **espacios libres** y post sobre **ítems**. El consumidor hace lo contrario. Se avisan mutuamente.
- `scc` encierra solo la parte que toca el buffer.

**El orden importa (pregunta típica de examen):** el wait de `seaP`/`seaC` va **antes** que el wait de `scc`. Si fuera al revés, el productor podría agarrar la llave `scc` con el buffer lleno y dormirse con la llave en la mano. El consumidor nunca podría entrar a vaciar el buffer y quedan los dos dormidos para siempre: **interbloqueo (deadlock)**. En cambio, el post de `scc` va antes que los demás posts (soltar la llave rápido).

## 1.5 Simulación a mano (CB = 2)

Estado inicial: `scc=1, seaC=0, seaP=2`.

1. El consumidor llega primero: `wait(seaC)` → seaC = −1 → **se duerme**.
2. El productor produce `a`: `wait(seaP)` → seaP = 1; `wait(scc)` → scc = 0; escribe en b[0]; `post(scc)` → scc = 1; `post(seaC)` → seaC = 0 (era ≤ 0, así que **despierta al consumidor**).
3. El consumidor despierta, toma la llave, lee `a`, `post(seaP)` → seaP = 2.
4. Si el productor produce 2 ítems seguidos sin que consuman: seaP = 0. El tercero hace `wait(seaP)` → −1 → **se duerme** hasta que el consumidor haga `post(seaP)`.

## 1.6 Los 9 requerimientos de bufferCircular2.c

El programa del profesor debe: (1) tener productor y consumidor, (2) tiempos aleatorios de producción/consumo, (3) capacidad CB variable, (4) ráfaga TR variable, (5) mostrar la secuencia Sec en [1, 2·TR], (6) mostrar tiempo de ejecución, (7) mostrar elementos producidos y consumidos, (8) evitar condición de carrera, (9) evitar esperas activas.

Se compila con `gcc bufferCircular2.c -lpthread` (el `-lpthread` enlaza la librería de hilos POSIX). Ejemplo de salida con CB = 4 y TR = 30: la secuencia llega hasta 59, porque hay 30 producciones + 30 consumos = 60 eventos (contando desde 0).

**Casos de prueba:** se prueban valores límite: TR=1 con CB=1, TR=1 con CB=0 (caso inválido, debe manejarse), TR=30 con CB=1 y TR=30 con CB=10. Idea: probar el mínimo, lo raro y lo normal. El profe insiste en que el control de calidad se hace **al depurar**, porque ahí el programador conoce todo el código.

---

# PARTE 2: GESTIÓN DE ALMACENAMIENTO Y E/S

## 2.1 Particiones y volúmenes

**Partición:** un "pedazo" del disco físico. No hay una raya física que las separe; solo **tablas** que dicen "de la dirección X a la Y es la partición 1".

- **Primarias:** las primeras n, cada una con un fin específico.
- **Extendida:** la última, que funciona como "reserva". Se puede subdividir en más particiones, y dentro dejar otra extendida, y así sucesivamente.

**Volumen (lógico):** lo que ves como C:, D:. Es una colección de particiones físicas, que pueden estar en uno o varios discos y no tienen que ser consecutivas. Los datos se guardan en volúmenes.

Ejemplo de los apuntes: el volumen **C** = partición 00 (disco 00, dirección 0000) + partición 01 (disco 00, dirección 0500). El volumen **D** = partición 02 (disco 01, dirección 1000).

## 2.2 Dispositivos de E/S

**E/S (Entrada/Salida):** todo lo que comunica la computadora con el exterior: teclado, disco, red, impresora.

**CPU y velocidad:** el procesador es unas **10⁴ veces más rápido** que una operación de E/S. Por eso la E/S es el **cuello de botella** (el punto más lento que frena todo, como el cuello de una botella).

**Usos de los dispositivos:**
- Interfaz con el usuario: teclado, monitor, ratón.
- Comunicación dentro de la computadora: discos, cintas, sensores.
- Comunicación por red: módems, controladores de línea digital.

**Características que complican organizar la E/S:**

| Característica | Qué significa |
|---|---|
| Velocidad de transferencia | Varía por órdenes de magnitud: teclado ≈ 10 bps, Ethernet Gigabit ≈ 10⁹ bps. |
| Aplicación | El uso del dispositivo afecta el software y las políticas del SO. |
| Complejidad de control | Un disco duro es complejo; una impresora, sencilla. |
| Unidad de transferencia | Flujo de bytes/caracteres (teclado) o **bloques** (disco). |
| Representación de datos | Distintos códigos de carácter y convenciones de paridad. |
| Condiciones de error | Cada dispositivo falla de manera distinta y se reporta distinto. |

**Spooling (ejemplo de la impresora).** Muchos procesos quieren imprimir a la vez, pero la impresora es lenta. Según el profesor:
- **Spooler (físico):** la memoria donde se guardan los archivos de varias impresoras.
- **Spool:** la cola de archivos por imprimir dentro del spooler.
- **Spooling:** el driver (programa controlador) que maneja ese spooler.

## 2.3 Organización de la E/S (visto desde el CPU)

Hay 3 formas de que el CPU haga una E/S. La diferencia clave es **cuánto tiempo pierde el CPU esperando**.

**1. E/S programada.** El proceso le manda un mandato (comando) al módulo de E/S y el CPU hace **espera activa** hasta que termine. Simple pero desperdicia CPU.

**2. E/S dirigida por interrupciones.**

**Interrupción:** una señal que el hardware manda al CPU para decirle "ya terminé, atiéndeme". El CPU para lo que hace, atiende y vuelve.

Aquí el CPU manda el mandato y **sigue ejecutando otras instrucciones** (del mismo proceso si puede, o toma otro proceso si el primero se bloquea). Cuando la E/S termina, el dispositivo **interrumpe** al CPU para que continúe con el proceso que llamó.

**3. DMA (Direct Memory Access, Acceso Directo a Memoria).**

**DMA:** un módulo que mueve datos entre la RAM y el dispositivo **sin pasar por el CPU**. El CPU solo le dice "mueve este bloque de aquí a allá" y se pone a hacer otras cosas. El CPU es interrumpido **solo una vez**, cuando se transfirió el **bloque completo**.

La diferencia con interrupciones simples: con interrupciones se interrumpe por cada carácter/palabra; con DMA, por cada bloque entero. Eso es muchísimo más eficiente para discos.

**Arquitecturas con DMA (Figura 11.3):**
- (a) **Un solo bus, DMA independiente:** el CPU, el DMA, los módulos de E/S y la memoria cuelgan del mismo bus. El DMA es un módulo aparte.
- (b) **Un solo bus, DMA-E/S integrado:** el DMA y la E/S van juntos, y un mismo DMA atiende a varios dispositivos. Menos pasos por el bus.
- (c) **Bus de E/S:** hay un bus del sistema (CPU, DMA, memoria) y un bus de E/S separado donde cuelgan los dispositivos. Se reduce el tráfico en el bus principal.

**Bus:** el conjunto de cables compartidos por donde viajan datos y direcciones entre componentes.

## 2.4 Objetivos de diseño y capas

Se busca **eficiencia** (la E/S es el cuello de botella) y **generalidad** (manejar todos los dispositivos de forma uniforme, para simplificar y evitar errores).

El sistema de E/S se organiza en **capas**; cada una usa los servicios de la de abajo (Figura 11.4):

| Capa | Qué hace |
|---|---|
| **E/S lógica** | Recibe peticiones de alto nivel, busca en tablas la info del dispositivo, verifica contraseñas, controla disponibilidad y responde. |
| **E/S de dispositivo** | Convierte peticiones lógicas en direcciones, bloques o caracteres en buffers y registros. |
| **Planificación y control** | Gestiona la cola de operaciones, maneja interrupciones, recoge el estado y lo informa hacia arriba. Es la capa que **realmente interactúa con el hardware**. |
| **Gestión de directorios** (solo sistema de archivos) | Convierte nombres simbólicos de archivos en identificadores; añade, elimina y reorganiza archivos en un directorio. |
| **Sistema de ficheros** | Maneja la estructura lógica de los archivos y las operaciones abrir, cerrar, leer, escribir. Gestiona derechos de acceso. |
| **Organización física** | Convierte referencias lógicas (archivo, registro) en direcciones físicas del disco (pistas, sectores). Es **análoga** a convertir direcciones virtuales en físicas de RAM con paginación. |

Según el dispositivo cambian las capas: un dispositivo periférico local usa E/S lógica; un puerto de comunicación usa "arquitectura de comunicaciones"; un sistema de archivos usa directorios + ficheros + organización física.

**Resumen de componentes:**

| Actividad | Componente | Tipo |
|---|---|---|
| Planificar | Manejador (driver) | Software |
| Controlar | Controlador | Electrónico (hardware) |
| Almacenamiento temporal | Caché, buffer | Hardware |

**Driver (manejador):** programa del SO que sabe hablar con un dispositivo concreto. **Controlador:** circuito electrónico del dispositivo que ejecuta realmente las órdenes.

## 2.5 Planificación del acceso al disco duro

### Cómo es un disco por dentro

**Pista:** un anillo concéntrico del plato del disco.

**Sector:** un pedacito de una pista, y es la **unidad mínima de lectura/escritura** (lee/escribe y verifica que salió bien).

**Bloque (cluster):** n sectores continuos lógicamente; es la **unidad mínima de transmisión** (se transmite un bloque a la vez).

Para leer un dato el disco hace tres cosas, cada una con su tiempo:

| Tiempo | Qué es |
|---|---|
| **t1** | Espera/selección del disco (espera del dispositivo y del canal). |
| **t2** | **Búsqueda (seek):** el brazo mueve la cabeza hasta la **pista** correcta. Es lo más lento. |
| **t3** | **Retardo rotacional:** esperar a que el **sector** pase bajo la cabeza. En promedio media vuelta. |
| **t4** | **Transferencia** de 1 sector. |

**Tiempo de acceso = t2 + t3.**

### Fórmulas

- n = número de sectores a transferir
- N = número de sectores por pista
- r = velocidad de rotación en revoluciones por segundo

Valores derivados: **t3 = 1/(2r)** (media vuelta), **t4 = 1/(N·r)** (una vuelta dividida entre N sectores).

**Caso más rápido (n sectores continuos):**
```
Tcontinuo = t1 + t2 + t3 + n·t4 = t1 + t2 + 1/(2r) + n/(N·r)
```
Una sola búsqueda, una sola espera rotacional, y luego leo todo seguido.

**Caso más lento (sectores aleatorios):**
```
Taleatorio = t1 + n·( t2 + 1/(2r) + 1/(N·r) )
```
Ahora **cada sector** paga su propia búsqueda y su propia espera.

Ambos son referencias (mínimo y máximo). Experimentalmente con n = 2500: **Taleatorio / Tcontinuo > 300**.

**Ejemplo numérico:** r = 120 rev/s (7200 rpm), N = 500, t2 = 4 ms, n = 2500, ignorando t1.
- 1/(2r) = 4,17 ms; 1/(N·r) = 0,0167 ms
- Tcontinuo = 4 + 4,17 + 2500/60000 s (= 41,7 ms) ≈ **49,8 ms**
- Taleatorio = 2500 · (4 + 4,17 + 0,0167) ≈ **20 458 ms (≈ 20 s)**
- Razón ≈ **410** (mayor que 300)

**Conclusión:** para ir más rápido hay que reducir **t2 + t3**, o sea saltar lo menos posible entre pistas y sectores. De eso se encargan los algoritmos de planificación.

### Algoritmos de planificación (Tabla 11.3)

**A) Selección según el solicitante (n solicitantes):**

| Algoritmo | Idea | Comentario |
|---|---|---|
| **PA** | Planificación aleatoria | Solo para análisis y simulación. |
| **FIFO** | Primero en entrar, primero en salir | El más equitativo (justo). |
| **PRI** | Prioridad por proceso | La planificación está fuera del control del software de disco; no busca optimizar el disco sino otros objetivos del SO. |
| **LIFO** | Último en entrar, primero en salir (pila) | En procesamiento de transacciones, atender al más reciente casi no mueve el brazo (sigue un archivo secuencial). |

**B) Selección según el elemento solicitado (n solicitudes, miran la pista):**

| Algoritmo | Idea | Comentario |
|---|---|---|
| **SSTF** | Primero el de **menor t2** (salto más corto desde la posición actual) | Buena utilización, colas pequeñas. |
| **SCAN** | El brazo recorre el disco en **un sentido**, atendiendo lo que encuentra, y al llegar al final **invierte** (como un ascensor) | Mejor distribución del servicio. |
| **C-SCAN** | Como SCAN pero solo atiende **en un sentido**; al terminar, **regresa rápido** al inicio sin atender | Menor variabilidad del servicio. |
| **SCAN de N pasos** | SCAN que atiende **N peticiones cada vez** | Garantiza servicio. |
| **FSCAN** | SCAN-de-N-pasos con N = tamaño de la cola al inicio del ciclo | Sensible a la carga. |

**Ejemplo clásico para practicar:** disco de pistas 0 a 199, el brazo está en la **pista 100**, subiendo. Peticiones en orden de llegada: **55, 58, 39, 18, 90, 160, 150, 38, 184**.

*FIFO* (en orden de llegada): 100→55→58→39→18→90→160→150→38→184
Saltos: 45+3+19+21+72+70+10+112+146 = **498 pistas** (promedio 55,3 por petición)

*SSTF* (siempre la más cercana): 100→90→58→55→39→38→18→150→160→184
Saltos: 10+32+3+16+1+20+132+10+24 = **248 pistas** (promedio 27,5)

*SCAN* (subiendo, luego bajando): 100→150→160→184→90→58→55→39→38→18
Saltos: 50+10+24+94+32+3+16+1+20 = **250** (promedio 27,8)
(Aquí el brazo da la vuelta en 184, la última petición; eso es en rigor LOOK. El SCAN puro iría hasta 199.)

*C-SCAN* (subiendo, vuelve al inicio, sube otra vez): 100→150→160→184→18→38→39→55→58→90
Saltos: 84 + 166 (el regreso rápido) + 20+1+16+3+32 = **322** (promedio 35,8)

| Algoritmo | Total pistas |
|---|---|
| FIFO | 498 |
| SSTF | 248 |
| SCAN | 250 |
| C-SCAN | 322 |

**Por qué existe cada uno:** FIFO es justo pero lento. SSTF es rápido pero puede causar **inanición (starvation)**: una petición lejana puede esperar eternamente si siguen llegando cercanas. SCAN y C-SCAN evitan eso: SCAN atiende parejo, y C-SCAN da tiempos de espera más parecidos entre extremos.

## 2.6 RAID: varios discos trabajando juntos

**Problema:** con un solo disco la planificación es limitada (velocidad, seguridad, aplicación). **Solución:** en vez de un disco enorme, varios discos más pequeños trabajando **en paralelo**.

**RAID (Redundant Array of Independent Disks, Arreglo Redundante de Discos Independientes):** un esquema para repartir datos en varios discos. Tiene **7 niveles (0 al 6)** que **no son jerárquicos** (el 6 no es "mejor" que el 5 en todo; son diseños distintos).

**Tres características comunes:**
1. Un conjunto de discos físicos que el SO ve como **un solo dispositivo lógico (volumen)**.
2. Los datos están **distribuidos** entre los discos.
3. La capacidad redundante se usa para guardar **paridad**, para poder **recuperar datos si falla un disco**.

Aviso de los apuntes: **RAID 0 y RAID 1 no incluyen la característica 3** (el 0 no tiene redundancia; el 1 la tiene pero por copia, no por paridad). Los niveles difieren en los detalles de las características 2 y 3. RAID se aplica por igual a discos duros y sólidos, porque habla de **dónde se colocan los bloques**, no de cómo se lee cada disco.

**Paridad (explicado simple):** un dato extra calculado a partir de los demás. Por ejemplo, con XOR: si tienes bloques `A=1010`, `B=0110`, la paridad `P = A xor B = 1100`. Si se pierde A, lo recuperas con `A = P xor B = 1010`.

| Nivel | Descripción | Discos | Idea clave |
|---|---|---|---|
| **0** | En bandas, **sin redundancia** | N | Datos repartidos por turnos (striping) entre los discos. Muy rápido, pero si **un** disco falla, pierdes todo. Disponibilidad menor que un disco solo. |
| **1** | **Espejo** (discos duplicados) | 2N | Cada dato se escribe **dos veces**. Lecturas rápidas (hasta el doble); escrituras como un disco. Costoso: pagas el doble. |
| **2** | Redundancia con **código Hamming**, acceso paralelo | N + m | Corrige errores a nivel de bit con varios discos de redundancia. Casi no se usa. |
| **3** | **Paridad intercalada a nivel de bit**, acceso paralelo | N + 1 | Un solo disco de paridad. Excelente transferencia para datos grandes. |
| **4** | **Paridad intercalada a nivel de bloque**, acceso independiente | N + 1 | Un disco de paridad dedicado. Las escrituras se atascan en ese disco (cuello de botella). |
| **5** | **Paridad distribuida** a nivel de bloque | N + 1 | La paridad se **reparte** entre todos los discos, así que no hay un disco cuello de botella. Muy usado. |
| **6** | **Paridad dual distribuida** | N + 2 | Dos paridades. Aguanta la falla de **dos discos** a la vez. Mayor disponibilidad. |

**Categorías:** 0 = "en bandas"; 1 = "espejo"; 2 y 3 = "acceso paralelo" (todos los discos participan en cada operación); 4, 5 y 6 = "acceso independiente" (cada disco atiende peticiones separadas, bueno para muchas E/S pequeñas).

**Cómo se lee "N + 1":** necesitas N discos de datos + 1 disco extra de paridad. Con 4 discos de datos en RAID 5 usas 5 discos y aprovechas 4. En RAID 1 con 4 discos de datos usas 8.

**Frase para el examen:** "RAID 5 reparte la paridad entre todos los discos, evita el cuello de botella del disco de paridad de RAID 4, tolera la falla de un disco, pero tiene escrituras pequeñas más lentas".

## 2.7 NVM, SSD y PCI

**NVM (Non Volatile Memory, memoria no volátil):** memoria que **no pierde los datos al apagarse**. Se basa en **memoria flash** y suele venir en un contenedor tipo disco duro: el **SSD (Solid State Disk, disco de estado sólido)**. También puede ser una memoria USB, o montarse sobre la placa base como almacenamiento principal en teléfonos. Actúa y se trata igual en todas sus formas.

Nota: el apunte menciona la DRAM ("volátil, barata y lenta") dentro de este grupo. La DRAM es volátil por sí sola; solo cuenta como NVM si va con respaldo de batería. Quédate con la definición central: **flash = NVM**.

**Ventajas:**
- Más **confiables** (sin partes mecánicas que se desgasten).
- Más **rápidas** (sin tiempo de búsqueda t2 ni latencia rotacional t3).
- Consumen **menos energía**.

**Desventajas:**
- **Más caras por megabyte** y de menor capacidad.
- **Envejecen por escritura:** cada posición se puede escribir un máximo de N veces; luego se daña, se sustituye y la capacidad baja poco a poco. Hay **algoritmos de escritura** (repartir las escrituras parejo) para reducir ese desgaste.

**Futuro:** su capacidad crece más rápido y su precio baja más rápido que los discos duros. Se usan en laptops para hacerlas más pequeñas, rápidas y ahorrativas.

**PCI (Peripheral Component Interconnect):** un **bus estándar** para conectar dispositivos directamente a la placa base. Como los NVM son tan veloces que la interfaz de disco normal se convierte en el límite, algunos se conectan **directo al bus del sistema** (PCI) para aprovechar toda su velocidad (esto es lo que se conoce como NVMe).

## 2.8 Buffers de E/S

**El problema:** hablar con la E/S desde la RAM es **lento**.

**Buffer:** una memoria **rápida, pequeña y temporal** (a veces extensible) que se mete en medio:

```
E/S ←— lento —→ buffer ←— rápido —→ RAM
     (el CPU NO atiende)   (el CPU SÍ atiende)
```

La parte lenta se hace en segundo plano; el CPU solo trabaja con la parte rápida. Es como una sala de espera: los datos esperan ahí hasta que se les pueda atender.

**Alternativas (Figura 11.5):**

| Esquema | Cómo funciona | Problema |
|---|---|---|
| **(a) Sin buffer** | El dispositivo manda directo al proceso de usuario. | El proceso tiene que esperar cada dato. Lento. |
| **(b) Buffer único** | Un buffer en el SO; llena y luego transfiere al proceso. | Mientras transfiere, no puede recibir más. |
| **(c) Buffer doble** | Dos buffers: mientras uno se llena, el otro se vacía hacia el proceso. | Más fluido, pero fijo en dos. |
| **(d) Buffer circular** | Muchos buffers en anillo; el que produce y el que consume avanzan en círculo. | Ideal para ráfagas, es el productor-consumidor de la Parte 1. |

**Cola de caracteres:** para dispositivos orientados a caracteres (monitores, impresoras). Son buffers donde cada carácter **se lee una sola vez y se destruye al leerse**. El modelo base es el **productor-consumidor**.

### El problema "los 3 últimos caracteres"

Tienes una ráfaga a, b, c, d, e, f… y debes mantener solo los **3 últimos** en un buffer de capacidad 3.

- **Solución 1b (desplazamiento):** cada vez que llega un carácter, mueves los demás: `buffer[2]=buffer[1]; buffer[1]=buffer[0]; buffer[0]=nuevo`. Funciona pero hace **muchas copias** (lento).
- **Solución 1a (circular):** escribes en `buffer[t % N]`; con N=3 la posición va 0,1,2,0,1,2… y **los datos nunca cambian de lugar**; solo cambia dónde escribes. Menos instrucciones, **más eficiente**.

**¿Cómo decidir cuál es más eficiente?** (a) midiendo el tiempo de ejecución (tfin − tinicio), o (b) comparando el número de instrucciones. La 1a gana porque no mueve datos.

**Conexión con la Parte 1:** la solución 1a solo tiene la visión del **productor**. Para el programa completo falta el **consumidor** y los requisitos (CB, TR, tiempos, secuencia, carrera, espera activa), y eso es **bufferCircular2.c** con semáforos.

## 2.9 Caché

**Caché:** una memoria **más rápida que la RAM**, pequeña, que hace de buffer entre el CPU y la RAM. El CPU cree que lee y escribe en la RAM, pero en realidad lo hace en el caché (está "escondido"). Cada cierto tiempo se **sincronizan** (se copia del caché a la RAM o al revés) para mantener la ilusión de que el caché no existe.

**Principio de proximidad (localidad):** si usaste un dato hace poco, probablemente lo uses de nuevo pronto (**localidad temporal**), y probablemente uses también los datos que están cerca de él (**localidad espacial**). Por eso guardar en caché "las partes importantes" reduce el tiempo medio de acceso.

**Dos cachés independientes:**
- **Caché 1:** entre CPU y RAM.
- **Caché 2:** entre RAM y disco (puede ser la propia DMA).

Una analogía de los apuntes: es parecido a la **memoria virtual**, que usa el disco como si fuera RAM y la RAM como caché del disco.

**Casos posibles para un dato:** está solo en el caché, solo en la RAM, o en los dos. Si en ambos tiene el mismo valor, se toma el del caché. Si difieren, se toma el **dato válido** (el más reciente) y se actualiza el otro. Esto se llama **coherencia**, y es más complicado con varios procesadores.

**Algoritmos/políticas** (apoyados en tablas de dispositivos con punteros a direcciones de RAM/caché y a sectores físicos):
- **Lectores/escritores:** el dato se puede leer varias veces simultáneamente, pero escribir exige exclusividad (otro uso de sincronización, como con semáforos).
- **Menos recientemente usado (LRU):** cuando hay que sacar algo del caché, sale el sector que lleva más tiempo sin usarse.
- **Menos/más frecuentemente usado (LFU/MFU):** se decide por cuántas veces se usó el sector.

---

# PARTE 3: SIMULACRO RÁPIDO

Intenta responder sin mirar:

1. ¿Qué dos problemas resuelve un semáforo? ¿Con qué valor se inicializan scc, seaC y seaP y por qué?
2. ¿Qué pasa si el productor hace `wait(scc)` **antes** de `wait(seaP)`?
3. Si s = −3, ¿qué significa?
4. Diferencia entre E/S programada, por interrupciones y DMA.
5. ¿Cuál es la unidad mínima de lectura/escritura del disco? ¿Y la de transmisión?
6. Escribe Tcontinuo y Taleatorio, y explica por qué Taleatorio es mucho mayor.
7. Con el ejemplo de la pista 100 (55, 58, 39, 18, 90, 160, 150, 38, 184), ¿cuántas pistas recorre SSTF? ¿Qué defecto tiene SSTF?
8. ¿Qué diferencia hay entre RAID 4 y RAID 5? ¿Cuántos discos aguanta que fallen RAID 6?
9. ¿Por qué un SSD no tiene t2 ni t3? ¿Cuál es su desventaja principal?
10. ¿Por qué la solución circular `t%N` es mejor que desplazar los datos?

**Respuestas rápidas:**

1. Condición de carrera y espera activa; scc=1 (una llave), seaC=0 (no hay ítems), seaP=CB (todo vacío).
2. Deadlock: el productor se duerme con la llave y el consumidor no puede entrar.
3. Hay 3 procesos dormidos.
4. Programada: el CPU espera activamente; interrupciones: el CPU sigue trabajando y lo avisan al terminar; DMA: el módulo mueve el bloque entero e interrumpe una vez al final.
5. Sector; bloque.
6. Ver fórmulas: en el aleatorio cada sector paga búsqueda + espera rotacional.
7. 248 pistas; puede causar inanición.
8. RAID 4 tiene un disco de paridad fijo (cuello de botella); RAID 5 la reparte; RAID 6 tolera 2 fallas.
9. Es flash, sin partes mecánicas; el desgaste por escritura y el costo por MB.
10. No mueve datos, solo cambia el índice de escritura.

---

# CÓMO ESTUDIAR ESTO (con tus apuntes de aprendizaje)

- **Repaso espaciado:** según tu tabla se olvida ~90% si solo aprendes atentamente, ~70% si repasas activamente a las 24 horas, ~50% a la semana y ~10% al mes. Plan: hoy estudias esta guía, **mañana** haces el simulacro sin mirar, en **una semana** lo repites y **antes del examen** otra vez.
- **Práctica activa:** no releas; **reescribe el código del productor-consumidor de memoria** y simula a mano SSTF/SCAN/C-SCAN.
- **Enseñar:** explícaselo a alguien. Al enseñar se aprende mucho.
- **Mnemotecnias:** `seaP` = "espacios para el **P**roductor"; `seaC` = "ítems para el **C**onsumidor"; SCAN = ascensor.
- **Dormir bien** antes del examen consolida la memoria.


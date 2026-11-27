# Gestión de almacenamiento y E/S

> Apuntes basados en los PDFs del profesor `00GestionAlmacenamiento` y `01Semáforos`. Referencia: Silberschatz, caps. 11 y 12.

---

## 1. Particiones y volúmenes

### Partición

Una **partición** es una porción de un disco físico. No existe una marca física que separe una partición de otra: todo lo controla una **tabla de particiones**.

- Las primeras particiones (0, 1, 2, …) se llaman **primarias**.
- La última puede ser una **extendida**: una reserva de disco que a su vez se puede subdividir en varias particiones y dejar todavía otra reserva extendida, y así sucesivamente.

Ejemplo (Disco 00):

| Partición 00 | Partición 01 | Partición 02 | Partición 03 (extendida) |
|---|---|---|---|

### Volumen (lógico)

Un **volumen** es la unidad lógica que ve el usuario. En Windows se denota con letras: `C:`, `D:`, …

Un volumen es una colección de particiones físicas que pueden estar en uno o varios discos, y **no tienen que ser consecutivas**.

| Volumen | Disco | Partición | Dirección |
|---|---|---|---|
| C | 00 | 00 | 0000 |
| C | 00 | 01 | 0500 |
| D | 01 | 02 | 1000 |

Los datos se almacenan en volúmenes.

---

## 2. Dispositivos de E/S

La CPU es unas **10⁴ veces más rápida** que las operaciones de E/S (entrada/salida).

La RAM se comunica con dispositivos para tres usos:

- **Interfaz con el usuario:** teclado, monitor, ratón.
- **Comunicación en la computadora:** discos, cintas, sensores, drives y controladores.
- **Comunicación por red:** dispositivos remotos, como controladores de línea digital y módems.

### Características que dificultan organizar la E/S

- **Velocidad de transferencia:** varía en varios órdenes de magnitud (el teclado es lentísimo; Ethernet gigabit es rapidísimo).
- **Aplicación:** el uso del dispositivo influye en el software y en las políticas del sistema operativo.
- **Complejidad de control:** un disco duro es complejo; una impresora necesita una interfaz simple.
- **Unidad de transferencia:** flujo de bytes o caracteres (teclado) o **bloques** (disco).
- **Representación de datos:** distintos esquemas de codificación (código del carácter, convenciones de paridad).
- **Condiciones de error:** naturaleza, forma de notificar, consecuencias y respuestas distintas.

### Impresoras: spooler, spool y spooling

Para imprimir se usan tres conceptos que se confunden fácilmente:

- **Spooler (físico):** memoria donde se guardan los archivos de varias impresoras.
- **Spool:** la cola de archivos por imprimir ubicados en el spooler.
- **Spooling:** el driver que gestiona el spooler.

---

## 3. Cómo la CPU maneja la E/S

Hay tres formas, de peor a mejor aprovechamiento de la CPU.

### 3.1 E/S programada

La CPU envía un **mandato** (comando) de E/S a un módulo de E/S y realiza una **espera activa** hasta que termine.

La **espera activa** (*busy waiting*) consiste en quedarse en un bucle preguntando "¿ya terminó?". Desperdicia ciclos de CPU.

### 3.2 E/S dirigida por interrupciones

La CPU envía el mandato y **continúa ejecutando** otras instrucciones (del mismo proceso si es posible, o bloquea ese proceso y toma otro). Cuando la E/S termina, el dispositivo **interrumpe** a la CPU para que continúe con el proceso que había llamado.

Una **interrupción** es una señal que hace que la CPU deje lo que está haciendo y atienda un evento.

### 3.3 Acceso directo a memoria (DMA)

**DMA** (*Direct Memory Access*) es un módulo que controla el intercambio de datos entre la RAM y un módulo de E/S sin pasar por la CPU.

- La CPU solo envía la petición de transferencia de un **bloque** de datos al módulo DMA.
- La CPU es interrumpida **una sola vez**, cuando se transfirió el bloque completo.

### Arquitecturas de DMA (Figura 11.3)

- (a) Un único bus, DMA independiente.
- (b) Un único bus, DMA integrado con los módulos de E/S.
- (c) Un bus de E/S separado del bus del sistema.

---

## 4. Objetivos de diseño y capas del sistema de E/S

### Objetivos

- **Eficiencia:** la E/S suele ser el **cuello de botella** de un computador.
- **Generalidad:** manejar todos los dispositivos de manera uniforme para simplificar y evitar errores.

### Estructura lógica por capas (según el dispositivo)

Una petición baja capa por capa hasta el hardware:

1. **E/S lógica:** recibe peticiones de alto nivel, localiza en tablas la información de los dispositivos, verifica contraseñas, controla la disponibilidad y responde a la petición.
2. **E/S de dispositivo:** convierte las peticiones lógicas en direcciones y bloques o caracteres en los buffers y registros.
3. **Planificación y control:** gestiona la cola y planifica las operaciones, maneja interrupciones, recoge el estado de la E/S e informa hacia arriba. Es el software que realmente interactúa con el hardware del dispositivo.
4. **Gestión de directorios** (solo para archivos): convierte nombres simbólicos de archivos en identificadores; también añade, elimina y reorganiza archivos en un directorio.
5. **Sistema de ficheros:** maneja la estructura lógica de los archivos (metadata, algoritmo y datos) y las operaciones abrir, cerrar, leer y escribir, además de los derechos de acceso.
6. **Organización física:** convierte referencias lógicas a archivos y registros en direcciones físicas del almacenamiento secundario (considerando la estructura de pistas). Es análogo a convertir direcciones virtuales en físicas de la RAM en paginación o segmentación.

La Figura 11.4 muestra tres modelos: (a) dispositivo periférico local, (b) puerto de comunicación y (c) sistema de ficheros.

### Resumen de actividades

| | Planificar | Controlar | Almacenamiento temporal |
|---|---|---|---|
| **Componente usado** | Manejador (driver) | Controlador | Caché, buffer |
| **Tipo de componente** | Software | Hardware electrónico | Hardware |

---

## 5. Planificación del acceso al disco duro

### 5.1 Parámetros de tiempo

Un disco duro tiene **pistas** (círculos concéntricos) divididas en **sectores**. Una transferencia consta de:

| Tiempo | Significado |
|---|---|
| **t1** | Espera del dispositivo (que esté libre) |
| **t2** | Búsqueda: mover el brazo a la pista |
| **t3** | Retardo rotacional: esperar que el sector pase bajo la cabeza |
| **t4** | Transferencia de datos de 1 sector |

El **tiempo de acceso** es `t2 + t3`.

**Variables:**

- `n` = número de sectores a transferir
- `N` = número de sectores en una pista
- `r` = velocidad de rotación (revoluciones por segundo)

### 5.2 Caso más rápido: sectores continuos

```
Tcontinuo = t1 + t2 + t3 + n·t4
          = t1 + t2 + 1/(2r) + n/(N·r)
```

- `1/(2r)` es el promedio de media vuelta de espera.
- `n/(N·r)` es el tiempo de leer los `n` sectores.

### 5.3 Caso más lento: sectores aleatorios

```
Taleatorio = t1 + n·( t2 + 1/(2r) + 1/(N·r) )
```

Aquí se paga la búsqueda y la espera rotacional **por cada sector**.

`Taleatorio` y `Tcontinuo` son el máximo y el mínimo de referencia. Experimentalmente:

```
Taleatorio / Tcontinuo > 300     (para n = 2500)
```

Por eso se planifica: el objetivo es **reducir t2 + t3**, es decir, saltar lo menos posible entre pistas y sectores. Si piden las pistas (55, 58, 100, 3, …) en ese orden, el disco hace saltos aleatorios y tarda mucho. Reordenar las visitas (saltos más cortos, a pistas contiguas) no desordena la salida de datos y reduce el tiempo.

### 5.4 Algoritmos de planificación (Tabla 11.3)

**Selección según el solicitante (n solicitantes):**

| Nombre | Descripción | Comentarios |
|---|---|---|
| PA | Planificación aleatoria | Para análisis y simulación |
| FIFO | Primero en entrar, primero en salir | El más equitativo de todos |
| PRI | Prioridad por proceso | Control externo a la gestión de la cola de disco |
| LIFO | Último en entrar, primero en salir | Maximiza proximidad y uso de recursos |

**Selección según el elemento solicitado (n solicitudes):**

| Nombre | Descripción | Comentarios |
|---|---|---|
| SSTF | Primero el de tiempo de servicio más corto | Buena utilización; colas pequeñas |
| SCAN | Recorrido del disco bidireccional | Mejor distribución del servicio |
| C-SCAN | Recorrido unidireccional con retorno rápido | Menor variabilidad de servicio |
| SCAN-de-N-pasos | SCAN de N registros cada vez | Garantía de servicio |
| FSCAN | SCAN-de-N-pasos con N = tamaño de la cola al principio del ciclo de SCAN | Sensible a la carga |

**Detalle de algunos algoritmos:**

- **PRI:** la planificación queda fuera del control del software de gestión de disco. No busca optimizar el disco, sino cumplir otros objetivos del sistema operativo.
- **LIFO** (una pila): asignar el dispositivo al usuario más reciente produce poco o ningún movimiento del brazo al recorrer un fichero secuencial. Es útil en sistemas de procesamiento de transacciones.
- **SSTF** (*Shortest Service Time First*, con tiempo de servicio = t2): elige la petición que requiera el salto de brazo más corto desde la posición actual.

### 5.5 Ejemplo: FIFO vs SSTF

El brazo está en la pista **50** y las peticiones llegan en este orden: **100, 55, 3, 58**.

- **FIFO:** 50 → 100 → 55 → 3 → 58
  Recorrido: 50 + 45 + 52 + 55 = **202 pistas**
- **SSTF:** 50 → 55 → 58 → 100 → 3
  Recorrido: 5 + 3 + 42 + 97 = **147 pistas**

Inconveniente de SSTF: una petición lejana puede esperar mucho tiempo (inanición).

### 5.6 Glosario de unidades

- **Sector:** unidad mínima de lectura/escritura (lee/escribe y verifica que sea correcta).
- **Bloque (cluster):** `n` sectores continuos (lógicamente). La unidad mínima de transmisión es **1 bloque**.

---

## 6. RAID

Los algoritmos anteriores usan **un solo disco**, y eso es ineficiente en velocidad y seguridad. La solución es repartir los datos en **varios discos pequeños trabajando en paralelo** en lugar de pocos discos muy grandes.

**RAID** (*Redundant Array of Independent Disks*) es un arreglo de discos independientes. Tiene 7 niveles (0 al 6) que **no tienen relación jerárquica**: son diseños distintos.

### Tres características comunes

1. El arreglo de discos físicos es tratado por el sistema operativo como **un único dispositivo lógico** (un volumen).
2. Los datos están **distribuidos** entre los discos del arreglo.
3. La capacidad de redundancia se usa para guardar información de **paridad**, que permite recuperar los datos si falla un disco.

La **paridad** es un dato de control calculado a partir de los demás datos (por ejemplo, con XOR). Si se pierde un disco, se puede reconstruir con los restantes y la paridad.

**RAID 0 y RAID 1 no cumplen la tercera característica.** Los niveles difieren en los detalles de las características 2 y 3.

El esquema aplica igual a discos duros y sólidos, porque se refiere a la **ubicación de los bloques en discos distintos**, no a la lectura/escritura dentro de cada disco.

### Tabla de niveles (Tabla 11.4)

| Nivel | Categoría | Descripción | Discos | Disponibilidad de datos | E/S grandes (transferencia) | E/S pequeñas (peticiones) |
|---|---|---|---|---|---|---|
| 0 | En bandas | Sin redundancia | N | Inferior a un único disco | Muy alta | Muy alta en lecturas y escrituras |
| 1 | Espejo | Discos duplicados | 2N, 3N, etc. | Mayor que RAID 2, 3, 4 o 5; menor que RAID 6 | Mayor que un único disco en lecturas; similar a un único disco en escrituras | Hasta el doble de un único disco en lecturas; similar a un único disco en escrituras |
| 2 | Acceso paralelo | Redundancia mediante código Hamming | N + m | Mucho mayor que un único disco; mayor que RAID 3, 4 o 5 | La mayor de todas las alternativas | Aproximadamente el doble de un único disco |
| 3 | Acceso paralelo | Paridad intercalada a nivel de **bit** | N + 1 | Mucho mayor que un único disco; comparable a RAID 2, 4 o 5 | La mayor de todas las alternativas | Aproximadamente el doble de un único disco |
| 4 | Acceso independiente | Paridad intercalada a nivel de **bloque** | N + 1 | Mucho mayor que un único disco; comparable a RAID 2, 3 o 5 | Similar a RAID 0 en lecturas; significativamente inferior a un único disco en escrituras | Similar a RAID 0 en lecturas; significativamente inferior a un único disco en escrituras |
| 5 | Acceso independiente | Paridad **distribuida** e intercalada a nivel de bloque | N + 1 | Mucho mayor que un único disco; comparable a RAID 2, 3 o 4 | Similar a RAID 0 en lecturas; inferior a un único disco en escrituras | Similar a RAID 0 en lecturas; generalmente inferior a un único disco en escrituras |
| 6 | Acceso independiente | Paridad **dual** distribuida e intercalada a nivel de bloque | N + 2 | La mayor de todas las alternativas | Similar a RAID 0 en lecturas; inferior a RAID 5 en escrituras | Similar a RAID 0 en lecturas; significativamente inferior a RAID 5 en escrituras |

### Cómo recordar cada nivel

- **RAID 0:** velocidad pura, sin protección. Si un disco falla se pierde todo.
- **RAID 1:** espejo; todo se guarda dos veces.
- **RAID 2:** corrección de errores con código Hamming (en la práctica casi no se usa).
- **RAID 3:** paridad a nivel de bit en un disco dedicado.
- **RAID 4:** paridad a nivel de bloque en un disco dedicado; ese disco es un cuello de botella en escrituras.
- **RAID 5:** como RAID 4, pero la paridad se **reparte** entre todos los discos, lo que evita ese cuello de botella.
- **RAID 6:** doble paridad; tolera la falla de **dos** discos.

---

## 7. NVM, SSD y memorias flash

**NVM** (*Non-Volatile Memory*) es memoria que **no pierde su contenido** al apagarse. Está basada en memoria flash.

Formas más comunes:

- **SSD** (*Solid State Disk*): NVM en un contenedor similar a un disco duro.
- **Unidad USB** (memoria USB o unidad flash).
- Montada en la placa base como almacenamiento principal (por ejemplo, en teléfonos inteligentes).

En todas sus formas se trata de la misma manera.

> Nota: el apunte menciona también la **DRAM** (volátil, barata y lenta) dentro de este grupo. La DRAM es memoria RAM dinámica y **sí es volátil**, así que no es NVM; revisa con el profesor a qué se refería con esa mención.

### Ventajas

- Más confiables que los HDD: **no tienen partes mecánicas móviles**.
- Más rápidas: **no tienen tiempo de búsqueda ni latencia de rotación**.
- Consumen menos energía.

### Desventajas

- Más caras por megabyte que los discos duros.
- Menor capacidad.
- **Envejecen por escritura:** cada posición se puede escribir un máximo de **N veces**; luego se daña y se sustituye, y la capacidad disminuye poco a poco. Existen algoritmos de escritura que reducen este desgaste.

### Futuro

Su capacidad ha crecido más rápido que la de los discos duros y su precio ha bajado más rápido, así que su uso aumenta. Se usan en laptops para hacerlas más pequeñas, rápidas y de menor consumo.

### Bus PCI

Por la alta velocidad de las NVM, las interfaces de bus pueden llegar a su límite. Algunos dispositivos se conectan directamente al bus del sistema **PCI** (*Peripheral Component Interconnect*), un bus estándar para conectar periféricos directamente a la placa base, ya sea como circuitos integrados en la placa o como tarjetas de expansión.

---

## 8. Buffers de E/S

La comunicación entre un dispositivo de E/S y la RAM es **lenta**.

Un **buffer** es una memoria rápida, pequeña, temporal y, en muchos casos, extensible. Se intercala así:

```
E/S  <-->  buffer  <-->  RAM
   lento        rápido
```

- Dispositivo ↔ buffer: es lento y la CPU **no** atiende esa transferencia.
- Buffer ↔ RAM: es rápido y la CPU **sí** atiende esa transferencia, que conecta virtualmente la E/S con la RAM.

### Esquemas de buffers (Figura 11.5)

| Esquema | Descripción |
|---|---|
| (a) Sin buffer | El dato va directo del dispositivo al proceso de usuario |
| (b) Buffer único | Un buffer del sistema operativo en medio |
| (c) Buffer doble | Mientras uno se llena desde el dispositivo, el otro se vacía hacia el proceso |
| (d) Buffer circular | Varios buffers dispuestos en rueda, útil con productor y consumidor |

### Cola de caracteres

Los dispositivos orientados a caracteres (**monitores e impresoras**) usan otro tipo de buffer: la **cola de caracteres**. Solo se puede leer **una vez** y el carácter leído se destruye. El modelo base más usado es el de **productor/consumidor**.

---

## 9. Problema del buffer circular

**Enunciado:** dada una ráfaga de caracteres `a, b, c, d, e, f, …`, mantener **los 3 últimos** en un buffer de capacidad 3.

### Dos soluciones

**Solución 1a (módulo circular):** se escribe en la posición `t % N`. Los datos **no cambian de lugar**, solo avanza el puntero (posiciones 0, 1, 2, 0, 1, 2, …).

**Solución 1b (desplazamiento):** en cada paso se mueven los datos una posición y se escribe el nuevo en la posición 0.

Traza de ejemplo (N = 3):

| t | Solución 1a | Solución 1b |
|---|---|---|
| 0 | a | a |
| 1 | a b | b a |
| 2 | a b c | c b a |
| 3 | d b c | d c b |
| 4 | d e c | e d c |
| 5 | d e f | f e d |
| 6 | g e f | g f e |
| 7 | g h f | h g f |
| 8 | g h i | i h g |
| 9 | j h i | j i h |
| 10 | j i | j i |
| 11 | j | j |
| 12 | | |

Las filas 0 a 2 son el **inicio** (se llena), las filas 3 a 9 el **medio**, y las filas 10 a 12 el **fin** (se vacía).

### Código

```c
#include <cstdio>
#define N 3 // capacidad del buffer

// ráfaga circular: a, b, ..., z, a, b, ...
char rafaga(char letra) {
    if (letra == 122) return 97; // 97 = 'a', 122 = 'z'
    return ++letra;
}

int main() {
    char buffer[] = {' ', ' ', ' '};
    char letra = 'z';
    int t, tMedio = 10; // tiempo, longitud de ráfaga

    // inicio + medio
    printf(" t\n");
    for (t = 0; t < tMedio; t++) {
        // --- Solución 1a: módulo circular (rápido) ---
        buffer[t % N] = letra = rafaga(letra);

        // --- Solución 1b: desplazamiento (lento) ---
        // buffer[2] = buffer[1];
        // buffer[1] = buffer[0];
        // buffer[0] = letra = rafaga(letra);

        printf("%2d: %2c %2c %2c\n", t, buffer[0], buffer[1], buffer[2]);
    }

    // fin
    for (int tN = t + N; t < tN; t++) {
        // --- Solución 1a ---
        buffer[t % N] = ' ';

        // --- Solución 1b ---
        // buffer[2] = buffer[1];
        // buffer[1] = buffer[0];
        // buffer[0] = ' ';

        printf("%2d: %2c %2c %2c\n", t, buffer[0], buffer[1], buffer[2]);
    }
}
```

En el PDF ambas soluciones estaban en columnas y se mezclaron al copiarlas. Aquí las separé: para probar una, deja activas sus líneas y comenta las de la otra.

### ¿Cuál es más eficiente?

La **solución 1a**, porque necesita menos instrucciones y no mueve físicamente los datos. Hay dos formas de comprobarlo:

- **a)** Medir los tiempos de ejecución: `t_fin − t_inicio`; gana el más rápido.
- **b)** Comparar la velocidad (número de instrucciones) de los dos programas.

A partir de aquí se usa la solución 1a. Esa solución solo considera al **productor**; falta el **consumidor**, y eso lleva al uso de semáforos.

---

## 10. Caché

Un **caché** es una memoria **muy pequeña y más rápida que la RAM** que cumple la misma función de un buffer entre el procesador (CPU) y la memoria principal (RAM).

```
CPU  <--rápido-->  Caché  <--lento-->  RAM (instrucciones + datos)
```

- Reduce el tiempo medio de acceso a la RAM explotando el **principio de proximidad**: lo que se usó hace poco, o lo que está cerca de eso, probablemente se use otra vez.
- Las partes "importantes" de la RAM se guardan en el caché.
- La CPU **no ve** el caché: lee y modifica datos en él creyendo que lo hace en la RAM.
- Cada cierto tiempo se **sincronizan** (copia del caché a la RAM o al revés) para mantener la ilusión de que el caché no existe.
- Es parecido a la **paginación virtual**, que usa el disco como RAM y la RAM como caché.

### Dos cachés en cadena

Puede haber otro caché entre la RAM y el disco:

```
CPU <--> Caché 1 <--> RAM <--> Caché 2 <--> Disco
```

- El **Caché 2** puede ser la propia DMA.
- Caché 1 y Caché 2 son independientes y actúan de modo similar.

### Casos de consistencia

Un dato (variable o sector) puede estar:

- Solo en un caché y no en la RAM, o al revés.
- En un caché **y** en la RAM:
  - Si el valor es el mismo: se toma el del caché.
  - Si el valor es distinto: se toma el **dato válido** y se puede actualizar el caché o la RAM para alinearlos.

Diferentes algoritmos resuelven estos casos para dar la impresión de que los cachés no existen, de que no hay inconsistencias y de que el acceso es veloz y preciso, aun con varios procesos concurrentes que usan partes entreveradas de RAM y cachés. Una asociación caché/RAM (o disco de E/S) dura toda la vida de la E/S. El caso más complejo es el de **varios procesadores**.

### Cómo lo gestionan los algoritmos

Se apoyan en **tablas de dispositivos de E/S** con punteros a direcciones de la RAM y de los cachés, y direcciones de los sectores físicos del dispositivo. Usan modelos como:

- Lectores/escritores (se puede leer varias veces).
- Sectores **menos / más recientemente** usados.
- Sectores **menos / más frecuentemente** usados.

---

## 11. Semáforos y el problema productor-consumidor

### 11.1 Para qué sirve un semáforo

Un **semáforo** es un mecanismo de programación para sincronizar procesos o hilos. Sirve para:

1. **Eliminar la condición de carrera.** La condición de carrera ocurre cuando varios procesos acceden a un dato compartido y el resultado depende de quién llega primero. Se evita con **exclusión mutua**.
2. **Eliminar la espera activa** entre participantes (bucles que gastan CPU esperando).

> El apunte lo presenta como "interbloqueos por recursos", pero la condición de carrera y el interbloqueo (*deadlock*) son problemas distintos. El semáforo resuelve la primera; el segundo puede aparecer si lo usas mal (ver 11.4).

### 11.2 El algoritmo del semáforo

Un semáforo es una variable entera `s ≥ 0` con dos operaciones **atómicas** (no pueden interrumpirse a la mitad):

- **wait:** `s--`. Si `s < 0`, el proceso se **bloquea**.
- **post (signal):** `s++`. Si `s ≤ 0`, se **desbloquea** a otro proceso.

Si `s` es negativo, su valor absoluto es la cantidad de procesos esperando.

### 11.3 Requerimientos del problema

Productor-consumidor con buffer circular que debe cumplir:

1. Productor y consumidor.
2. Tiempos de producción y consumo aleatorios.
3. Capacidad de buffer **CB** variable.
4. Tamaño de ráfaga **TR** variable.
5. Mostrar la secuencia de ejecución `Sec` en `[1, 2·TR]`.
6. Mostrar el tiempo de ejecución.
7. Mostrar elementos producidos y consumidos.
8. Evitar la condición de carrera.
9. Evitar las esperas activas del productor y del consumidor.

### 11.4 Solución con tres semáforos

| Semáforo | Valor inicial | Función |
|---|---|---|
| `scc` | 1 | Condición de carrera: exclusión mutua sobre el buffer |
| `seaC` | 0 | Espera activa del consumidor: cuenta espacios **llenos** |
| `seaP` | CB | Espera activa del productor: cuenta espacios **vacíos** |

Variables compartidas: `fin = inicio = 0` (índices del buffer circular).

**Productor** (repite TR veces):

```c
for (int i = 0; i < TR; i++) {
    x = producir();
    sem_wait(&seaP);      // ¿hay espacio libre?
    sem_wait(&scc);       // entra a la sección crítica
    b[fin] = x;
    fin = (fin + 1) % CB;
    sem_post(&scc);       // sale de la sección crítica
    sem_post(&seaC);      // avisa: hay un dato nuevo
}
```

**Consumidor** (repite TR veces):

```c
for (int i = 0; i < TR; i++) {
    sem_wait(&seaC);      // ¿hay datos?
    sem_wait(&scc);       // entra a la sección crítica
    y = b[inicio];
    inicio = (inicio + 1) % CB;
    sem_post(&scc);       // sale de la sección crítica
    sem_post(&seaP);      // avisa: hay un espacio libre
    consumir(y);
}
```

> El código original del PDF tiene erratas (`sem_post[&scc]` con corchetes, `sem_post(C&seaC)`, bucles `for (fin < TR)` incompletos y sin el `% CB`). Arriba está corregido, respetando la lógica del profesor.

**Cómo funciona:**

- Buffer **lleno** → `seaP` vale 0 → el productor se bloquea hasta que el consumidor libere un espacio.
- Buffer **vacío** → `seaC` vale 0 → el consumidor se bloquea hasta que el productor ponga un dato.
- `scc` garantiza que solo uno a la vez toque el buffer.

**El orden de los `wait` importa.** Primero se espera el semáforo de espacio (`seaP` o `seaC`) y **después** `scc`. Si el productor tomara `scc` primero y luego se bloqueara en `seaP` con el buffer lleno, el consumidor no podría entrar a liberar espacio y ocurriría un **deadlock**.

El programa es `bufferCircular2.c` y se compila con:

```
gcc bufferCircular2.c -lpthread
```

### 11.5 Salida del programa

Con `CB = 4` y `TR = 30`, la ráfaga es circular (`a, b, … z, a, b, …`). La salida es una tabla con secuencia, hora y las acciones de productor y consumidor sobre `B[0]` a `B[3]`:

```
 Sec.  Tiempo    Productor   Consumidor
  0:   20:06:12  B[0]: a
  1:   20:06:12              B[0]: a
  2:   20:06:13  B[1]: b
  3:   20:06:13              B[1]: b
  4:   20:06:14  B[2]: c
  5:   20:06:14  B[3]: d
  6:   20:06:14              B[2]: c
  7:   20:06:14  B[0]: e
  8:   20:06:14              B[3]: d
  9:   20:06:14  B[1]: f
 10:   20:06:14              B[0]: e
  …
 59:   20:06:16              B[3]: d
```

Se ve la rotación circular de las posiciones (0, 1, 2, 3, 0, …) y el intercalado entre productor y consumidor. La secuencia llega a 59 porque hay 30 producciones y 30 consumos (60 eventos, numerados de 0 a 59).

### 11.6 Depuración y control de calidad

Casos de prueba propuestos:

| TR | CB | Qué prueba |
|---|---|---|
| 1 | 1 | Mínimo posible |
| 1 | 0 | Caso inválido (buffer de capacidad 0) |
| 30 | 1 | Buffer mínimo con muchos datos (bloqueos constantes) |
| 30 | 10 | Caso normal |

Ideas del profesor:

- Programar es difícil y es muy fácil equivocarse; el usuario exige una solución "llave en mano".
- El mejor momento para el **control de calidad** es durante la depuración: el programador y diseñador conocen toda la lógica y tienen tiempo y recursos para completar los casos de prueba y corregir errores.
- En producción existe una unidad de control de calidad que prueba el programa al inicio y controla los resultados durante toda su vida productiva.

**Informe del programa:** lenguaje C; cumple los 9 requerimientos; código claro (variables mnemónicas, bien documentado); eficiente, corto y coherente con la teoría.

---

## 12. Resumen para estudiar

1. **Particiones y volúmenes:** las particiones son físicas y las controla una tabla; los volúmenes son lógicos y pueden abarcar varios discos.
2. **Tres formas de E/S:** programada (espera activa), por interrupciones, y DMA (una interrupción por bloque).
3. **Capas de E/S:** lógica → dispositivo → planificación y control (→ directorios → ficheros → organización física).
4. **Tiempos de disco:** `Tcontinuo` y `Taleatorio`; hay que reducir `t2 + t3`.
5. **Algoritmos de disco:** FIFO, LIFO, PRI y PA (según solicitante); SSTF, SCAN, C-SCAN, SCAN-de-N-pasos y FSCAN (según elemento).
6. **RAID:** niveles 0 a 6; qué hace cada uno, cuántos discos usa y cuántas fallas tolera.
7. **NVM/SSD:** más rápidas y confiables que los HDD, pero más caras y con desgaste por escritura.
8. **Buffers:** sin buffer, único, doble y circular; cola de caracteres para dispositivos de caracteres.
9. **Caché:** principio de proximidad; la CPU no lo ve; sincronización con la RAM.
10. **Semáforos:** `wait`/`post`; productor-consumidor con `scc` (exclusión mutua), `seaC` (datos disponibles) y `seaP` (espacios libres); el orden de los `wait` evita deadlock.
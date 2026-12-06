# Archivos: explicación detallada

> Material base: `00Archivos.pdf` (apoyo: Silberschatz, cap. 13 y siguientes).
> Aquí no se resume: se reexplica cada idea con más detalle, ejemplos y los pasos que el PDF deja implícitos.

---

## 1. ¿Qué es un archivo y cómo se llama cada cosa?

Un **archivo** (en inglés *file*, se pronuncia "fáil") es un conjunto de información con nombre que se guarda en un dispositivo de almacenamiento (disco, memoria flash, etc.). Una **carpeta** o **directorio** (*folder*, *directory*) es un contenedor que agrupa archivos y otras carpetas para tenerlos organizados.

Antes de seguir, dos términos de hardware que aparecen todo el tiempo:

**Sector.** Es la porción más pequeña del disco que el hardware puede leer o escribir. Nunca se puede leer "medio sector" ni "un solo byte" del disco: se lee el sector completo. Es la unidad mínima de *lectura/escritura* y, además, en ella se comprueba si la operación salió bien.

**Cluster (o bloque).** Es un grupo de sectores contiguos que el sistema operativo trata como una sola unidad. Es la unidad mínima de *transferencia*: cuando el SO trae o manda datos entre la RAM y el disco, siempre lo hace en bloques completos. En este curso **cluster y bloque son sinónimos**.

Relación entre ambos: `1 bloque = n sectores`. Por ejemplo, con sectores de 512 B y bloques de 4 sectores, cada bloque mide 2048 B.

### Equivalencias de vocabulario (usuario vs. computación)

Lo que el usuario ve en una hoja de cálculo o tabla tiene nombres distintos en computación:

| Lo que ve el usuario | Término de computación |
|---|---|
| tabla | archivo |
| columna | campo |
| fila | registro |
| celda | dato |

Una **base de datos** es un conjunto de una o más tablas (archivos) relacionadas entre sí.

Ejemplo de una tabla/archivo:

| | Campo 1 | Campo 2 | … |
|---|---|---|---|
| **Registro 1** | dato 1,1 | dato 1,2 | … |
| **Registro 2** | dato 2,1 | dato 2,2 | … |

### Una tabla se guarda en dos archivos distintos

1. **Metadata de la tabla:** la descripción de cómo es la tabla (nombre de campo 1, tipo, tamaño; campo 2, …).
2. **Data (los registros):** los valores reales (campo1, campo2, …) de cada fila.

La **metadata** son "datos sobre los datos": no son la información en sí, sino la información que explica cómo interpretarla. Este concepto vuelve a aparecer varias veces más abajo.

---

## 2. Discos, particiones y volúmenes

Aquí el PDF muestra cómo se organiza el almacenamiento, de lo físico a lo lógico.

**Discos físicos.** Son los dispositivos reales: Disco 0, Disco 1, etc. Cada uno es un aparato independiente.

**Discos particionados.** Un disco físico se puede dividir en **particiones**: trozos independientes del mismo disco que el SO ve como si fueran "discos" separados. En el ejemplo, el Disco 0 y el Disco 1 están cada uno dividido en tres particiones (0, 1, 2).

**Volúmenes (lógicos).** Un volumen es una colección de particiones que pueden estar en **discos físicos diferentes**, pero que el sistema muestra como **un solo espacio continuo**, sin particiones visibles. Su ventaja es la flexibilidad: puedes crear un volumen más grande que cualquier disco individual, juntando pedazos de varios.

Ejemplo del PDF: el *Volumen 0* se ve como una sola barra continua, pero físicamente está construido con particiones de distintos discos.

Y un caso concreto: se quieren ubicar 5 bloques (`xxxxx`) en la partición 1 del Volumen 0.

- **Vista lógica:** los 5 bloques aparecen juntos, como una secuencia continua.
- **Vista física:** esos 5 bloques pueden quedar repartidos en distintos lugares (algunos al inicio, otros más adelante), porque el volumen los coloca "donde hay espacio" dentro de las particiones que lo forman.

La idea clave: **lo que ve el usuario (lógico) no tiene por qué coincidir con lo que hay realmente en el disco (físico)**. El sistema operativo hace la traducción.

Videos recomendados en el PDF: funciones de los sistemas de archivos (`PKBJWYu8W_I`) y directorio de archivos (`W-uFicyvaSY`).

---

## 3. Contenido de un archivo: bits, formato e interpretación

### 3.1 Un archivo es una cadena larguísima de bits

En ejecución (*run time*), un archivo es como un hilo larguísimo que lleva cargas o impulsos eléctricos/magnéticos. Esos impulsos se interpretan como `0` y `1`, y a cada uno se le llama **bit**. El PDF lo compara con un hilo cuyo "espesor" es una palabra (la cantidad de bits que el procesador maneja de golpe).

Lo importante: **los bits por sí solos no significan nada**. Lo que les da significado es el **formato convenido**: una regla que dice "agrupa los bits de tal manera e interprétalos de tal otra". Ese formato no existe físicamente en el disco; existe solo porque programa y usuario se ponen de acuerdo.

Usando la misma secuencia `001100001100…`, según cómo se agrupe se obtiene algo distinto:

| Agrupación | Interpretación |
|---|---|
| Sin formato | Nada: es solo un montón de bits ("amasijo, revoltijo") |
| 1 bit (`0`, `0`, `1`, …) | Números en base 2 |
| 2 bits (`00`, `11`, `00`, …) | Números en base 4 |
| 3 bits (`001`, `100`, …) | Números en base 8 (octal) |
| 4 bits (`0011`, `0000`, …) | Números en base 16 (hexadecimal) |
| 8 bits = 1 Byte | Con la tabla ASCII: 256 caracteres posibles (legibles y especiales) |
| 7 bits + tabla ASCII | 128 caracteres; se "desperdicia" 1 bit del byte |
| 4 Bytes = 32 bits | Un entero entre −2 147 483 648 y 2 147 483 647 |

Por qué 4 bytes dan ese rango: con 32 bits hay 2³² combinaciones; si la mitad se usa para negativos y la mitad para no negativos, el rango es de −2³¹ a 2³¹ − 1.

### 3.2 Unidades de memoria

| Unidad | Equivale a | Aproximado |
|---|---|---|
| bit (b) | dos valores: 0 y 1 | — |
| 1 Byte (B) | 8 b | — |
| 1 Kilobyte (KB) | 1024 B = 2¹⁰ B | mil bytes |
| 1 Megabyte (MB) | 1024 KB = 2²⁰ B | un millón de bytes |
| 1 Gigabyte (GB) | 1024 MB = 2³⁰ B | mil millones de bytes |
| 1 Terabyte (TB) | 1024 GB = 2⁴⁰ B | un millón de millones de bytes |

En computación se usan potencias de 2 (1024) porque todo se direcciona en binario. Los fabricantes de discos suelen redondear a potencias de 10 (1 GB = 10⁹ B), por eso un disco "de 500 GB" muestra menos espacio en el sistema.

### 3.3 Dos tipos de archivo

Un archivo puede contener solo **datos reales**, o **datos reales + formato explícito (metadata)** que explica cómo leerlos. De ahí salen dos categorías.

#### Archivo de texto (plano)

No tiene formato interno: facilita que los humanos lo lean y escriban. Usa el formato convenido de **7 bits por carácter** (se desperdicia 1 bit del byte). Como 2⁷ = 128, cada byte puede guardar un valor entre 0 y 127, y cada valor se corresponde con un carácter de la **tabla ASCII**.

Un archivo de texto contiene letras mayúsculas y minúsculas, números, símbolos visibles (`=`, `>`, etc.) y algunos caracteres **invisibles** pero importantes:

- `'\t'` (valor ASCII 9): tabulador.
- `'\n'` (valor ASCII 10): cambio de línea.

Ejemplo. Visto en un editor (gedit):

```
Hola amigo ¿Cómo estás?
Hola Juan ¿Qué tal?
```

Lo que realmente se transfiere y se guarda en disco es:

```
Hola amigo\t¿Cómo estás?\nHola juan\t¿Qué tal?\n
```

Es decir, el "salto de línea" y el espacio de tabulación son caracteres reales dentro del archivo.

#### Archivo binario

Necesita un **formato explícito** para poder operarlo. Hay muchísimos, y se identifican por la extensión (el sufijo del nombre, `miArchivo.xxx`):

| Extensión | Qué es | Con qué se procesa |
|---|---|---|
| `.exe` | ejecutable | el SO lo ejecuta |
| `.xls` | hoja de cálculo | Excel |
| `.doc` | documento de texto | Word |
| `.mp3` | música | reproductor / editor de audio |
| `.dbf` | *data base file* | gestor de base de datos |

Su estructura típica es: `<inicio de formato> grupo de datos <fin de formato>`. Los formatos pueden ser muy complejos. Cada formato se **edita** con su editor adecuado (Word, Excel, editor de música…) y se **opera** (ejecuta) con su procesador adecuado (reproductor de música, de video…).

### 3.4 Organización de un archivo de texto o de una tabla: registros y campos

Los datos se organizan idealmente como una **matriz irregular** (las filas pueden tener distinto número de columnas). Cada **fila** se llama **registro** y cada **columna**, **campo**. Vista lógica en un editor:

```
1   José andrés   17   Algo adicional
4   Carlos        16
```

La segunda fila tiene menos campos que la primera: por eso se dice "irregular".

### 3.5 Cómo viaja y se guarda físicamente: linealizar y dividir en bloques

Para transportarla y guardarla, la información pasa por dos pasos:

**Paso 1: se linealiza.** Se convierte la matriz en una sola cadena, poniendo `\t` entre campos y `\n` al final de cada registro:

```
1\tJosé andrés\t17\tAlgo adicional\n4\tCarlos\t16\n
```

**Paso 2: se divide en bloques de la misma capacidad.** Para el flujo (transferencia) y el almacenamiento en disco, la cadena se corta en trozos del tamaño del bloque. El **último trozo casi nunca llena un bloque completo**, pero igualmente ocupa un bloque entero: el espacio sobrante se desperdicia. Esto se llama **fragmentación interna** (ver sección 6).

Ejemplo numérico: con bloques de 4096 B, un archivo de 4100 B necesita 2 bloques (4096 + 4). El segundo bloque usa 4 B y desperdicia 4092 B.

---

## 4. Vista física (operativa) de los archivos

Cuando el SO gestiona un archivo, trabaja con tres tipos de información:

1. **Metadata en la base de datos de todos los archivos** (la gestiona el subsistema de E/S): nombre, directorio, permisos, partición (volumen/disco) y **dirección del primer bloque**.
2. **Metadata de toda la partición/disco**, que depende del sistema de archivos. Ejemplo: la tabla **FAT**. Otros modelos guardan metadata por archivo, por ejemplo los **ínodos**.
3. **Los datos del archivo** que se está usando.

En tiempo de ejecución, el SO sube a la **RAM**:

- la metadata directa (operativa) de cada archivo en uso, junto con los usuarios que lo están usando;
- los datos de cada archivo.

Idea central: el SO nunca trabaja con el archivo "directo en el disco"; trae a la RAM lo necesario, lo procesa y lo devuelve.

Videos del PDF (Alberto Prieto, Univ. de Granada): fundamentos de SO, gestión del procesador, de la memoria, de E/S y de archivos.

---

## 5. Operar archivos con C++

### 5.1 Clases y objetos

Una **clase** es un programa que agrupa variables, constantes y funciones (métodos) para realizar una tarea compleja bien definida. Se identifica con un nombre, por ejemplo `MiClase`. Una clase define un **tipo de dato complejo**, que puede usar tipos simples (`int`, `float`, `char`) y otros complejos.

```cpp
int in1, in2;        // datos de tipo simple
TuClase ob1, ob2;    // datos de tipo complejo
```

Un **objeto** es la clase "hecha realidad" en tiempo de ejecución: la clase es el molde y el objeto es la pieza fabricada con ese molde.

### 5.2 Clases para entrada/salida con teclado y monitor

| Clase | Función | Objeto típico |
|---|---|---|
| `ostream` | escribe flujos de caracteres en el monitor (convierte los datos a caracteres) | `cout` |
| `istream` | lee flujos de caracteres del teclado (convierte caracteres a datos en RAM) | `cin` |
| `iostream` | combina las dos anteriores | `cin` y `cout` |

```cpp
#include <iostream>
using namespace std;

cout << "Hola\n";   // escribe en el monitor
cin >> miDato;      // lee del teclado (cuando pulsas Enter)
```

Si el usuario escribe `123` y pulsa Enter, el valor queda en `miDato`.

### 5.3 Clases análogas para archivos

C++ ofrece clases equivalentes para mover datos entre la RAM y los archivos:

| Clase | Función |
|---|---|
| `ofstream` | **escribe** bloques de datos en archivos (convierte los datos a bits) |
| `ifstream` | **lee** bloques de datos desde archivos (convierte bits a datos) |
| `fstream` | combina las dos anteriores |

El esquema del PDF: el **sistema de E/S (iostreams)** es el intermediario entre el **disco** (donde hay archivos, o sea, secuencias de bytes como `010110110101`) y la **memoria principal** (donde hay objetos de varios tipos: `int`, `float`, `char`, otros complejos).

Nota de corrección: el PDF escribe `#include <iotream>`; lo correcto es `#include <iostream>`. Para usar `ofstream`, `ifstream` o `fstream` se incluye además `#include <fstream>`.

Ejemplo mínimo de escritura y lectura:

```cpp
#include <iostream>
#include <fstream>
using namespace std;

int main() {
    ofstream salida("libros.txt");   // abre/crea el archivo para escribir
    salida << "1\tSO\tYo\tA1\n";     // escribe un registro
    salida.close();

    ifstream entrada("libros.txt");  // abre para leer
    string linea;
    while (getline(entrada, linea))  // lee registro por registro
        cout << linea << endl;
    entrada.close();
    return 0;
}
```

---

## 6. Ejemplo: archivo de libros de una biblioteca

Un archivo de texto con estructura de tabla, con los campos **Código, Título, Autor, Ubicación en la biblioteca** y registros como:

| Código | Título | Autor | Ubicación |
|---|---|---|---|
| 1 | SO | Yo | A1 |
| 2 | … | … | … |

Se distinguen dos vistas:

- **Vista lógica:** lo que ve el usuario en el monitor: registros (filas) con sus campos (columnas).
- **Vista física:** cómo está guardado: los registros, ya linealizados, repartidos en **bloques** del disco (bloque 0, 1, 2, …).

El último bloque ocupado (el del `Fin`) normalmente no se llena, y los bloques que siguen quedan libres. La zona sin usar dentro de ese último bloque es el "área desperdiciada" que marca el PDF con `*`: **fragmentación interna del disco**. Existe porque el bloque es la unidad mínima de transmisión y almacenamiento.

### Restricciones de hardware que hay que recordar

- **Sector:** unidad mínima de lectura/escritura en disco. `n` sectores forman un bloque.
- **Bloque:** unidad mínima de transmisión.
- **Flujo RAM ↔ Disco:** siempre en bloques.

---

## 7. Fragmentación y defragmentación

### 7.1 Situación ideal

Al inicio, el disco guarda cada archivo en **bloques consecutivos**:

```
Arch0 | Arch1 | Arch2 | Arch3 | Arch4 | ...
 0 1    2 3 4    5 6     7 8     9 10
```

Esto es lo más rápido: el cabezal lee todo de corrido.

### 7.2 Con el uso, se desordena

Al eliminar archivos, insertar otros y cambiar tamaños, los bloques quedan mezclados:

```
Arch0 | vacío | Arch1 | vacío | Arch0 | Arch3 | vacío | Arch0
  0       1       2       3       4      5       6       7 ...
```

Aparecen dos problemas:

1. **Dispersión del archivo.** Los bloques de un mismo archivo quedan lejos unos de otros. Ejemplo de `Arch0`:

   | Bloque del archivo | Bloque en disco |
   |---|---|
   | 0 | 0 |
   | 1 | 1 |
   | 2 | 8 |
   | 3 | 12 |
   | 4 | 13 |

2. **Bloques vacíos intercalados:** es la **fragmentación externa** del disco (huecos entre archivos).

Ambos problemas **reducen la velocidad de acceso**, porque el cabezal tiene que saltar de un lado a otro.

### 7.3 Defragmentación

Es una rutina de mantenimiento que:

1. Coloca el contenido de cada archivo en **bloques consecutivos**.
2. Deja **espacios libres de tamaño adecuado** entre archivos, para que puedan crecer sin volver a fragmentarse enseguida.

### 7.4 Resumen de los dos tipos de fragmentación

| Tipo | Dónde ocurre | Causa |
|---|---|---|
| **Interna** | dentro del último bloque de un archivo | el bloque es la unidad mínima; el archivo no llena el bloque final |
| **Externa** | entre archivos, en el disco | huecos que dejan los archivos al borrarse, crecer o moverse |

---

## 8. Sistema de archivos FAT16

Una partición se **formatea** con un sistema de archivos. Uno clásico es **FAT** (*File Allocation Table*, tabla de asignación de archivos). En FAT16, cada dirección de bloque tiene 16 bits, por lo que se pueden ubicar hasta 2¹⁶ = 65 536 bloques.

Al inicio de la partición hay una **tabla FAT** que sirve para saber **dónde está cada bloque de cada archivo**. Funciona como una **lista enlazada**:

- El **primer bloque** de un archivo se guarda en su **metadata** (por ejemplo, `A01E`).
- Los **siguientes bloques** se encuentran en la tabla FAT, que tiene dos columnas:
  - **PB** (Posición de un Bloque).
  - **SB** (Siguiente Bloque de PB).

Ejemplo del PDF: el archivo empieza en `A01E`. Se recorre así:

| PB | SB |
|---|---|
| A01E | A01B |
| A01B | A013 |
| A013 | A01F |
| … | A01D |
| A01D | FFFF (último bloque) |

La cadena es: `A01E → A01B → A013 → A01F → … → A01D → FFFF`. Para leer el archivo, el SO sigue los enlaces uno por uno hasta llegar a `FFFF`.

### Valores especiales de SB

| SB | Significado |
|---|---|
| `FFFF` | el bloque PB es el **último** de un archivo |
| `0000` | el bloque PB está **libre** |
| `FFF7` | el bloque PB está **dañado** |

Ventaja de FAT: es sencillo y permite que los bloques de un archivo estén en cualquier lugar. Desventaja: para llegar al bloque número *k* hay que seguir *k* enlaces desde el principio, lo que es lento para archivos grandes. Por eso existen otras alternativas.

Otros sistemas físicos de archivos que menciona el PDF:

- **Lista de enlaces de bloques** (lo que hace FAT: `05 → 20 → 12 → …`).
- **Índices o nodos (ínodos):** cada archivo tiene una estructura con la lista de sus bloques.
- **Árboles B+:** estructuras de árbol que permiten buscar bloques muy rápido.

---

## 9. Arquitectura de un disco duro (HDD)

Un HDD (*hard disk drive*) está formado por varios **platos** (discos metálicos) apilados sobre un eje que gira (*spindle*). Cada plato tiene un **cabezal de lectura/escritura** unido a un **brazo** que se mueve en conjunto.

Estructura geométrica (de lo más grande a lo más pequeño):

- **Cilindro:** conjunto de pistas que están a la misma distancia del centro en todos los platos y caras. Todos los cabezales se mueven juntos, así que sobre un cilindro se puede leer sin mover el brazo.
- **Cara / pista (track):** cada cara de cada plato tiene círculos concéntricos llamados pistas.
- **Sector:** cada pista se divide en sectores.
- **Bloque:** conjunto de sectores contiguos.

Dimensiones físicas habituales según el PDF:

- **Sector:** usualmente 256 B (en el problema siguiente se usa 512 B, que es el valor más común hoy).
- **Bloque:** de 512 B a 64 KB.
- **Volumen:** de 1 a 2³² − 1 bloques.

Los datos se organizan por **cilindro, cara/pista, bloque, sector**.

Idealmente, un archivo guarda sus bloques de forma secuencial en el disco, pero en la práctica los bloques se ubican "donde se puede": a efectos físicos es **aleatorio**. Dónde está cada bloque lo decide el sistema físico de archivos (FAT, ínodos, árboles B+).

---

## 10. Problema: de bloque a (Cilindro, Pista, Sector)

### Enunciado

Un disco tiene geometría **(C, P, S) = (300, 2, 40)**: 300 cilindros, 2 pistas por cilindro, 40 sectores por pista. Se escriben bloques consecutivos de **4 sectores**, con 1 sector = 512 B. Los bloques se escriben **en orden** (0, 1, 2, …) a partir de la posición 0. **¿En qué (C, P, S) se escribe el bloque 155?**

La numeración empieza en 0 para todo (cilindros, pistas y sectores).

### Idea general

Tratar todo el disco como una **lista larga de sectores** numerados 0, 1, 2, 3, … y luego "partir" ese número en cilindro, pista y sector, igual que se parte un número de segundos en horas, minutos y segundos.

### Paso 1: unificar unidades a sectores

- 1 bloque = **4 sectores**
- 1 pista = **40 sectores**
- 1 cilindro = 2 pistas × 40 = **80 sectores**

### Paso 2: ¿en qué sector empieza el bloque 155?

```
sector inicial = 155 × 4 = 620
```

### Paso 3: descomponer 620 en (C, P, S)

**Cilindro:**

```
c = 620 / 80 = 7      (división entera)
sectores restantes = 620 % 80 = 60
```

Los cilindros 0 al 6 quedaron completos; el bloque cae en el cilindro 7.

**Pista:**

```
p = 60 / 40 = 1       (división entera)
sectores restantes = 60 % 40 = 20
```

La pista 0 del cilindro 7 se llenó; seguimos en la pista 1.

**Sector:**

```
s = 20
```

### Respuesta

**El bloque 155 se escribe en (7, 1, 20).**

### Comprobación

7 × 80 = 560, más 1 × 40 = 40, más 20 → 560 + 40 + 20 = **620** ✓. Y 620 / 4 = **155** ✓.

### Fórmulas generales

Con `SB` = sectores por bloque, `SP` = sectores por pista, `SC` = sectores por cilindro (`SC = P × SP`):

```
c  = (b × SB) / SC        // división entera
sR = (b × SB) % SC        // sectores restantes
p  = sR / SP              // división entera
s  = sR % SP
```

### Programa simulador `escribir.c`

Sirve para recorrer los bloques 0, 1, 2, … hasta el 155 y ver su (c, p, s). Condiciones:

1. **Entrada:** el número de bloque `b`. **Salida:** `(c, p, s)`.
2. Los bloques se escriben ordenadamente: 0, 1, 2, …, 155 (y algunos más).
3. La salida debe cumplir las restricciones del disco:
   - `0 ≤ c < 300`
   - `0 ≤ p < 2` (alterna 0, 1, 0, 1, …)
   - `0 ≤ s < 40` y **s varía de 4 en 4** (0, 4, 8, …, 36), porque cada bloque ocupa 4 sectores.
4. Resultado de la simulación: el caso de prueba **155 ≡ (7, 1, 20)** se cumple.

Ejemplos de la tabla de salida:

| Bloque | Cilindro | Pista | Sector |
|---|---|---|---|
| 0 | 0 | 0 | 0 |
| 1 | 0 | 0 | 4 |
| 9 | 0 | 0 | 36 |
| 10 | 0 | 1 | 0 |
| 19 | 0 | 1 | 36 |
| 20 | 1 | 0 | 0 |
| 155 | 7 | 1 | 20 |

Se ve el patrón: cada 10 bloques se llena una pista (40 sectores / 4), y cada 20 bloques se llena un cilindro (2 pistas × 10).

---

## 11. Problema inverso: de (C, P, S) a bloque

### Enunciado

Con el mismo disco y bloques de 4 sectores de 512 B, los bloques están en modo secuencial. Si se lee la posición **(7, 1, 20)**, **¿a qué bloque del archivo corresponde?**

### Solución

Convertir cada parte a sectores y sumar:

| Parte | Cálculo | Sectores |
|---|---|---|
| Cilindro 7 | 7 × 80 | 560 |
| Pista 1 | 1 × 40 | 40 |
| Sector 20 | 20 | 20 |
| **Total** | | **620** |

Luego se pasa de sectores a bloques dividiendo por los sectores de un bloque:

```
b = 620 / 4 = 155
```

**Respuesta: bloque 155.** (Coincide con el problema anterior, como era de esperar: es el camino contrario.)

### Fórmula general

```
b = (c × P × S + p × S + s) / SB
```

Donde `P` = pistas por cilindro (2), `S` = sectores por pista (40) y `SB` = sectores por bloque (4).

Nota de corrección: en el PDF la fórmula aparece como `(c*P*S + p*S + S)/SB`, con una `S` mayúscula al final. Ahí debe ir **`s` minúscula**, el sector concreto que se lee (en el ejemplo, 20), no el total de sectores por pista.

### Programa simulador `leer.c`

Recorre posiciones (c, p, s) en orden y calcula el bloque correspondiente:

1. **Entrada:** `(c, p, s)`. **Salida:** `b`.
2. Las entradas recorren la geometría ordenadamente:
   - `0 ≤ c < 300`, pero para la prueba se usa `C = 8` (basta para cubrir el caso `c = 7`).
   - `0 ≤ p < 2`.
   - `0 ≤ s < 40`, con `s` variando de 4 en 4 (porque `SB = 4`).
3. La salida `b` crece de 1 en 1: 0, 1, 2, …
4. La fórmula suma los sectores de los cilindros completos, de las pistas completas y los del sector actual, y convierte a bloques dividiendo entre `SB = 4`.
5. Caso de prueba cumplido: **(7, 1, 20) ≡ bloque 155**.

---

## 12. Resumen de relaciones clave (para repasar rápido)

- Bit → Byte (8 b) → KB (1024 B) → MB → GB → TB.
- Texto plano: 7 bits por carácter con ASCII; binario: necesita un formato explícito.
- Linealizar = pasar de matriz (registros/campos) a una cadena con `\t` y `\n`; luego se corta en bloques.
- Sector < bloque (n sectores) < pista < cilindro < disco.
- Fragmentación **interna** = sobra dentro del último bloque. Fragmentación **externa** = huecos entre archivos.
- FAT: primer bloque en la metadata; el resto se encadena en la tabla FAT; `FFFF` = fin, `0000` = libre, `FFF7` = dañado.
- Conversión bloque → CHS: `sector = b × SB`, luego `c = sector / SC`, `p = resto / SP`, `s = resto % SP`.
- Conversión CHS → bloque: `b = (c × P × S + p × S + s) / SB`.

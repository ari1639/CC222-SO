# Directorios: explicación detallada

> Material base: `00Directorios.pdf` (apuntes de Luis Zelaya, Silberschatz caps. 14 y 15) y `01Directorios.pdf` (Lección 12 de la UC3M).
> Se juntaron en un solo documento porque tratan el mismo tema: las notas de 00 dan la idea general y las diapositivas de 01 la desarrollan.

---

## 1. ¿Por qué hacen falta los directorios?

Un disco puede guardar miles de archivos. Si todos estuvieran en un mismo "montón", sería imposible encontrar, organizar o proteger algo. La solución es agrupar los archivos en **directorios** (carpetas), que a su vez pueden contener otros directorios.

Hay un segundo problema que se ve en la diapositiva "Organización de ficheros": hay que **localizar** un archivo rápido a partir de su nombre. Se usan dos ayudas:

- **Extensiones** (`.doc`, `.jpg`): organizan por *tipo* de archivo.
- **Directorios**: la "metáfora de la carpeta con documentos", organizan por *agrupación lógica*.

---

## 2. Concepto de directorio

**Directorio.** Es un objeto del sistema de archivos que relaciona, de forma única (unívoca), el **nombre que el usuario le da a un archivo** con su **descriptor interno**. En otras palabras: es la "agenda" que dice "el archivo llamado `notas.txt` es el que está descrito por tal estructura".

**Descriptor interno.** Es la estructura que el sistema operativo usa por dentro para manejar un archivo: dónde están sus bloques, su tamaño, permisos, etc. (en UNIX es el **nodo-i**, en NTFS la **entrada de la MFT**). El usuario nunca ve este descriptor; solo ve el nombre.

Características que da la lección:

- Los directorios **organizan** y dan información sobre cómo está estructurado el sistema de archivos.
- Un directorio tiene **una entrada por cada archivo** que contiene.
- Cada entrada guarda: el descriptor interno del archivo y, posiblemente, algunos atributos del archivo.

### El directorio como tabla (visión de las notas 00)

Las notas lo explican con la analogía de una tabla:

| | Metadata lógica | Posición del primer bloque en disco |
|---|---|---|
| fila: archivo A | … | … |
| fila: subdirectorio B | … | … |

- Las **filas** son los archivos o subdirectorios que contiene.
- Las **columnas** son la metadata y la posición del primer bloque de cada uno.
- Todo el conjunto forma un **árbol**: hay una **raíz**, los subdirectorios son las **ramas** y los archivos son las **hojas**.

La **metadata** (ya vista en el tema de Archivos) son datos *sobre* los datos: nombre, tamaño, fechas, dueño, permisos, ubicación.

---

## 3. Archivos abiertos: la tabla descriptora en la RAM

Cuando un programa **abre** un archivo, el sistema operativo no vuelve a buscarlo cada vez en el disco. Carga su información en la RAM.

**Tabla descriptora de archivos.** Es una tabla en la RAM donde cada fila guarda la metadata (localización y datos de operación) de un archivo **abierto**. A cada fila se le asigna un número, el **descriptor de archivo**, que **solo vale en tiempo de ejecución** (es el número que devuelve `open()` y que luego usas en `read(fd, …)`).

Regla importante de las notas: **si la metadata cambia en la RAM, se actualiza en el archivo físico del disco**. Así el disco y la RAM no quedan desincronizados.

---

## 4. Cómo se organiza la información dentro de un disco

Las notas describen el orden en que se guarda todo:

1. **Al inicio**, la metadata de la **estructura de acceso a los bloques**: puede ser **ínodos**, **FAT** (enlace de bloques), **árbol B** u otro método.
2. Luego, la **metadata de navegación** de cada archivo contenido (los directorios). Los datos de archivos muy pequeños a veces se guardan junto con esta metadata para ahorrar bloques.
3. Al final, la **data** (contenido real) de cada archivo.

---

## 5. Operaciones sobre los registros de un archivo

Las notas incluyen una lámina con las operaciones que se pueden hacer sobre los **registros** (filas) de un archivo:

| Operación | Qué hace |
|---|---|
| Recuperar todo | Trae todos los registros del archivo |
| Recuperar uno | Trae un registro específico |
| Recuperar siguiente | Trae el siguiente registro en una secuencia lógica; es la que usan los formularios y programas que hacen búsquedas |
| Recuperar previo | Igual que la anterior, pero hacia atrás |
| Insertar uno | Agrega un registro nuevo |
| Borrar uno | Elimina un registro existente |
| Actualizar uno | Recupera un registro, cambia uno o más campos y lo vuelve a escribir |
| Recuperar varios | Trae un número determinado de registros |

### Objetivos de un sistema de gestión de archivos

La segunda lámina lista lo que debe lograr un sistema de gestión de archivos:

- Cubrir las necesidades de gestión de datos (almacenar y hacer las operaciones anteriores).
- Garantizar, en lo posible, que los datos de los archivos sean válidos.
- Optimizar el rendimiento (productividad global y tiempo de respuesta).
- Dar soporte de E/S para distintos tipos de almacenamiento.
- Minimizar o eliminar la pérdida o destrucción de datos.
- Ofrecer un conjunto estándar de rutinas de interfaz de E/S.
- Dar soporte de E/S a múltiples usuarios en sistemas multiusuario.

---

## 6. Visión lógica de los directorios

- El esquema es **jerárquico**.
- Al **abrir un fichero**, el SO busca su nombre en la estructura de directorios.
- Operaciones sobre un directorio: **crear** (insertar) y **borrar** (eliminar), **abrir y cerrar**, **renombrar**, **leer entradas**.

Ventajas de la organización jerárquica:

1. **Simplifica el nombrado**: los nombres solo tienen que ser únicos *dentro de su directorio*, no en todo el sistema.
2. **Agrupa lógicamente**: ficheros del mismo usuario, o de la misma aplicación, juntos.

---

## 7. Alternativas de estructura de directorios

La lección las presenta de la más simple a la más general.

### 7.1 Un único nivel

Un solo directorio para **todos los usuarios**.

```
[ carta.doc | listado.xls | notas.txt | foto.jpg ]
```

Problema: **alta probabilidad de coincidencia de nombres**. Si dos usuarios quieren llamar `foto.jpg` a su archivo, solo uno puede.

### 7.2 Dos niveles

Un **directorio por cada usuario**, y arriba un directorio general que los lista (ejemplo: `daniel` y `carlos`).

```
        [ daniel | carlos ]
         /              \
[carta.doc|listado.xls|notas.txt|foto.jpg]   [foto.jpg|foto.jpg]
```

- El camino de acceso puede ser **automático o manual**.
- El **mismo nombre de archivo puede repetirse** entre usuarios (cada uno en su directorio).
- La búsqueda es eficiente, pero hay **problemas de agrupación**: un usuario no puede organizar sus propios archivos en categorías.

### 7.3 Estructura de árbol

La que usan la mayoría de sistemas. Un directorio puede contener archivos **y otros directorios**, con **raíz** única.

Ventajas: **búsqueda eficiente** y **agrupación** libre. Introduce los conceptos de **nombre absoluto y relativo** y de **directorio de trabajo** (sección 8).

### 7.4 Grafo acíclico

Permite que **archivos y subdirectorios estén compartidos**: un mismo archivo aparece en dos lugares distintos del árbol. En la figura de la lección, el archivo `claves` es alcanzable desde `marivi`, `miguel` y `elvira`. "Acíclico" significa que no hay bucles (no se puede volver a un directorio siguiendo enlaces hacia abajo).

La lección aclara que **este concepto no es visible para el usuario en Windows** (en Windows los accesos directos son otra cosa).

### 7.5 Grafo generalizado

Es la versión sin la restricción de no tener ciclos. Es poderosa pero peligrosa: los recorridos pueden entrar en bucles infinitos (ver sección 9).

---

## 8. Nombres jerárquicos

**Nombre absoluto.** Es el nombre del archivo **escrito desde la raíz**, con el camino completo. La raíz se escribe `/` en Linux y `\` en Windows. Ejemplo: `/users/miguel/claves`.

**Nombre relativo.** Es el nombre **a partir de un directorio distinto de la raíz**: el directorio de trabajo. Ejemplo: si estamos en `/users/`, el nombre relativo `miguel/claves` equivale al absoluto `/users/miguel/claves`.

**Directorio de trabajo (o actual).** Es el directorio "en el que estás parado" cuando escribes un nombre relativo. En Linux se ve con `pwd`.

Directorios especiales:

| Símbolo | Significa | Ejemplo |
|---|---|---|
| `.` | el directorio de trabajo | `cp /users/miguel/claves .` copia el archivo al directorio actual |
| `..` | el directorio padre | `ls ..` lista el directorio de arriba |
| HOME | el directorio base del usuario | donde caes al iniciar sesión |

### Comandos de la lección (árbol)

```bash
cd /spell/mail/prog     # cambio con nombre absoluto
cd prog                 # cambio con nombre relativo (desde el directorio actual)
rm  <nombre-fichero>    # borrar un fichero
mkdir <nombre_dir>      # crear subdirectorio
rm -r mail              # borrar subdirectorio y todo lo que contiene
```

Ejemplo completo:

```bash
cd /spell/mail
mkdir count
ls /spell/mail/count
```

Diferencia a recordar: `rm -r` borra el directorio **con** su contenido; la llamada al sistema `rmdir()` solo borra un directorio **vacío**.

---

## 9. Enlaces (links) en grafos acíclicos

**Enlace (link).** Es un nombre extra para un mismo archivo. La lección distingue dos formas de implementarlo:

1. **Enlace físico (hard link).** Hay **un único archivo** y un **contador de enlaces** dentro de su descriptor. Cada nombre es una entrada de directorio que apunta al mismo descriptor. Todos los nombres son "iguales": **el sistema no registra cuál fue el original**.
2. **Enlace simbólico.** Se crea un **archivo nuevo** cuyo contenido es el nombre del archivo destino. Es como un "atajo": si se borra el destino, el atajo queda apuntando a nada.

### Borrado de enlaces: tres políticas posibles

- **a)** Decrementar el contador; **si llega a 0, borrar el archivo** (es la que usa UNIX con enlaces físicos).
- **b)** Recorrer todos los enlaces y borrarlos todos.
- **c)** Borrar solo ese enlace y dejar los demás (puede dejar enlaces "colgando").

### El gran problema: los bucles

Si se permiten enlaces a directorios, puede formarse un ciclo (A contiene B y B contiene un enlace a A). Un programa que recorra el árbol no terminaría nunca. Soluciones:

- Permitir enlaces **solo a ficheros**, no a subdirectorios.
- Usar un **algoritmo de detección de bucles** cada vez que se crea un enlace.

### Limitación en UNIX

Los enlaces **físicos** solo pueden hacerse **dentro del mismo sistema de ficheros** (porque el número de nodo-i solo tiene sentido dentro de una partición).

---

## 10. Cómo se guarda un directorio en el disco

Tanto la estructura de directorios como los archivos **residen en disco**. Hay dos alternativas de implementación:

- Usar **bloques especiales** con la información del directorio.
- Usar **un archivo cuyo contenido es el directorio** (es lo que hace UNIX: un directorio es un archivo especial).

Información típica en un directorio: nombre, tipo, dirección, longitud máxima y actual, tiempos de acceso y modificación, dueño, etc. Si el directorio es un archivo, la mayoría de estos datos son metadatos de ese archivo.

Según cómo estén guardados los archivos en disco, el directorio cambia. La lección muestra tres casos:

### 10.1 Directorio para ficheros contiguos

Se asume que **todo archivo se guarda en bloques consecutivos**. La entrada solo necesita:

- Atributos del fichero.
- Identificador del **primer bloque**.
- **Tamaño** del fichero.

Con eso se sabe dónde empieza y cuánto ocupa. Ejemplo: el formato **ISO-9660** de CD-ROM, con campos longitud, ubicación, tamaño, fecha y nombre.

### 10.2 Directorio para ficheros enlazados

Los bloques **no son contiguos** y se enlazan como lista (cada bloque dice cuál es el siguiente). La entrada guarda:

- Atributos, **número del primer bloque** y tamaño.

Ejemplo: **FAT**, con campos nombre, tipo, atributos, hora, fecha, nº del primer bloque y tamaño. El resto de la cadena se sigue en la tabla FAT (como se vio en el tema de Archivos).

### 10.3 Directorio para ficheros indexados

Es la **alternativa más usada**. La entrada es mínima:

- **Nombre**.
- **Identificador de los metadatos** del fichero (nodo-i, entrada MFT…).

```
[ Id nodo-i | Nombre ]
```

Ventajas:

- **No hay que modificar el directorio** cuando cambian los atributos de un fichero (están en el nodo-i).
- **Tampoco** cuando el fichero cambia de longitud.
- Un **nodo-i puede representar un directorio o un fichero**: facilita construir sistemas jerárquicos.
- La **longitud de los nombres no está predeterminada**.
- Es **fácil crear sinónimos** (varios nombres para el mismo archivo = enlaces físicos).

### Qué se busca al diseñar un directorio

- **Eficiencia:** localizar un fichero rápido.
- **Nombrado:** cómodo para el usuario (mismo nombre para archivos distintos de usuarios distintos, nombres distintos para el mismo archivo, longitud variable).
- **Agrupación:** juntar archivos por propiedades (programas, juegos…).
- **Estructurado:** operaciones bien definidas y ocultación de detalles.
- **Sencillez:** la entrada de directorio lo más simple posible.

---

## 11. Interpretación de nombres en UNIX: paso a paso

En UNIX cada directorio es un archivo con pares **`<número de nodo-i, nombre>`**. El directorio raíz `/` se carga inicialmente en memoria. Un directorio ocupa más o menos bloques según **cuántos archivos tiene** y **qué tan largos son los nombres**, y la **búsqueda dentro de un directorio es secuencial** (se recorre entrada por entrada).

La lección resuelve: **localizar el nodo-i del fichero `/users/daniel/notas.txt`**.

**Paso 1.** Se parte del nodo-i 2 (la raíz). Se lee su contenido:

| nombre | nodo-i |
|---|---|
| `.` | 2 |
| `..` | 2 |
| tmp | 25 |
| users | 80 |
| bin | 37 |

Se busca `users` → **nodo-i 80**.

**Paso 2.** Se lee el nodo-i 80 (directorio `users`) y su contenido:

| nombre | nodo-i |
|---|---|
| `.` | 80 |
| `..` | 2 |
| carlos | 88 |
| daniel | 121 |

Se busca `daniel` → **nodo-i 121**.

**Paso 3.** Se lee el nodo-i 121 (directorio `daniel`) y su contenido: entre sus entradas están `proy` (21) y **`notas.txt` (33)**.

**Paso 4.** Se llega al **nodo-i 33**, que describe el archivo `notas.txt`; desde él se acceden sus datos (en la figura, el texto "Daniel 10.0").

Dos observaciones:

- La lección advierte que **recorrer cada directorio puede implicar más de una lectura a disco**, según su tamaño.
- En la figura, la entrada `.` del directorio 121 aparece como 88; por coherencia con los otros directorios debería ser **121** (cada directorio se apunta a sí mismo con `.`). Parece una errata de la diapositiva.

Cada componente del camino cuesta como mínimo leer el nodo-i y luego el bloque de datos del directorio, por eso los caminos muy largos son más lentos de resolver.

---

## 12. Jerarquía de directorios y montaje

### ¿Un solo árbol para todo?

- **Windows:** un árbol **por dispositivo lógico** (unidad): `C:\users\miguel\claves`, `J:\pepe\tmp`.
- **UNIX/Linux:** **un único árbol para todo el sistema**: `/users/miguel/claves`, `/pepe/tmp`.

Para construir ese árbol único en UNIX hacen falta dos servicios:

```bash
mount /dev/hda /users     # engancha la partición en el directorio /users
umount /users             # la desengancha
```

**Montar (mount).** Es "conectar" el sistema de archivos de una partición (volumen) en un directorio del árbol ya existente, llamado **punto de montaje**. Desde ese momento, el contenido de la partición aparece como si fuera parte de ese directorio.

Ejemplo de la lección: el volumen raíz (`/dev/hd0`) tiene `/lib`, `/bin`, `/usr`; hay otro volumen sin montar (`/dev/hd1`) con `/d1`, `/d2`, `/d3` (y dentro de `d3`, `f1` y `f2`). Tras `mount /dev/hd1 /usr`, quedan `/usr/d1`, `/usr/d3`, `/usr/d3/f1`, `/usr/d3/f2`. Lo que hubiera originalmente en `/usr` queda **oculto** mientras el volumen esté montado.

Ventajas: **imagen única del sistema** y se **oculta el tipo de dispositivo** (el usuario no sabe si es un disco, un pendrive o una red).
Desventajas: **complica la traducción de nombres** y causa problemas para **enlaces físicos** entre ficheros (no se pueden hacer entre volúmenes distintos).

### Sistemas de ficheros y particiones

**Volumen.** Es un conjunto coherente de metainformación y datos. Cada sistema de archivos reparte su volumen en zonas:

**MS-DOS (FAT):**

```
| Boot | Dos copias de la FAT | Directorio Raíz | Datos y Directorios |
```

**UNIX:**

```
| Boot | Superbloque | Mapas de bits | Nodos-i | Datos y Directorios |
```

- **Boot:** código para arrancar.
- **Superbloque:** guarda la información general del sistema de archivos (tamaños, cantidad de bloques y nodos-i, etc.).
- **Mapas de bits:** indican qué bloques y nodos-i están libres u ocupados (un bit por elemento).
- **Nodos-i:** la tabla de descriptores de archivos.
- **Datos y directorios:** el contenido real.

(En MS-DOS las **dos copias de la FAT** sirven de respaldo: si una se daña, queda la otra.)

---

## 13. Manipulación de directorios desde C (UNIX/POSIX)

Estos son los **servicios del sistema** (llamadas) que dan los programas para trabajar con directorios. Casi todas devuelven **0 si salen bien y −1 si hay error**.

| Servicio | Qué hace | Detalle importante |
|---|---|---|
| `stat(name, &buf)` / `fstat(fd, &buf)` | Obtiene información de un archivo | `S_ISDIR(s.st_mode)` es cierto si es un directorio |
| `mkdir(name, mode)` | Crea un directorio | `mode` son los bits de protección; dueño = UID/GID **efectivo** del proceso |
| `rmdir(name)` | Borra un directorio | **Solo si está vacío** |
| `opendir(dirname)` | Abre un directorio como secuencia de entradas | Devuelve `DIR *` (o `NULL` si falla); queda en la primera entrada |
| `readdir(dirp)` | Lee la siguiente entrada | Devuelve `struct dirent *` o `NULL` al terminar; avanza el puntero; solo se debe asumir el campo `d_name` |
| `rewinddir(dirp)` | Vuelve a la primera entrada | (en la lección está escrito `rewindir`; el nombre correcto es **`rewinddir`**) |
| `closedir(dirp)` | Cierra el directorio | |
| `link(existing, new)` | Crea un **enlace físico** | No registra cuál es el original; `existing` no debe ser un directorio salvo privilegios |
| `symlink(existing, new)` | Crea un **enlace simbólico** | |
| `unlink(name)` | Elimina una entrada de directorio | Decrementa el contador de enlaces; el espacio se libera cuando llega a **0** y **ningún proceso lo mantiene abierto** |
| `chdir(name)` | Cambia el directorio actual | Es el punto de partida de los nombres relativos |
| `rename(old, new)` | Cambia el nombre de un archivo | |
| `getcwd(buf, size)` | Obtiene el nombre del directorio actual | Lo guarda en `buf`; devuelve `buf` o `NULL` |

**UID/GID efectivo.** Son los identificadores de usuario y de grupo con los que el sistema considera que está actuando el proceso en este momento (pueden diferir de los del usuario real, por ejemplo con programas `setuid`). El directorio nuevo queda como propiedad de ese usuario y grupo.

Un detalle clave de `unlink`: "borrar" un archivo en UNIX es realmente **quitar un nombre**. Por eso, si un proceso tiene el archivo abierto, puede seguir usándolo aunque ya no tenga nombre; el espacio se libera recién cuando se cierra.

### Ejemplo: listar un directorio

```c
#include <sys/types.h>
#include <dirent.h>
#include <stdio.h>

#define MAX_BUF 256

void main(int argc, char **argv) {
  DIR *dirp;
  struct dirent *dp;
  char buf[MAX_BUF];

  /* imprime el directorio actual */
  getcwd(buf, MAX_BUF);
  printf("Directorio actual: %s\n", buf);

  /* abre el directorio pasado como argumento */
  dirp = opendir(argv[1]);

  if (dirp == NULL) {
    fprintf(stderr,"No puedo abrir %s\n", argv[1]);
  }
  else {
    /* lee entrada a entrada */
    while ( (dp = readdir(dirp)) != NULL)
      printf("%s\n", dp->d_name);
    closedir(dirp);
  }
  exit(0);
}
```

Cómo funciona, paso a paso:

1. `getcwd` guarda en `buf` el directorio actual y se imprime.
2. `opendir(argv[1])` abre el directorio que se pasó por la línea de comandos. Si devuelve `NULL`, no se pudo abrir (no existe o no hay permiso).
3. El `while` llama a `readdir` repetidamente: cada llamada devuelve la siguiente entrada; cuando ya no hay más, devuelve `NULL` y el bucle termina.
4. Se imprime `d_name` (el nombre) de cada una. Saldrán también `.` y `..`.
5. `closedir` libera el directorio.

Mejoras recomendables (el código de la diapositiva es solo ilustrativo): usar `int main`, incluir `<stdlib.h>` (por `exit`) y `<unistd.h>` (por `getcwd`), y comprobar que `argc >= 2` antes de usar `argv[1]`.

---

## 14. Resumen para repasar

- Directorio = tabla que une **nombre de usuario ↔ descriptor interno** (nodo-i, MFT…).
- Estructuras: un nivel → dos niveles → **árbol** → grafo acíclico (enlaces) → grafo general (bucles).
- Nombres: **absoluto** (desde la raíz) y **relativo** (desde el directorio de trabajo); `.`, `..` y HOME.
- Enlace físico: mismo descriptor + contador. Enlace simbólico: archivo que contiene la ruta destino.
- Directorios según asignación: **contiguo** (primer bloque + tamaño), **enlazado/FAT** (primer bloque), **indexado** (nombre + nodo-i, el más usado).
- UNIX resuelve un camino **entrada por entrada** leyendo nodo-i → directorio → nodo-i…
- `mount`/`umount` construyen el árbol único en UNIX; Windows usa un árbol por unidad.
- API: `stat`, `mkdir`, `rmdir`, `opendir/readdir/closedir`, `link/symlink/unlink`, `chdir`, `rename`, `getcwd`.
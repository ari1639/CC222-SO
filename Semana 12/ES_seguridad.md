# Gestión de Entrada/Salida y seguridad en sistemas operativos: explicación detallada

> Material base: `02ES-Seguridad.pdf` (Katherine Roa, *Sistemas operativos*, 2017, 4ª sección), con anotaciones en rojo del profesor.
> Tiene dos grandes partes: (A) cómo el SO maneja la **Entrada/Salida** y (B) cómo protege los **archivos** y se defiende de ataques.

---

# Parte A. Gestión de Entrada/Salida (E/S)

## 1. ¿Qué es la E/S y qué dispositivos hay?

La **CPU** procesa datos e instrucciones, pero sola no sirve de mucho: necesita **dispositivos de Entrada/Salida (E/S)** para recibir datos y entregar resultados. El documento los agrupa en tres tipos:

- **Periféricos:** permiten la comunicación entre el usuario y el computador. De **entrada**: teclado, mouse. De **salida**: impresora, pantalla.
- **Dispositivos de almacenamiento:** guardan datos de forma **no volátil** (no se pierden al apagar). **Secundario**: discos. **Terciario**: cintas y sistemas de archivo masivos.
- **Dispositivos de comunicaciones:** conectan el computador con otros mediante una red: tarjetas de red, módems.

## 2. Funciones del sistema de E/S

El sistema de E/S del SO se encarga de **facilitar el manejo** de los dispositivos. Sus funciones:

- **Comunicarse con los dispositivos** mediante comandos y **aceptar sus interrupciones** para resolver errores.
- Presentar una **interfaz fácil de usar** entre los dispositivos y el resto del sistema.
- **Optimizar** la E/S.
- Suministrar **dispositivos virtuales** que permitan acceder a cualquier tipo de dispositivo físico de forma uniforme.
- **Reconocer** la conexión de nuevos dispositivos.

## 3. Hardware de E/S

Un dispositivo de E/S tiene tres aspectos:

1. **Elemento electrónico: el controlador (o unidad de E/S).** Transfiere información entre la **memoria principal y los periféricos**, conecta el **bus** con el dispositivo y permite conectar distintos dispositivos.
2. **Elemento mecánico: el dispositivo en sí.** Se conecta a la CPU **a través del controlador**. Dato clave: **el sistema operativo trata con el controlador, no con el dispositivo**.
3. **Estandarización.** Permite usar **el mismo controlador para dispositivos distintos**, aunque sean de fabricantes diferentes.

### Controladores de dispositivos

**Controlador.** Es la **interfaz entre el dispositivo y el bus** del computador. La comunicación entre la CPU y el controlador se hace a través de **registros del controlador**, que pueden formar parte del espacio normal de direcciones de memoria o tener un espacio de direcciones especial.

Tipos de registros:

| Registro | Función |
|---|---|
| **De datos** | Guarda los datos de entrada o salida |
| **De estado** | Indica si la orden se ejecutó, si hubo errores, etc. |
| **De control** | Recibe las **órdenes** que debe realizar el controlador |

Ejemplo en la figura: el bus del sistema une CPU, memoria y controlador gráfico; un controlador de disco (con sus registros de estado, control y datos) maneja varios discos; un bus de expansión conecta periféricos como el teclado y el mouse.

## 4. Software de E/S

El **software de E/S** controla todas las acciones **desde el inicio hasta el fin** de una operación de E/S.

Para entender los detalles, el texto imagina un programa que usa el hardware directamente, sin capas de software intermedias. Ese programa tendría que encargarse de todo por su cuenta:

**Iniciación de E/S.** Cuando se ejecuta una instrucción de E/S, la CPU pasa la **dirección del dispositivo al DMA**. El DMA **pregunta al dispositivo si está disponible** (proceso llamado **selección de dispositivo**), informa a la CPU y esta anota un **código de condición** en su registro de códigos. Con eso la instrucción de E/S queda completa y **la CPU queda libre** para hacer otras cosas.

**DMA (acceso directo a memoria).** Es un componente de hardware que mueve datos entre un dispositivo y la memoria **sin que la CPU tenga que copiar byte por byte**. La CPU solo da la orden inicial y después recibe un aviso al terminar.

**Finalización de E/S.** Como el programa corre directamente sobre el hardware, **no puede bloquearse** hasta que termine la operación: la CPU sigue disponible y continúa ejecutando instrucciones, aunque **no hace trabajo útil hasta que la E/S finaliza**.

### Los tres niveles del software de E/S

El SO ordena el software de E/S en tres niveles, cada uno con función e interfaz definidas:

**1. Manejadores de interrupciones.** Tratan las interrupciones que generan los controladores.

**Interrupción.** Es una señal que un dispositivo envía a la CPU para avisar de que algo ocurrió (por ejemplo, "terminé de leer"). La CPU detiene lo que hacía y atiende ese aviso.

Cuando ocurre una interrupción hay que: **detener el proceso** que estaba corriendo, **guardar los registros**, **identificar la fuente** de la interrupción, **comunicar el evento al manejador del dispositivo** y **restaurar la ejecución de un proceso** (que no tiene por qué ser el mismo que fue interrumpido).

**2. Software de E/S independiente del dispositivo.** Sus funciones: **asignar nombres** a los dispositivos, **impedir el acceso a usuarios sin autorización** y **gestionar el almacenamiento temporal (buffers)** en memoria para evitar el acceso directo a los dispositivos.

**3. Software a nivel de usuario.** Es el medio para realizar las **llamadas al sistema operativo** y controla el acceso a dispositivos **compartidos** y **dedicados**.

## 5. Clasificación de dispositivos de E/S

La Tabla 1 los clasifica por **objetivo** y **modo de acceso**:

| Objetivo | Modo de acceso | Ejemplos |
|---|---|---|
| **Entrada** | Secuencial | Teclado, mouse, conexiones de red, cintas, discos |
| | Aleatorio | Discos |
| **Impresión** | Secuencial | Impresoras, conexiones de red, cintas, discos |
| | Aleatorio | Discos |
| **Almacenamiento** | Secuencial | Cintas, discos |
| | Aleatorio | Discos |

- **Acceso secuencial:** solo se puede leer **en orden**, como una cinta de casete.
- **Acceso aleatorio:** se puede ir **directamente a cualquier posición**, como un disco.

**Volumen de E/S.** Una unidad de un medio de E/S. Un cartucho de cinta es un *volumen de cinta*; un disco es un *volumen de disco*.

## 6. Cintas y cartuchos magnéticos

El medio es una **tira de material magnético** donde se escriben unos y ceros con grabación electromagnética. La grabación es de **pista multiplex**: hay una cabeza de lectura/escritura por pista, y cada cabeza graba o lee los bits de un byte **más información adicional para detectar y corregir errores**.

Las cintas son dispositivos de **acceso secuencial**. Operaciones posibles: **read/write** (leer/escribir), **skip** (saltar) y **rewind** (rebobinar).

### Detección y corrección de errores (anotaciones en rojo del profesor)

Las notas muestran un ejemplo sencillo de **bit de paridad**.

**Problema.** Si solo envío `01` y recibo `00`, **no tengo forma de saber** que hubo un error: ambas son secuencias válidas.

**Solución con información adicional.** Se agrega un **dígito de control** calculado a partir de los datos. En el ejemplo del profesor:

- **Al enviar:** de los 2 dígitos de datos, se calcula su **suma** y se transmite como tercer dígito. Así, `01` se envía como `011` (0 + 1 = 1).
- **Al recibir:** se leen los 3 dígitos, se **suma de nuevo** los dos primeros y se **compara con el tercero**. Si coinciden, **OK**.

Casos:

- Se recibe `011`: 0 + 1 = 1, coincide con el tercer dígito → **OK**.
- Se recibe `010`: 0 + 1 = 1, pero el tercer dígito es 0 → **no coincide → error detectado (KO)**.

(La suma es módulo 2: 1 + 1 = 0.) Este método **detecta** que algo cambió. Un detalle que conviene tener presente: detecta con seguridad un cambio de **un solo bit**; si cambian dos bits a la vez, puede no notarse. Por eso se usan códigos más fuertes en la práctica.

**Corrección.** Una vez detectado el error, se corrige con **relecturas y reenvíos**. Según la nota del profesor, esto resuelve **más del 99,9 %** de los casos.

## 7. Discos

Un disco es un objeto circular plano llamado **plato** que gira sobre su eje. Sus superficies están cubiertas de **material magnético**. Para grabar en una superficie se usa **una cabeza de lectura/escritura**, así que un byte se graba **en serie a lo largo de una pista**: la información grabada forma una **pista circular** sobre la superficie.

Diferencia importante con las cintas: **en un disco no se usa información de paridad**; en su lugar se escribe una **suma verificadora de redundancia cíclica (CRC)** junto con cada registro para detectar errores.

**CRC (Cyclic Redundancy Check).** Es un valor calculado matemáticamente a partir de todos los bytes de un bloque de datos. Al leerlos, se recalcula y se compara con el guardado; si no coinciden, el bloque está dañado. Detecta errores mucho mejor que un solo bit de paridad.

---

# Parte B. Seguridad y protección de archivos

## 8. La amenaza y el objetivo

La **interferencia de los usuarios en el acceso a los recursos** es una amenaza grave. La naturaleza de la amenaza depende del recurso y de cómo se usa. Este capítulo se centra en las amenazas al uso de la **información almacenada en archivos**, y al final trata los **ataques** hechos con caballos de Troya, virus y gusanos.

## 9. Seguridad vs. protección (distinción clave)

El texto dice que las medidas de **seguridad y protección** disminuyen las acciones negativas sobre procesos y recursos físicos. Aplicadas a información, aseguran que sea usada **solo por usuarios autorizados**, **de la manera deseada**, y que **no se destruya ni dañe**.

| | Seguridad | Protección |
|---|---|---|
| Frente a quién | **Usuarios externos** (impostores) al sistema | **Usuarios internos** (los ya registrados, incluso con poder administrativo/técnico) |
| Qué decide | Si una persona **puede volverse usuario** del sistema | **Qué puede hacer** cada usuario con cada archivo |
| Quién fija la **política** | El **administrador** del sistema (al registrar nuevos usuarios) | El **propietario del archivo** (decide quién accede y cómo) |
| **Mecanismos** | Agregar/quitar usuarios; comprobar si una persona es usuario registrado (**autenticación**); **cifrado** para la confidencialidad | Establecer o cambiar la información de **autorización** de un archivo; comprobar que cada solicitud cumple los **privilegios** del usuario |

**Política y mecanismo.** La **política** es la *regla* ("¿quién puede entrar?"); el **mecanismo** es la *herramienta* que hace cumplir la regla (autenticar, cifrar, comprobar permisos). Separarlos permite cambiar las reglas sin cambiar las herramientas.

En un SO convencional el proceso es en dos etapas:

1. **Seguridad:** al ingresar, se comprueba si la persona es un usuario registrado y, si lo es, se le asigna su **identificación de usuario**.
2. **Protección:** a partir de ahí, todo lo que concierne a la información almacenada es un asunto de protección: el SO usa la identificación del usuario para decidir si puede acceder a un archivo concreto.

Idea del texto: a un usuario autenticado se le permite usar todos los servicios del sistema, **excepto usar un archivo si el propietario no lo ha autorizado explícitamente**.

### Privilegios de acceso

Un usuario necesita compartir datos y programas con colaboradores. **Privilegio de acceso** es una especificación de la **manera** en que un usuario puede acceder a un archivo. El propietario informa al SO de los privilegios; la **función de protección** del SO guarda esa información y la usa para asegurar que **todos los accesos coincidan estrictamente** con los privilegios.

## 10. Autenticación y autorización

**Autenticación.** Es el método para **comprobar la identidad** de una persona. Como la comprobación física no es viable en los entornos actuales, se basa en suposiciones. El texto presenta dos:

- **Autenticación por conocimiento:** se supone que es quien dice ser si **sabe algo que solo el usuario debería saber** (una contraseña).
- **Autenticación por posesión:** se supone que es el usuario legítimo si **posee algo** que solo él debería tener (en el texto, este segundo método aparece sin nombre completo; se refiere a la autenticación por posesión).

Los ejemplos que da el texto son la **comprobación con contraseñas** y la **autenticación biométrica** (basada en características biológicas únicas e inalterables como las **huellas digitales, la retina o el iris**).

Precisión útil: en rigor, la **contraseña** es "algo que se sabe" (conocimiento), una **tarjeta o llave** es "algo que se tiene" (posesión) y la **biometría** es "algo que se es" (característica propia). El texto mezcla los dos últimos al explicarlos.

**Autorización.** Es el acto de **determinar los privilegios** de un usuario. Con ella se implementa la **protección**.

En casi todos los SO, la **información de validación** de un usuario es una **forma cifrada de su contraseña**. El **símbolo de autenticación** es la **identificación de usuario** que asigna el SO; el SO la recuerda hasta que el usuario sale del sistema y la usa cada vez que un usuario o un proceso solicita un recurso o servicio.

## 11. Ataques a la seguridad

**Ataque a la seguridad.** Es el intento de una persona o entidad de violar la seguridad de un sistema. A esa persona o entidad se le llama **intruso** o **adversario**.

La **comunicación** es un componente vulnerable, por eso muchos ataques se lanzan por ahí. Dos ataques evidentes: la **intercepción** de la comunicación y la **manipulación**. Ocurren sobre todo en **sistemas operativos distribuidos** (varios computadores en red).

### Clases de ataques

**Enmascaramiento.** El intruso se **hace pasar por un usuario registrado**, o peor, puede **corromper o destruir** información de ese usuario. La forma obvia es **romper la contraseña** del usuario y usarla para pasar la autenticación al entrar. Otra forma, más sutil, es mediante **programas importados** desde otro entorno de software.

**Negación del servicio (DoS, *Denial of Service*).** (En el PDF aparece como "Navegación del servicio", que es una errata; el nombre correcto es *negación del servicio*.) Se aprovecha una **vulnerabilidad en el diseño o la operación** del SO para alterar algún aspecto de su funcionamiento, de modo que **no pueda ofrecer ciertos servicios**. Puede lanzarse **corrompiendo un programa** que presta un servicio o **destruyendo la información de configuración del kernel**. Ejemplo del texto: negar el uso de un dispositivo de E/S **cambiando su entrada en la tabla de dispositivos** del kernel.

## 12. Caballos de Troya, virus y gusanos

Son tres tipos de **software malicioso**: programas o código capaces de realizar una gama de ataques.

| | Qué es | Cómo actúa | Rastreo |
|---|---|---|---|
| **Caballo de Troya** | Un programa que hace una **función legítima conocida** y además tiene una **parte oculta** dañina | Puede borrar un disco duro (viola la seguridad), bloquear o volver lento el sistema (**negación del servicio**), o **espiar el tráfico** entre el usuario y otros procesos para reunir información para un enmascaramiento. Ejemplo típico: un programa ***spoof login*** que muestra una **pantalla de inicio de sesión falsa** para que el usuario escriba su contraseña | **Fácil** de rastrear: el usuario lo carga **explícitamente**, así que se puede seguir su autor u origen |
| **Virus** | Un fragmento de código capaz de **atacar a otros programas** y **dispersarse a otros sistemas** cuando se copian o transfieren los programas | Se **adjunta** a otro programa y escribe **su propia dirección como dirección inicial de ejecución**: así toma el control, hace su trabajo y luego **pasa el control al programa genuino**. La infección consume poco CPU, por eso el usuario no nota nada. Suele permanecer **latente** hasta que un evento (una **fecha o instante específico**) lo despierta y lanza el ataque | **Más difícil** que el troyano, porque se introduce solo en otros programas |
| **Gusano** | Un programa que **se difunde a otros sistemas** explotando **huecos de seguridad**, como debilidades en las instalaciones de **creación de procesos remotos** | Se **autoduplica a ritmos altísimos**, **recargando la red** y **consumiendo CPU** durante la duplicación | **Aún más difícil** de rastrear que un virus, por su autoduplicación |

Diferencia fácil de recordar:

- **Troyano:** se hace pasar por algo útil y el usuario lo instala.
- **Virus:** necesita **infectar otro programa** (un "huésped") para propagarse.
- **Gusano:** se propaga **solo por la red**, sin necesidad de un huésped ni de que alguien lo ejecute.

---

## 13. Resumen para repasar

- E/S: **periféricos, almacenamiento y comunicaciones**. El SO trata con el **controlador**, no con el dispositivo.
- Registros del controlador: **datos, estado, control**.
- Software de E/S en 3 niveles: **manejadores de interrupciones → independiente del dispositivo → nivel de usuario**.
- Inicio de E/S con **DMA** (la CPU queda libre); fin con **interrupción**.
- Cintas: acceso **secuencial** (read/write, skip, rewind); errores detectados con **paridad**; discos: acceso **aleatorio** y **CRC**.
- **Seguridad** = contra externos (quién entra); **protección** = contra internos (qué hace cada quien).
- Autenticación: conocimiento (contraseña), posesión, biometría. Autorización: privilegios sobre archivos.
- Ataques: **enmascaramiento** y **negación del servicio**.
- Malware: **troyano** (oculto en algo legítimo), **virus** (infecta programas), **gusano** (se autoduplica por la red).
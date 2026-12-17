# Principios de seguridad de un computador: explicación detallada

> Material base: `01Seguridad.pdf` (apuntes de Luis Zelaya con capturas de su video de seguridad de computadoras).
> Se explica cada lámina y el hilo que las une: **objetivos → amenazas → 4 fases para combatirlas**.

---

## 1. La idea general: una teoría de riesgos

La seguridad de un sistema de cómputo se estudia siempre con la misma secuencia de preguntas:

1. **Objetivos de seguridad:** ¿qué queremos proteger y qué propiedades debe cumplir?
2. **Amenazas:** ¿qué cosas (causas, eventos) podrían impedir cumplir esos objetivos?
3. **Gestión del riesgo:** ¿qué hacemos frente a esas amenazas? (las 4 fases)

Las notas dicen que esto es una **teoría general** y que luego se aplica a **casos de uso** concretos, respondiendo: qué, cuándo, cómo, dónde, con qué, para qué.

Lo que se protege no es solo la información: es el **hardware, el software, el centro de cómputo y las redes**.

### La seguridad es una función del sistema operativo

Se programa principalmente en el **shell** (la parte del SO que recibe y ejecuta las órdenes del usuario), y se pueden **cargar distintos módulos de seguridad**, de forma parecida a como se carga un *driver*. Ejemplo: un **antivirus**. Estos módulos son complementarios y deben diseñarse para que **no se saboteen** entre sí ni puedan ser desactivados fácilmente.

---

## 2. Objetivos (requisitos) de seguridad

Los apuntes los llaman **requisitos u objetivos**: las necesidades que el sistema debe cumplir. Son tres, y en el video se muestran como tres círculos que se cruzan:

**Confidencialidad (privacidad).** Solo los usuarios **autorizados** pueden acceder a la información. "Acceder" incluye leer, imprimir, verla en pantalla y hasta saber que el objeto existe. Su pregunta es: *¿quién puede ver esto?*

**Integridad.** La información **no debe ser alterada por usuarios no autorizados**. "Alterar" incluye escribir, cambiar, cambiar de estado, borrar y crear. Su pregunta es: *¿quién puede modificar esto?*

**Disponibilidad.** Los elementos del sistema (hardware y software) deben estar **disponibles** para quienes están autorizados, cuando los necesiten. Su pregunta es: *¿puedo usar el sistema cuando lo necesito?*

**Autorización.** Es el permiso que se da según una clave, la ubicación física, la jerarquía, etc. Es lo que define quién es "autorizado" en las tres definiciones anteriores.

---

## 3. Amenazas a la seguridad

**Amenaza.** Situación o evento que impediría cumplir los requisitos.

Hay cuatro tipos, y cada uno ataca a uno de los tres objetivos:

| Tipo de amenaza | Qué ocurre | Objetivo que ataca | Ejemplos |
|---|---|---|---|
| **Interrupción** | Se destruye un elemento del sistema o se hace inaccesible/inútil | **Disponibilidad** | Destruir un disco duro, cortar una línea de comunicación, inutilizar el sistema de gestión de archivos |
| **Intercepción** | Una parte no autorizada (persona, programa o computador) consigue acceder a un elemento | **Confidencialidad** | Interceptar conexiones telefónicas para capturar datos de una red; copiar archivos o programas ilícitamente |
| **Alteración** | Una parte no autorizada no solo accede, sino que **falsifica** un elemento | **Integridad** | Cambiar valores en un archivo de datos; modificar un programa para que haga otra cosa; cambiar el contenido de mensajes transmitidos |
| **Invención** (suplantación o fabricación) | Una parte no autorizada **inserta objetos falsos** en el sistema | **Integridad** | Insertar mensajes falsos en una red; añadir registros a un archivo. Los apuntes dan el ejemplo de **suplantar una dirección IP** |

### Amenazas pasivas y activas

Las mismas cuatro se agrupan según si **modifican** algo o solo **observan**:

- **Pasivas:** solo **observan**, sin alterar nada. Es la **intercepción**: divulgar el contenido de mensajes o hacer análisis de tráfico (aunque no se lea el mensaje, ver *quién habla con quién y cuánto* ya da información). Son difíciles de detectar porque no dejan rastro.
- **Activas:** **modifican o afectan** el sistema: **interrupción** (disponibilidad), **alteración** (integridad) e **invención** (integridad).

### Cada amenaza sobre cada elemento del sistema

La tabla "Amenazas a la seguridad y elementos" cruza los elementos del sistema con las tres propiedades:

| Elemento | Disponibilidad | Confidencialidad | Integridad |
|---|---|---|---|
| **Hardware** | Robo o inutilización de equipos, eliminando el servicio | | |
| **Software** | Eliminación de programas, negando el acceso a los usuarios | Copias no autorizadas del software | Alterar un programa en funcionamiento para que falle o haga una tarea no pretendida |
| **Datos** | Eliminación de archivos, negando el acceso | Lecturas no autorizadas; un análisis estadístico que revela datos ocultos | Modificar archivos existentes o inventar archivos nuevos |
| **Líneas de comunicación** | Destrucción o eliminación de mensajes; líneas o redes que dejan de estar disponibles | Lectura de mensajes; observación del tráfico | Mensajes modificados, retardados, reordenados o duplicados; invención de mensajes falsos |

---

## 4. Las 4 fases de gestión de la seguridad

Es la parte central: **qué hacer frente a una amenaza**, según el momento en que estemos.

| Fase | Momento | Qué se hace |
|---|---|---|
| **1. Prevenir** (anticipar) | Antes de que haya peligro | Acciones para evitar las amenazas: diseño de seguridad, niveles de protección, tipos de control (acceso, etc.) |
| **2. Evitar** | La amenaza es **inmediata** | Monitorear (controlar) las operaciones para que la amenaza no se concrete |
| **3. Detectar y recuperar** | **Ya sucedió** un evento | Identificar el daño y aplicar medidas para resolverlo |
| **4. Ignorar** | No se hace nada | Se acepta el riesgo "con la esperanza de que no aparezca el daño" |

Sobre la fase 4: puede tener sentido cuando las estrategias de protección son **caras y trabajosas** y la **probabilidad de que ocurra la amenaza es baja**, o cuando el daño sería una simple interrupción. Es una decisión consciente, no un descuido.

Mapa de las láminas del video a cada fase:

- **Prevenir:** principios de diseño, niveles de protección, ámbito de la seguridad, tipos de control de acceso.
- **Evitar:** peligros (intrusos y software malicioso), contraseñas, detección de intrusos.

---

## 5. Prevenir (1): principios de diseño de medidas de seguridad

Cinco principios (la lámina corta el quinto en la captura, pero se completa con el contenido estándar de este tema):

**Mínimo privilegio.** Todo programa y usuario debe operar con el **menor conjunto de privilegios necesarios** para su tarea. Los derechos se obtienen **solo por permiso explícito**; por omisión debería ser "**sin acceso**". Así, si algo falla o es atacado, el daño posible es pequeño.

**Ahorro de mecanismos.** Los mecanismos de seguridad deben ser **pequeños y simples**, para que sean fáciles de verificar. Esto suele significar que sean **parte integral del diseño** y no añadidos después a un sistema ya hecho.

**Aceptación.** Los mecanismos **no deben estorbar demasiado** el trabajo de los usuarios. Si no son fáciles de usar, probablemente **no se usarán o se usarán mal** (por ejemplo, contraseñas tan difíciles que la gente las anota en un papel).

**Mediación total.** **Cada acceso** debe ser comprobado contra la información de control de acceso, incluso los accesos que ocurren fuera de la operación normal, como la **recuperación** y el **mantenimiento**. No debe haber "puertas traseras" sin verificar.

**Diseño abierto.** No se debe depender de mantener **secreto el diseño** del mecanismo. Al ser abierto, puede ser **revisado por muchos expertos** y los usuarios pueden tener confianza en él. La seguridad debe apoyarse en secretos pequeños y cambiables (como una clave), no en esconder cómo funciona el sistema.

---

## 6. Prevenir (2): niveles de protección

Qué tanto protege el sistema en ambientes **multiprogramados y en red**, de menos a más:

1. **Sin protección alguna.** Solo es apropiado si los procedimientos sensibles se ejecutan en **instantes distintos** (nunca coinciden).
2. **Aislamiento.** Cada proceso opera **separado**, sin compartir ni comunicarse con los demás. Tiene **su propio espacio de direcciones, ficheros y objetos**.
3. **Compartición completa o sin compartición.** El **propietario** de un objeto (archivo, segmento de memoria) declara si es **público o privado**.
4. **Compartición vía limitaciones de acceso.** Se verifica el permiso **de cada acceso de cada usuario sobre cada objeto**. El SO actúa como **guardián** entre usuarios y objetos.
5. **Uso limitado de un objeto.** Se limita no solo el acceso, sino también **lo que se puede hacer con él**. Ejemplo: un usuario puede **leer** un documento pero **no imprimirlo**.

---

## 7. Prevenir (3): ámbito de la seguridad de sistemas

La figura muestra dos computadores conectados, con procesos de usuario, datos y un módulo de control. Marca cuatro puntos donde debe haber seguridad:

1. **El acceso a los datos debe ser controlado** (**protección**).
2. **El acceso a las facilidades de computación debe ser controlado** (**autenticación de usuarios**): se verifica quién es el usuario antes de dejarlo usar el sistema.
3. **Los ficheros importantes deben protegerse** contra accesos no autorizados (**seguridad de ficheros**).
4. Lo mismo ocurre en el otro computador y en la **comunicación entre ellos**.

**Autenticación.** Es comprobar que una persona es quien dice ser (el siguiente paso, la autorización, decide qué puede hacer).

---

## 8. Prevenir (4): tipos de control de acceso

**Control de acceso orientado al usuario.** La técnica más común es el **registro o conexión** (*login*): se pide un **identificador de usuario (ID) y una contraseña**. El sistema permite entrar **solo si conoce el ID y el usuario conoce la contraseña asignada**. En muchas redes hay **dos niveles**: uno protege los recursos del computador desde el que se conecta el usuario, y otro protege los **recursos compartidos de la red**.

**Control de acceso orientado a los datos.** A cada usuario se le asocia un **perfil** que dice **qué operaciones tiene permitidas sobre qué archivos**. Ejemplo de la lámina: cualquier persona de administración puede ver la **lista de personal**, pero **solo algunos** pueden ver los **salarios**.

Este segundo tipo se modela con tres piezas (modelo de control de acceso para una base de datos o sistema de archivos):

- **Sujeto:** elemento capaz de acceder a los datos (un usuario, un proceso).
- **Objeto:** todo elemento sobre el que se accede de forma controlada (archivo, registro, impresora…).
- **Derecho de acceso:** la forma en que un sujeto accede a un objeto (leer, escribir, ejecutar, borrar…).

Una regla de control de acceso es siempre una combinación **sujeto + objeto + derecho**.

---

## 9. Evitar: los peligros de seguridad

**Peligro.** Situación o evento *sospechoso* que impide o puede impedir el cumplimiento de los requisitos. (Se diferencia de la *amenaza*, que es la causa en general; el peligro es la amenaza ya "cerca".)

Los dos peligros más conocidos:

- **Intrusos**
- **Software malicioso**

### Clases de intrusos

**Enmascarado.** Individuo **no autorizado** a usar el computador que logra pasar los controles de acceso para **aprovecharse de la cuenta de un usuario legítimo**. Es un externo que se disfraza de interno.

**Trasgresor.** Un **usuario legítimo** que accede a datos, programas o recursos para los que **no está autorizado**; o que sí está autorizado pero **abusa de sus privilegios** de forma maliciosa. Es un interno que se pasa de la raya.

**Usuario clandestino.** Alguien que **toma el control de supervisión del sistema** (privilegios de administrador) y lo usa para **evadir la auditoría y el control de acceso**, o para **suprimir el registro** de lo que hace.

### Cómo se protege el archivo de contraseñas

El archivo donde el sistema guarda las contraseñas es el objetivo preferido de los intrusos. Dos técnicas:

**Cifrado unidireccional.** El sistema guarda **solo una forma cifrada** de la contraseña. Cuando el usuario escribe su contraseña, el sistema **la cifra con el mismo procedimiento y compara** con el valor guardado. Es "unidireccional" porque no existe un camino para volver del valor cifrado a la contraseña original: aunque alguien robe el archivo, no obtiene las contraseñas directamente.

**Control de acceso.** El acceso al archivo que contiene las contraseñas se **limita a una o muy pocas cuentas** (las del sistema).

### Estrategias para elegir contraseñas

Cuatro técnicas básicas:

| Técnica | Idea | Comentario |
|---|---|---|
| **Educación de los usuarios** | Se insiste en que usen contraseñas **difíciles de adivinar** | Depende de la buena voluntad del usuario |
| **Contraseñas generadas por la computadora** | Un generador aleatorio produce caracteres que forman sílabas y palabras | Si son demasiado aleatorias, **no se recuerdan**; es de las de **menor aceptación** |
| **Verificación reactiva** | El sistema **ejecuta periódicamente su propio programa de adivinación** para encontrar contraseñas adivinables; **cancela** las que descubre y avisa al usuario | Corrige después del hecho |
| **Verificación proactiva** | El usuario elige su contraseña, pero **en el momento** el sistema comprueba si es permitida y **la rechaza si es débil** | Busca equilibrio entre la aceptación del usuario y la fuerza de la contraseña |

### Herramientas para detectar intrusos: registros de auditoría

**Registro de auditoría.** Es una bitácora donde el sistema anota **la actividad de los usuarios**. Dos variantes:

- **Registros de auditoría nativos:** prácticamente todos los sistemas multiusuario incluyen software de auditoría que registra la actividad de los usuarios.
- **Registros de auditoría específicos para detección:** una funcionalidad de recolección de datos que genera registros **pensados únicamente para un sistema de detección de intrusos**; sería un paquete de auditoría independiente del sistema operativo.

**Contenido de un registro de auditoría** (cada anotación incluye):

| Campo | Qué es | Ejemplo |
|---|---|---|
| **Sujeto** | Quien inicia la acción: un terminal, o un proceso que actúa en nombre de un usuario | usuario `daniel` |
| **Acción** | La operación hecha sobre un objeto | leer, escribir |
| **Objeto** | El receptor de la acción | archivos, programas, registros, impresoras |
| **Condiciones de excepción** | Si la operación falló o se rechazó, y por qué | acceso denegado |
| **Utilización de recursos** | Cantidades usadas (líneas impresas, registros leídos, tiempo de CPU…) | |
| **Sello de tiempo** | Fecha y hora exactas de la acción | |

---

## 10. Caso práctico: aplicar las 4 fases a una situación de la vida diaria

El apunte plantea: **"He sido víctima de agresión severa y robo. ¿Qué hacer?"**. Se resuelve con la misma teoría, tratando a la persona como "el sistema" y a los robos como "la amenaza".

**Primero, lo urgente: fase 3 (detectar y recuperar).** El evento ya ocurrió, así que se **identifica el daño ya hecho** y se toman medidas para resolverlo:

1. **Medicina física:** atender las lesiones.
2. **Denuncia policial.**
3. **Tratamiento psicológico.**

**Después, prevención para el futuro:**

1. **Prevenir:** acciones para evitar la amenaza: no pasar por lugares y horas desolados, llevar solo lo mínimo necesario, no exponer los bienes. (Es el principio de **mínimo privilegio** aplicado a la vida real: llevar lo mínimo.)
2. **Evitar:** cuando la amenaza es inmediata, **monitorear**, esperar o apurarse, huir o arriesgarse; es decir, decidir en el momento cómo responder al peligro.
3. **Detectar y manejar:** identificar el daño y las medidas para resolverlo. (En la nota el profesor tacha "recuperar" y escribe **"manejar"**, porque un daño como este no siempre se puede *recuperar* del todo, pero sí se puede *manejar*.)

La enseñanza del caso: las cuatro fases **no son pasos secuenciales obligatorios**; según el momento en que estés (antes, durante o después del evento) aplicas una u otra.

---

## 11. Resumen para repasar

- Triada de objetivos: **confidencialidad, integridad, disponibilidad** (+ autorización).
- Cuatro amenazas: **interrupción** (disponibilidad), **intercepción** (confidencialidad), **alteración** e **invención** (integridad). Pasiva = intercepción; activas = las otras tres.
- Cuatro fases: **prevenir, evitar, detectar/recuperar, ignorar**.
- Principios de diseño: **mínimo privilegio, ahorro de mecanismos, aceptación, mediación total, diseño abierto**.
- Niveles de protección: sin protección → aislamiento → compartición total/nula → limitaciones de acceso → uso limitado.
- Control de acceso: **orientado al usuario** (ID + contraseña) y **orientado a datos** (sujeto + objeto + derecho).
- Peligros: **intrusos** (enmascarado, trasgresor, clandestino) y **software malicioso**.
- Contraseñas: cifrado unidireccional + acceso restringido al archivo; selección: educación, generada, reactiva, proactiva.
- Auditoría: sujeto, acción, objeto, condiciones de excepción, utilización de recursos, sello de tiempo.
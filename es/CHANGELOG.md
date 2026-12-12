# Registro de cambios

[English](../CHANGELOG.md) · **Español (México)**

> Traducción de referencia. Si algo difiere, prevalece la versión en inglés, que es la que se
> publica en cada versión de GitHub.

Cada versión de RelayPad que llega al repositorio público de
[versiones de RelayPad](https://github.com/ElegantCatterpillar/RelayPad/releases). El formato
sigue [Keep a Changelog](https://keepachangelog.com/es-ES/1.1.0/) y las versiones siguen
[Versionado Semántico](https://semver.org/lang/es/) (mientras RelayPad esté en 0.x, una versión
menor puede cambiar el comportamiento).

La sección de cada versión también es el texto de su versión en GitHub, así que está escrita
para jugadores, no para desarrolladores.

## [1.1.2] - 2026-12-12

### Agregado

- **Ve todo lo que te perdiste al actualizar.** Si te saltaste algunas versiones, el panel de
  actualización ahora muestra lo que trae cada una, de la más nueva a la más vieja, en lugar de
  solo la última.

### Corregido

- La etiqueta **EN VIVO** y la frecuencia de reporte ahora van una línea arriba de los botones
  que estás presionando, así que mantener varios botones ya no las mueve ni las tapa.

## [1.1.1] - 2026-12-11

### Agregado

- **Un botón de actualización arriba de la ventana.** Cuando sale una versión nueva, se ilumina
  un botón junto a Ajustes que muestra cómo avanza la descarga. Abre un panel con lo que trae la
  versión y un botón **Instalar ahora**, para que no tengas que esperar a dejar de jugar.
  RelayPad se reinicia y tus controles se desconectan un momento.

### Cambiado

- **Las actualizaciones tienen su propia página en Ajustes.** Busca actualizaciones, sigue la
  descarga e instala desde **Ajustes › Actualizaciones**, donde también está **Instalar
  actualizaciones automáticamente** (antes estaba en General). **Acerca de** conserva la
  versión, los enlaces y los avisos legales.
- Ya no aparecen los avisos de actualización arriba del control: el panel nuevo muestra lo que
  trae una versión y, después de instalarla, en qué versión estás.

## [1.1.0] - 2026-12-10

### Agregado

- **DualShock 4 en Linux.** Un perfil con DualShock 4 ahora les da a los juegos un control de
  PlayStation también en Linux, manejado por el propio controlador de PlayStation de Linux y con
  vibración. Después de actualizar, presiona una vez **Actualizar** en el aviso de arriba de la
  ventana para que el acceso a los controles lo incluya.
- **Novedades en tu idioma.** Cuando hay una actualización, la ventana muestra lo que trae, en
  el idioma en que usas RelayPad, con un botón **Instalar**. Después de instalarse, la ventana
  te dice en qué versión estás y qué cambió. Cierra cualquiera de los dos avisos con su **✕**.
- **Aviso de acceso a los controles en Linux.** Cuando una actualización necesita un acceso
  nuevo a los controles, RelayPad te avisa una vez con una notificación y deja un botón
  **Actualizar** arriba de la ventana hasta que lo hagas.

### Cambiado

- **Un menú de perfiles más simple.** Cada perfil ocupa una línea, con un botón de descarga que
  lo guarda como archivo `.repad`, y el menú muestra el número de serie completo del control.
  **Importar perfiles** agrega uno o varios archivos.

### Corregido

- Cambiar el tipo de control (Xbox 360 o DualShock 4) de un perfil en el editor de perfiles y
  guardar ahora cambia de inmediato el control que ven los juegos, sin reconectar el control.
- El instalador y el desinstalador de Windows muestran el ícono de RelayPad en lugar del
  genérico de instalador.

## [1.0.0] - 2026-12-05

La versión de Linux. RelayPad ya funciona en Linux además de Windows, con los mismos controles y
la misma ventana. La configuración inicial es un asistente corto de tres pasos, un Control Pro de
Switch se empareja solo con tu PC desde su cable USB, y la línea de comandos `relaypad` y los
asistentes de IA pueden revisar y manejar la app mientras juegas.

### Agregado

#### Linux

- **RelayPad para Linux,** como AppImage para PC de 64 bits con Ubuntu 22.04 o más nuevo, u otra
  distribución de la misma época. Se actualiza solo, igual que la versión de Windows. Probado en
  Ubuntu 26.04 con GNOME.
- **Funcionan todos los controles:** Control Pro de Switch 2 por USB y Bluetooth, Joy-Con 2 solos
  o unidos, y Control Pro de Switch por USB y Bluetooth. Los juegos ven un control virtual de
  Xbox 360. La salida DualShock 4 sigue siendo solo de Windows por ahora; un perfil con
  DualShock 4 recibe un control de Xbox 360 en Linux.
- **Sin root para jugar:** la primera vez te pide tu contraseña una sola vez para que RelayPad
  llegue a los controles y cree controles virtuales. Después la app corre con tu usuario.
- **Los juegos solo ven el control virtual:** RelayPad oculta los controles reales a los juegos,
  a Steam y a SDL, lo que en Windows hace HidHide, para que ningún botón se lea dos veces.
- **Ayuda con el Bluetooth:** la configuración enciende el Bluetooth si está bloqueado y aplica
  un ajuste de BlueZ que necesitan los controles de Switch 2, con una barra de progreso mientras
  trabaja.
- **Conexión Bluetooth rápida** para los controles de Switch 2, sin la larga espera que agrega
  BlueZ mientras lee los servicios del control.
- **Como en casa en el escritorio:** un ícono en la bandeja con el mismo menú que en Windows,
  notificaciones con el nombre y el ícono de RelayPad, una barra de título que sigue el tema de
  la app, y enlaces, carpetas, diálogos de archivos y ajustes de Bluetooth que se abren en las
  apps de tu escritorio.
- **Cualquier jugador para cualquier control:** Linux no numera los controles de Xbox, así que
  puedes mover un control a cualquiera de los cuatro jugadores.
- **Vibración** de los juegos en el Control Pro de Switch 2 por USB.

#### Configuración inicial

- **Un asistente de tres pasos:** Preparación, Datos de uso y Controles, en Windows y en Linux.
  Los drivers (Windows) o el acceso y el Bluetooth (Linux) se instalan con una barra de progreso,
  y el último paso muestra cómo conectar cada control.
- **El ejemplo de datos de uso** se abre en un diálogo, para que el paso quepa en la pantalla.
- En Linux, la configuración distingue entre un módulo de controles virtuales que falta y un
  permiso que falta, y dice qué hacer en cada caso.

#### El Control Pro de Switch se empareja desde el cable

- **Conéctalo una vez y se empareja solo:** un Control Pro de Switch conectado por USB queda
  emparejado con el Bluetooth de esta PC, sin el botón de sincronización. Desconéctalo y presiona
  un botón: vuelve por Bluetooth. En Windows, y en Linux cuando el controlador `hid-nintendo` del
  kernel no está en uso; la mayoría de las distribuciones lo cargan, así que ahí se empareja desde
  la configuración de Bluetooth.
- **Avisos mientras se empareja:** RelayPad te avisa cuando empieza el emparejamiento (deja el
  cable conectado), cuando termina (ya puedes quitar el cable) y si falla (mantén presionado el
  botón de sincronización).
- **Olvidar también lo quita de la lista Bluetooth del sistema,** y al conectarlo de nuevo se vuelve a emparejar.

#### Línea de comandos y asistentes de IA

- **Controla RelayPad desde otros programas:** mientras la app está abierta, los programas de tu
  propio usuario pueden preguntar cómo están tus controles y cambiar lo que puedes cambiar en la
  ventana. Nada es accesible desde la red.
- **El comando `relaypad`** llega a cada acción de la ventana: estado, batería, registros,
  perfiles, jugadores, unir y separar Joy-Con, vibración, lectura NFC, respaldos de amiibo,
  ajustes y más, con salida `--json` para scripts y `relaypad watch` para ver los eventos en
  vivo. Todavía no viene en el instalador; ver
  [Controla RelayPad desde la línea de comandos](control.md).
- **Los asistentes de IA** que hablan el Model Context Protocol (MCP), como Claude Code, reciben
  los mismos comandos como herramientas con `relaypad mcp`, y pueden revisar tus controles y leer
  los registros cuando algo falla.
- **Tú permites lo que no se puede deshacer:** grabar una etiqueta, olvidar un control, borrar un
  perfil, instalar drivers y acciones parecidas abren primero un diálogo en RelayPad. Dice quién
  lo pide (la línea de comandos, un asistente de IA por su nombre u otro programa), qué quiere
  hacer y qué pasa si lo permites. Nada se ejecuta hasta que presionas Permitir.

#### Registro de actividad

- **El registro de actividad es un panel dentro de la app,** junto a los controles.
- **Copia** una fila, o todas las filas de la pestaña abierta, para pegarlas en un reporte de
  error.
- Las filas muestran el nombre completo del control, y el registro también anota las acciones de
  la propia app: la búsqueda de Bluetooth encendida o apagada, y una actualización disponible.

#### Otros

- **Graba un respaldo de amiibo sin el archivo de claves,** tal como se leyó, para pruebas. La
  etiqueta queda sin sellar y se puede volver a grabar, pero una consola no la acepta como
  amiibo. Ver [Respalda tus amiibo](amiibo-backup.md).
- El lugar de un jugador destella cuando su control se conecta o se desconecta.
- Las vistas, paneles, diálogos y menús se abren y se cierran con una animación corta.
- Un control que espera un jugador libre dice en su página cómo conseguir uno, y la pantalla
  principal muestra todos los controles mientras ninguno tiene jugador.
- Los reportes de diagnóstico opcionales indican el sistema operativo y su compilación.

### Cambiado

- **Un control que se va guarda su jugador durante 5 segundos,** así lo recupera si se reconecta
  rápido. Después, un control nuevo puede tomarlo.
- Los Joy-Con 2 unidos toman el jugador libre más bajo.
- Un par de Joy-Con 2 unidos aparece como un solo control en el selector, y cada mitad muestra su
  propia conexión y carga. Identificar hace vibrar las dos mitades.
- Cuando Windows no puede cargar el driver de controles virtuales, RelayPad deja de reintentar
  después de dos fallas y te pide reiniciar Windows, en lugar de recargar el driver en cada
  intento.

### Corregido

- **La vibración de los Joy-Con 2:** los juegos ya pueden hacerlos vibrar.
- Un control de Switch 2 al que le quitaste el cable se reconecta por Bluetooth de inmediato, en
  lugar de tardar mucho.
- Leer una etiqueta NFC con un Control Pro de Switch vuelve a funcionar cuando la primera lectura
  se atora.
- Un cable de Control Pro de Switch que no enviaba datos empieza a reportar en Linux, y el
  control vuelve a Bluetooth cuando quitas el cable.
- El texto blanco de los botones se lee bien sobre los colores de acento claros.
- Los diálogos de confirmación ya no se vuelven lentos con cada clic.
- Los dibujos de emparejamiento ya no parpadean cuando se cierra la guía.
- Cuando el control que estabas viendo se va y otro espera, la pantalla principal muestra el
  resumen en lugar de una página vacía.

## [0.3.0] - 2026-11-19

La versión del editor y del NFC: perfiles con el nombre que tú les pones, NFC y amiibo en el
Control Pro de Switch 2, el Joy-Con 2 derecho y el Control Pro de Switch, y una batería que
marca lo mismo en todos los lugares donde la ves.

### Agregado

#### NFC en los controles de Switch 2

- **El Control Pro de Switch 2 lee y escribe NFC,** por Bluetooth y con cable USB, en la misma
  pantalla de NFC.
- **El Joy-Con 2 derecho también,** solo o unido a uno izquierdo: acerca la etiqueta sobre su
  stick derecho. El Joy-Con 2 izquierdo no tiene lector NFC, y la pantalla de NFC lo indica.
- **Respalda tus propios amiibo** y graba esa copia en una etiqueta NTAG215 en blanco, sellada
  como una original, con tu propio archivo de claves. Ver [Respalda tus amiibo](amiibo-backup.md).

#### NFC (Control Pro de Switch, Switch 1)

- **Pantalla de NFC,** que se abre con un botón de la pantalla principal. El botón se habilita
  cuando el control conectado tiene lector NFC; si no, te dice por qué.
- **Lee amiibo y etiquetas:** acerca uno al control para ver qué es y, si es un amiibo, el
  nombre del personaje.
- **Uno tras otro:** el lector sigue activo después de cada lectura, y un historial lista todo
  lo que leíste, con exportación a CSV.
- **Escribe en etiquetas NTAG en blanco:** un texto corto, o el ID de
  un amiibo que leíste antes. RelayPad muestra ese texto o personaje cuando vuelve a leer la
  etiqueta. La etiqueta no es un amiibo: una Switch o un juego no la reconocen.
- **Tus etiquetas están seguras:** RelayPad se niega a escribir sobre un amiibo, una etiqueta
  bloqueada o una etiqueta que no puede escribir de forma segura, y nunca bloquea una etiqueta.
- **Funciona por Bluetooth.** Con el cable conectado, el control también necesita su conexión
  Bluetooth con esta PC; la pantalla te dice qué conectar.

#### Editor del control

- **Perfiles con nombre por tipo de control,** con un menú de perfiles rediseñado y un selector
  de control en el encabezado. Los perfiles guardados por la 0.2.0 se abren en una vista de
  solo lectura.
- **Sticks:** zonas muertas interactivas sobre una vista en vivo del stick, vista previa de la
  curva de respuesta e inversión de X y Y para cada stick por separado.
- **Botones:** un diseño compacto junto a una imagen del control físico.
- Pestañas de **Turbo** y **Macros**, cada una con una guía corta para crear uno.
- **Salida:** un diseño más claro con textos de ayuda, y **vista previa de vibración**: prueba
  ajustes de vibración sin guardar en el control que elijas antes de guardarlos.
- Descripciones emergentes en cada pestaña del editor.

#### Pantalla principal y estado

- **Cuatro jugadores, antes ocho:** un control por jugador, como en una consola. Un quinto
  control se queda conectado y espera a que se libere un jugador.
- Unión de Joy-Con 2 con un gesto.
- Botón **Desconectar** para un control conectado.
- **Interruptor de búsqueda Bluetooth:** evita que RelayPad busque controles Bluetooth mientras
  no lo necesitas.
- Botón de **Registro de actividad** en la pantalla principal; presionarlo otra vez cierra la
  ventana.
- **Pasos de emparejamiento por control en la pantalla de espera,** con tarjetas de Joy-Con 2
  y una guía que lista los pasos por USB y por Bluetooth de cada modelo.
- Botones de inicio y de regresar en la barra superior reemplazan el botón de regresar de cada
  vista.

#### Instalación y configuración

- **La configuración inicial ofrece HidHide** junto a ViGEmBus y explica para qué sirve cada
  uno. ViGEmBus es necesario; HidHide es recomendado, para que los juegos solo vean el mando
  virtual y nunca lean una pulsación dos veces. Ambos se instalan desde sus versiones oficiales,
  con la suma de verificación comprobada.
- **Al desinstalar RelayPad se vuelve a mostrar cualquier control que dejó oculto** y RelayPad
  sale de los programas permitidos de HidHide. HidHide sigue instalado, y las actualizaciones
  mantienen la configuración como está.
- **El desinstalador dice qué quita:** la app, sus accesos directos y su inicio con Windows; los
  controladores se quedan. Su casilla "Eliminar los datos de aplicación" también borra ajustes,
  registros, perfiles y copias y claves de amiibo guardados en las carpetas de RelayPad.
- El instalador y el desinstalador están en español cuando Windows lo está.

#### Otros

- Los LEDs de jugador del Control Pro de Switch se corrigen cuando no coinciden con su jugador.
- Todas las advertencias que muestra la app están traducidas (inglés y español).
- Las entradas del registro de actividad conservan el nombre de su control después de que se
  desconecta.
- Los reportes de diagnóstico opcionales también registran los tiempos de conexión Bluetooth.
- **Licencia:** RelayPad es gratis para uso personal. La licencia y los avisos de terceros
  vienen con el instalador y se enlazan desde Acerca de.
- **Reportar en GitHub:** después de un cierre inesperado, el siguiente inicio ofrece
  reportarlo; el registro de errores también tiene el botón, para todo el registro o para una
  línea. Abre un issue ya escrito con el informe de diagnóstico, con los números de serie y las
  direcciones Bluetooth ocultos.
- **Controles en el menú de la bandeja:** haz clic en un control para abrir RelayPad en él, o en
  su engrane para abrir su configuración.
- **Apoyar a RelayPad** en Acerca de abre la página de apoyo. El apoyo es opcional y no
  desbloquea nada.

### Cambiado

- **Batería:** el porcentaje se calcula una sola vez para cada control, así que la bandeja y
  cada línea del registro de actividad muestran el mismo número.
- **Las actualizaciones** vienen del repositorio público renombrado
  `ElegantCatterpillar/RelayPad`. Si la 0.2.0 no ofrece esta actualización por sí sola,
  descarga el instalador desde Releases una vez; las versiones siguientes se actualizan desde
  el nombre nuevo.
- **Ajustes → Controladores** solo lista los controladores que puedes instalar hoy (ViGEmBus y
  HidHide).
- El NFC salió del editor de perfiles a su propia vista, porque pertenece al control, no a un
  perfil.
- Se quitó la pestaña Apariencia del editor.
- Cada versión muestra el SHA-256 del instalador y un enlace a su análisis de VirusTotal.

### Corregido

- Una batería llena marca 100 % mientras carga, en lugar de quedarse en 99 % o cambiar cada
  segundo.
- La franja de lugares de jugador ya no parpadea "pendiente" mientras un control conectado
  busca su otro enlace (USB o Bluetooth) en segundo plano.
- Iniciar el NFC solo con el cable conectado ya no desconecta el Control Pro de Switch.

## [0.2.0] - 2026-10-21

La primera versión pública, para amigos: un instalador de Windows con actualizaciones
automáticas. Las actualizaciones van firmadas y la app revisa esa firma antes de instalar una;
el instalador todavía no tiene firma de código.

### Agregado

- **Controles:** Control Pro de Nintendo Switch 2 por Bluetooth LE y USB; Control Pro de
  Nintendo Switch (Switch 1) por USB y Bluetooth; Joy-Con 2 por Bluetooth LE, individual (en
  horizontal) o un izquierdo y un derecho unidos en un solo control.
- **Controles virtuales:** Xbox 360 o DualShock 4 mediante ViGEmBus, uno por control, hasta
  ocho controles a la vez, cada uno en un lugar de jugador estable. Los jugadores después del
  cuarto usuario de Xbox pasan a ser un DualShock 4.
- **Relevo entre USB y Bluetooth:** conectar o desconectar el cable mantiene el mismo control
  virtual. Conectar un Control Pro de Switch 2 por USB también lo empareja, así que el
  Bluetooth se reconecta después sin el botón de sincronización.
- **Perfiles (`.repad`):** reasignación de botones, zonas muertas y curvas de respuesta, turbo,
  macros, apuntado con giroscopio y mouse con giroscopio, vibración y LEDs de jugador, con
  importación y exportación. La calibración de los sticks se guarda por control.
- **App de bandeja:** estado con batería, LEDs de jugador, apodo, identificar (vibración),
  valores de los sticks en vivo y una ventana de diagnóstico; ventana emergente en la bandeja,
  notificaciones e inicio con Windows.
- **Posición de jugador:** mueve un control a un jugador libre o intercámbialo con el que esté
  ahí.
- **Página de Controladores:** instala, revisa y quita ViGEmBus y HidHide. HidHide oculta el
  control real para que los juegos solo vean el control virtual.
- **Emparejamiento del Control Pro de Switch 1:** la vista de estado abre "Agregar dispositivo"
  de Windows y muestra los pasos del botón de sincronización.
- **Joy-Con 2:** unir y separar desde la vista de estado; los pares unidos se recuerdan y se
  vuelven a unir.
- Porcentaje de **batería** a partir de curvas ajustadas a descargas medidas de cada modelo.
- **Registro de actividad** dividido en eventos, energía y errores, cada uno en su pestaña,
  etiquetado y filtrable por control.
- **Reportes de diagnóstico:** opcionales y solo locales; se piden en el primer inicio.
- **Idioma:** inglés y español, elegido desde la barra superior.
- **Actualizaciones automáticas** desde el repositorio público de versiones, instaladas cuando
  ningún control está en uso.

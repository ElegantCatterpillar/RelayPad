# Controla RelayPad desde la línea de comandos

[English](../control.md) · **Español (México)**

Mientras la app de RelayPad corre en la bandeja, otros programas de tu PC pueden preguntarle
cómo están tus controles y cambiar algunas cosas, las mismas que puedes cambiar en su ventana.
La línea de comandos `relaypad` usa esto, y también puede usarlo un asistente de IA (ver
[Asistentes de IA](#asistentes-de-ia)).

Solo pueden conectarse los programas que corren con tu propio usuario. Nada queda
accesible desde la red. La app sigue siendo la dueña de los controles: estos comandos nunca los
abren.

## Consigue el comando

El comando todavía no viene en el instalador. Compílalo desde el código fuente con
[Rust](https://rustup.rs):

```sh
cargo build --release -p relaypad
```

Queda en `target/release/relaypad.exe` en Windows y en `target/release/relaypad` en Linux.

## Comandos

Primero abre la app de RelayPad. Después:

| Comando | Qué hace |
|---------|----------|
| `relaypad status` | El puente, el Bluetooth y una línea por control: jugador, modelo, batería, conexión e id. |
| `relaypad activity [cantidad]` | Las entradas más recientes del registro de actividad. |
| `relaypad errors [cantidad]` | Las líneas más recientes del registro de errores. |
| `relaypad log <events\|power\|errors> [cantidad]` | Las líneas más recientes de un archivo de registro. |
| `relaypad identify [control]` | Enciende los LED de jugador del control y lo hace vibrar. |
| `relaypad listening [on\|off]` | Muestra, o activa o desactiva, la búsqueda de controles por Bluetooth. |
| `relaypad profiles [control]` | El perfil del control, su tipo de mando y los perfiles que puedes elegir. |
| `relaypad use-profile <slug> [control]` | Juega con ese perfil. Agrega `--legacy` para un perfil de antes de los perfiles con nombre. |
| `relaypad output <xbox360\|dualshock4> [control]` | Cambia el tipo de mando del perfil del control. El perfil integrado no se puede cambiar. |
| `relaypad move <control> <jugador>` | Mueve el control al jugador 1 a 4; el que estaba ahí toma su lugar. |
| `relaypad disconnect <control>` | Desconecta el control hasta que vuelva a conectarse. |
| `relaypad join <izquierdo> <derecho>` | Une un Joy-Con izquierdo y uno derecho en un solo mando. |
| `relaypad separate <control>` | Vuelve a separar los Joy-Con unidos en dos mandos. |
| `relaypad pause` / `relaypad resume` | Pausa el puente (los juegos dejan de ver los mandos virtuales) o lo reanuda. |
| `relaypad ping [control]` | Mide en milisegundos la ida y vuelta del control. |
| `relaypad rumble <porcentaje> [control]` | Hace vibrar el control un momento con esa fuerza, de 1 a 100. |
| `relaypad nickname [control]` | El apodo del control. |
| `relaypad set-nickname <nombre> [control]` | Guarda el apodo del control; `""` lo borra. |
| `relaypad nfc on [control]` / `relaypad nfc off` | Lee la siguiente etiqueta NFC o amiibo que acerques al control, o deja de leer. Nunca escribe la etiqueta; `relaypad watch` muestra lo que lee. |
| `relaypad amiibo` | Si hay llaves de amiibo cargadas y el último amiibo leído. |
| `relaypad system` | Lo que tiene tu PC: driver de mandos virtuales, Bluetooth, HidHide, si Steam está abierto y, en Linux, las reglas de acceso y BlueZ. |
| `relaypad updates` | Busca una versión más nueva de RelayPad. Si activaste instalar actualizaciones solas, la instala, como el botón de Ajustes. |
| `relaypad telemetry` | El informe de telemetría que la app escribiría ahora. |
| `relaypad settings` | Los ajustes y carpetas de la app. |
| `relaypad autostart <on\|off>` | Hace que RelayPad inicie con el sistema, o deja de hacerlo. |
| `relaypad open <status\|settings\|activity\|profiles\|nfc> [control]` | Abre la ventana en esa vista. |
| `relaypad open-folder <logs\|profiles\|amiibo>` | Abre esa carpeta en el explorador de archivos. |
| `relaypad profile <slug>` | Un perfil con todos sus ajustes, en JSON. |
| `relaypad create-profile <archivo.json>` | Guarda un perfil nuevo desde un archivo JSON con la forma que muestra `relaypad profile`, y muestra su slug. |
| `relaypad duplicate-profile <slug>` | Copia un perfil en uno nuevo. |
| `relaypad import-profile <archivo.repad>` | Importa un archivo `.repad` como perfil nuevo. |
| `relaypad convert-profile <slug> [control]` | Convierte el perfil del control de antes de los perfiles con nombre en un perfil con nombre con ese slug. |
| `relaypad profiles-folder <carpeta\|default> [--move]` | Cambia la carpeta donde se guardan los perfiles; `--move` se lleva los perfiles guardados. |
| `relaypad calibration [control]` | La calibración guardada de los sticks del control, en JSON. |
| `relaypad nfc backup [control]` / `relaypad nfc cancel-backup [control]` | Respalda el próximo amiibo que acerques al control, o lo cancela. |
| `relaypad save-backup <nombre> [control]` | Guarda en la carpeta de amiibo el amiibo que leyó el respaldo. |
| `relaypad amiibo-folder <carpeta\|default>` | Cambia la carpeta donde se guardan los respaldos de amiibo. |
| `relaypad amiibo-autosave <on\|off>` | Guarda solo cada respaldo de amiibo en la carpeta de amiibo, o deja de hacerlo. |
| `relaypad crash` | Por qué se cerró de golpe la ejecución anterior, si pasó. |
| `relaypad watch` | Muestra cada evento en el momento, hasta que presiones Ctrl+C. |
| `relaypad call <método> [params]` | Envía cualquier método de la API de control, con sus params en JSON. |

Un control se nombra con el id que muestra `relaypad status`: su número de serie, su dirección
Bluetooth (`98:B6:E9:12:34:56`) o `anon-1`. Cuando hay un solo control conectado puedes omitirlo.

Agrega `--json` a cualquier comando para recibir la respuesta de la app en JSON en lugar de
texto, para scripts. Un error llega entonces como `{"error": {"code": ..., "message": ...}}`. El
código de salida es 0 si todo salió bien, 1 cuando la app se negó o no se pudo contactar, y 2
cuando el comando mismo está mal escrito.

### Comandos que permites en la ventana

Estos no se pueden deshacer o cambian tu sistema, así que la app pregunta primero. Muestra un
diálogo con quién pide (la línea de comandos, un agente de IA con el nombre que da u otro
programa), qué quiere hacer y qué pasa si lo permites. El comando espera tu respuesta: Permitir
lo ejecuta; Denegar o dos minutos sin respuesta lo rechazan con el error `denied`.

| Comando | Qué hace |
|---------|----------|
| `relaypad write-tag <texto> [control]` | Escribe texto en la próxima etiqueta NFC que acerques al control. |
| `relaypad write-amiibo <uid-etiqueta> [control]` | Escribe el amiibo elegido en la vista NFC en la etiqueta virgen con ese UID y la bloquea para siempre. |
| `relaypad forget [control]` | Quita el emparejamiento Bluetooth del control; los perfiles, el apodo y la calibración se conservan. |
| `relaypad forget-amiibo-keys` | Borra las llaves de amiibo guardadas en este PC. |
| `relaypad delete-profile <slug>` | Borra un perfil; sus controles vuelven al predeterminado. |
| `relaypad clear-log <events\|power\|errors>` | Borra un canal de registro, incluidos los archivos anteriores. |
| `relaypad clear-activity` | Vacía la lista de actividad. |
| `relaypad clear-calibration [control]` | Borra la calibración guardada de los sticks. |
| `relaypad save-profile <slug> <archivo.json>` | Reemplaza los ajustes de un perfil con los del archivo. |
| `relaypad set-calibration <archivo.json> [control]` | Reemplaza la calibración guardada de los sticks con la del archivo (con la forma que muestra `relaypad calibration`). |
| `relaypad linux-access <on\|off> <on\|off>` | Linux: cambia las reglas de acceso y de ocultar (también pide tu contraseña). |
| `relaypad linux-bluetooth-fix` | Linux: aplica el arreglo de BlueZ y reinicia el Bluetooth. |
| `relaypad install-driver <vigembus\|hidhide>` | Windows: instala un driver. |
| `relaypad uninstall-driver <vigembus\|hidhide>` | Windows: desinstala un driver. |
| `relaypad quit` | Cierra RelayPad. |

La calibración guiada de los sticks y cargar las llaves de amiibo se quedan en la ventana:
necesitan que estés ahí.

Los métodos de la API de control detrás de los comandos son `status`, `activity`,
`recentErrors`, `readLog`, `identify`, `listening`, `setListening`, `profiles`, `setProfile`,
`setOutput`, `moveSlot`, `disconnect`, `join`, `separate`, `setPaused`, `ping`, `rumble`,
`nickname`, `setNickname`, `nfcRead`, `amiibo`, `system`, `updates`, `telemetryPreview`,
`settings`, `setAutostart`, `open`, `openFolder`, `profile`, `createProfile`,
`duplicateProfile`, `importProfile`, `convertProfile`, `setProfilesFolder`, `calibration`,
`backupNfc`, `saveNfcBackup`, `setAmiiboFolder`, `setAmiiboAutosave` y `previousCrash`, más los
que permites en la ventana: `writeNfc`, `writeAmiibo`, `forgetController`, `forgetAmiiboKeys`,
`deleteProfile`, `clearLog`, `clearActivity`, `clearCalibration`, `saveProfile`,
`setCalibration`, `linuxAccess`, `linuxBluetoothFix`, `installDriver`, `uninstallDriver` y
`quit`. Estos aceptan un param opcional `requester`,
`{"kind": "agent", "name": ...}`, `{"kind": "cli"}` o `{"kind": "program"}` (el predeterminado),
que muestra el diálogo; `relaypad call` envía cualquiera de ellos.

## Asistentes de IA

Un asistente de IA que puede ejecutar comandos, como Claude Code, puede usar los mismos comandos
`relaypad` para revisar tus controles y leer los registros cuando algo falla.

Los asistentes que hablan el Model Context Protocol (MCP) pueden recibir los mismos comandos
como herramientas: `relaypad mcp` es un servidor MCP por stdio. En Claude Code, agrégalo con la
ruta completa del comando:

```sh
claude mcp add relaypad -- C:\ruta\a\relaypad.exe mcp
```

En Linux:

```sh
claude mcp add relaypad -- /ruta/a/relaypad mcp
```

Las herramientas son `status`, `activity`, `recent_errors`, `read_log`, `identify`, `listening`,
`set_listening`, `profiles`, `set_profile`, `set_output`, `move_player`, `disconnect`, `join`,
`separate`, `set_paused`, `ping`, `rumble`, `nickname`, `set_nickname`, `nfc_read`, `amiibo`,
`system`, `check_updates`, `telemetry_preview`, `settings`, `set_autostart`, `open_view`,
`open_folder`, `read_profile`, `create_profile`, `duplicate_profile`, `import_profile`,
`convert_profile`, `set_profiles_folder`, `calibration`, `backup_nfc`, `save_nfc_backup`,
`set_amiibo_folder`, `set_amiibo_autosave` y `previous_crash`, más `write_nfc_text`,
`write_amiibo`, `forget_controller`, `forget_amiibo_keys`, `delete_profile`, `clear_log`,
`clear_activity`, `clear_calibration`, `save_profile`, `set_calibration`, `linux_access`,
`linux_bluetooth_fix`, `install_driver`, `uninstall_driver` y `quit`, que están marcadas como
destructivas y esperan a que las permitas en la ventana. El diálogo nombra al asistente con el
nombre que da su cliente; RelayPad no puede comprobar ese nombre, así que permite solo lo que
pediste. Necesitan la app abierta, igual que los comandos.

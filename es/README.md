<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="../media/lockup-dark-lg.svg" />
    <img src="../media/lockup-light-lg.svg" alt="RelayPad" width="320" />
  </picture>
</p>

<h3 align="center">Juega cualquier juego de PC con tu control de Nintendo Switch.</h3>

<p align="center">
  <a href="https://github.com/ElegantCatterpillar/RelayPad/releases/latest"><img src="https://img.shields.io/github/v/release/ElegantCatterpillar/RelayPad?label=Descargar%20para%20Windows%20y%20Linux&style=for-the-badge" alt="Descargar para Windows y Linux" /></a>
</p>

<p align="center">
  Gratis · Windows 10 y 11 · Linux · Bluetooth o USB · Se actualiza solo<br />
  <a href="https://elegantcatterpillar.github.io/RelayPad/es/">Sitio web</a> · <a href="https://elegantcatterpillar.github.io/RelayPad/es/guide/">Guía de uso</a> · <a href="#apoya-a-relaypad">Apoyar</a> · <a href="../README.md">English</a> · <b>Español (México)</b>
</p>

Ya tienes un gran control. RelayPad te deja usarlo en PC. Conecta tu Control Pro de Switch 2,
tus Joy-Con 2 o tu Control Pro de Switch y se lo presenta a tus juegos como un control de
Xbox 360 o DualShock 4, así que cualquier juego compatible con control simplemente funciona:
sin configurar cada juego, sin herramientas extra.

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="../media/screens/es/dark/status.png" />
    <img src="../media/screens/es/light/status.png" alt="Ventana de RelayPad con un Control Pro de Switch 2 en el jugador 1 por USB, lecturas de sticks en vivo y batería" width="720" />
  </picture>
</p>

## Por qué RelayPad

- **Todos los botones, todas las funciones.** Sticks, gatillos, los botones GL, GR y C de
  Switch 2, movimiento, vibración HD, LEDs de jugador y batería.
- **Inalámbrico o con cable, sin pensarlo.** Conecta el cable a mitad de la partida y sigue
  jugando: el juego nunca pierde el control.
- **Juega en compañía.** Hasta cuatro controles a la vez, cada uno con su jugador.
- **Hazlo tuyo.** Perfiles con nombre por control: reasigna botones, turbo, macros, zonas
  muertas y curvas de los sticks, apuntado con giroscopio y una vibración que puedes probar
  antes de guardar.
- **NFC y amiibo.** Lee amiibo y etiquetas con el nombre del personaje, escribe un texto en una
  etiqueta en blanco, y [respalda tus propios amiibo](amiibo-backup.md) y escríbelos en una
  etiqueta en blanco. Todo funciona en el Control Pro de Switch 2, el Joy-Con 2 derecho y
  el Control Pro de Switch (Switch 1).
- **Vive en tu bandeja.** Batería, estado y jugador de un vistazo, en español o inglés.
- **Siempre al día.** Las versiones nuevas se instalan solas cuando ningún control está en uso.

## Controles

✅ funciona · — el control no tiene ese hardware

| Control | Bluetooth | USB | Botones y sticks | Movimiento | Vibración | LEDs de jugador | Batería | NFC |
|---|---|---|---|---|---|---|---|---|
| Control Pro de Switch 2 | ✅ | ✅ | ✅ incl. GL, GR, C | ✅ | ✅ HD | ✅ | ✅ | ✅ lectura · escritura · amiibo |
| Joy-Con 2 (L) o (R) | ✅ | — | ✅ en horizontal | ✅ | ✅ | ✅ | ✅ | ✅ solo el derecho |
| Par de Joy-Con 2 (L + R como uno) | ✅ | — | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ con el derecho |
| Control Pro de Switch (Switch 1) | ✅ | ✅ | ✅ | ✅ | ✅ HD | ✅ | ✅ | ✅ lectura · escritura · amiibo |

**Lo que sigue:** los Joy-Con originales (L), (R) y los Joy-Con de NES. La
[hoja de ruta](ROADMAP.md) tiene el resto de la familia Switch.

**Otros sistemas:** RelayPad funciona en Windows y Linux. En Linux, los juegos ven un control
de Xbox 360. macOS y Android están planeados; la [hoja de ruta](ROADMAP.md) tiene los detalles.

## Empieza en 3 pasos

1. **Descarga** RelayPad de la
   [versión más reciente](https://github.com/ElegantCatterpillar/RelayPad/releases/latest): el
   instalador (`.exe`) para Windows o el `.AppImage` para Linux. En Linux, primero haz ejecutable
   el AppImage (`chmod +x RelayPad_*.AppImage`, o **Permitir ejecutar** en sus Propiedades).
2. **Sigue el asistente de configuración** la primera vez que abras RelayPad. En Windows instala
   ViGEmBus y te ofrece HidHide. En Linux te pide tu contraseña una vez, para que RelayPad use
   los controles sin ejecutarse como root, y deja listo el Bluetooth.
3. **Conecta tu control** por USB o Bluetooth. La pantalla principal te muestra los pasos para
   tu modelo.

Listo: abre tu juego y a jugar.

**Necesitas:** Windows 10 u 11 (x64), o un Linux de 64 bits igual o más nuevo que Ubuntu 22.04,
y un adaptador Bluetooth o un cable USB.

## Preguntas

**¿Es gratis?**
Sí. RelayPad es gratis para uso personal. Consulta [LICENSE](../LICENSE) (en inglés, que es el
texto que aplica).

**Windows me advierte sobre el instalador. ¿Es seguro?**
RelayPad es nuevo y su instalador todavía no tiene firma de código, así que Windows SmartScreen
puede mostrar "editor desconocido". Elige **Más información** y luego **Ejecutar de todas
formas**. Las actualizaciones sí van firmadas, y la app revisa esa firma antes de instalar una. Cada
versión muestra el SHA-256 del instalador y un análisis de VirusTotal.

**¿Qué juegos funcionan?**
Cualquier juego compatible con un control de Xbox 360 o DualShock 4, que son casi todos los
juegos de PC con soporte para control, en Steam o donde sea. En Linux, los juegos ven un control
de Xbox 360.

**¿Necesito Bluetooth?**
No siempre. El Control Pro de Switch 2 y el Control Pro de Switch funcionan con cable USB. Los
Joy-Con 2 no tienen puerto USB, así que necesitan un adaptador Bluetooth.

**¿Puedo usar varios controles a la vez?**
Sí, hasta cuatro, cada uno con su jugador. Puedes mover un control a otro jugador o intercambiar
dos desde la app.

**¿Los juegos verán dos controles?**
Puede pasar. Instala el controlador opcional **HidHide** desde **Ajustes → Controladores** y
los juegos solo verán el control de RelayPad (en los controles de Switch 2 todavía está en
pruebas). En Linux, activa **Ocultar el control real a los juegos** en **Ajustes →
Controladores**: no hace falta otro controlador.

**¿Envía mis datos a algún lado?**
No. RelayPad puede guardar un reporte de diagnóstico en tu PC si lo permites en el primer
inicio. No se sube nada.

**¿Cómo lo desinstalo?**
Desde **Configuración → Aplicaciones → Aplicaciones instaladas** en Windows. El desinstalador
quita la aplicación y sus accesos directos, vuelve a mostrar cualquier control que haya ocultado
y también puede borrar sus ajustes, registros y perfiles. ViGEmBus y HidHide siguen instalados;
quítalos antes desde **Ajustes → Controladores** en RelayPad si ya no los quieres. En Linux,
elige **Quitar** en el acceso a los controles de **Ajustes → Controladores** y luego borra el
AppImage.

## Ayuda e ideas

Empieza por [solución de problemas](https://elegantcatterpillar.github.io/RelayPad/es/guide/#troubleshooting) en la guía de uso. Si
RelayPad se cerró de forma inesperada o registró un error, **Reportar en GitHub** en la
aplicación abre un issue ya rellenado con los números de serie y las direcciones Bluetooth
ocultos.

¿Algo no funciona o quieres una función? [Abre un issue](https://github.com/ElegantCatterpillar/RelayPad/issues)
y cuéntanos tu control, tu versión de Windows o Linux y si usas USB o Bluetooth.

Lo nuevo: [registro de cambios](CHANGELOG.md) · Lo que viene: [hoja de ruta](ROADMAP.md)

## Apoya a RelayPad

RelayPad es gratis y seguirá siéndolo: el apoyo es opcional y no desbloquea nada. Lo hace una
sola persona, y cada control se prueba con hardware real antes de publicarse. El apoyo paga
exactamente tres cosas:

- **Los controles que faltan,** comprados y probados a mano para que funcionen de forma nativa
  en RelayPad: los Joy-Con (L) y (R) solos o en pareja, los Joy-Con de NES, el control de
  GameCube de Nintendo Switch Online, y los controles de Super Nintendo, Nintendo 64 y SEGA
  Genesis.
- **macOS:** los mismos controles en más computadoras.
- **Un controlador propio:** hoy los juegos ven el control a través de ViGEmBus y HidHide, dos
  controladores de otros proyectos, y ViGEmBus ya no tiene desarrollo. Un controlador propio de
  RelayPad quita esa dependencia.

[Apoya a RelayPad en Ko-fi](https://ko-fi.com/elegantoscar). Una estrella en este repositorio y recomendarlo a un amigo
también ayudan.

---

<sub>Traducción de referencia; si algo difiere, prevalece la versión en inglés. RelayPad es un
proyecto independiente, sin afiliación, respaldo ni patrocinio de Nintendo, Microsoft o Sony.
Nintendo Switch, Joy-Con y amiibo son marcas de Nintendo, Xbox de Microsoft y DualShock de Sony Interactive
Entertainment. Avisos de terceros: [THIRD_PARTY_LICENSES](../THIRD_PARTY_LICENSES). Usa
ViGEmBus y, de forma opcional, HidHide, cada uno con su propia licencia.</sub>

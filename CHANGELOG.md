# Changelog

**English** · [Español (México)](es/CHANGELOG.md)

Every RelayPad release that reaches the public
[RelayPad releases](https://github.com/ElegantCatterpillar/RelayPad/releases) repository.
The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and versions
follow [Semantic Versioning](https://semver.org/) (while RelayPad is 0.x, a minor version may
change behavior).

Each version's section is also the body of its GitHub release, so it is written for players,
not for developers.

## [1.1.2] - 2026-12-12

### Added

- **See everything you missed when you update.** If you skipped a few versions, the update panel
  now lists what each one brings, newest first, instead of only the latest.

### Fixed

- The **LIVE** label and the report rate now sit one line above the buttons you are pressing,
  so holding several buttons no longer pushes them around or covers them.

## [1.1.1] - 2026-12-11

### Added

- **An update button at the top of the window.** When a new version is out, a button next to
  Settings lights up and shows the download as it goes. It opens a panel with what the version
  brings and an **Install now** button, so you don't have to wait until you stop playing.
  RelayPad restarts and your controllers drop for a moment.

### Changed

- **Updates have their own page in Settings.** Check for updates, follow the download and
  install from **Settings › Updates**, which also holds **Install updates automatically** (it
  used to be in General). **About** keeps the version, the links and the legal notices.
- The update notices above the controller are gone: the new panel shows what a version brings,
  and after it installs, which version you are on.

## [1.1.0] - 2026-12-10

### Added

- **DualShock 4 on Linux.** A profile set to DualShock 4 now gives games a PlayStation
  controller on Linux too, run by Linux's own PlayStation driver, with rumble. After updating,
  press **Update** on the notice at the top of the window once, so controller access covers it.
- **What's new, in your language.** When an update is available, the window shows what it
  brings, in the language you use RelayPad in, with an **Install** button. After it installs,
  the window tells you which version you are on and what changed. Close either notice with its
  **✕**.
- **Controller access notice on Linux.** When an update needs new controller access, RelayPad
  says so once with a notification and keeps an **Update** button at the top of the window
  until it is done.

### Changed

- **A simpler profile menu.** Each profile sits on one line, with a download button that saves it
  as a `.repad` file, and the menu shows the controller's full serial. **Import profiles** adds
  one or more files.

### Fixed

- Changing a profile's pad type (Xbox 360 or DualShock 4) in the profile editor and saving now
  switches the pad games see right away, without reconnecting the controller.
- The Windows installer and uninstaller show the RelayPad icon instead of the generic
  installer one.

## [1.0.0] - 2026-12-05

The Linux release. RelayPad now runs on Linux as well as Windows, with the same controllers and
the same window. Setup is a short three-step wizard, a Switch Pro Controller pairs itself to
your PC from its USB cable, and the `relaypad` command line and AI assistants can check and
drive the app while you play.

### Added

#### Linux

- **RelayPad for Linux,** as an AppImage for 64-bit PCs with Ubuntu 22.04 or newer, or another
  distribution of the same age. It updates itself like the Windows version. Seen working on
  Ubuntu 26.04 with GNOME.
- **Every controller works:** Switch 2 Pro Controller over USB and Bluetooth, Joy-Con 2 alone or
  joined, and Switch Pro Controller over USB and Bluetooth. Games see a virtual Xbox 360 pad.
  DualShock 4 output stays on Windows for now; a profile set to DualShock 4 gets an Xbox 360
  pad on Linux.
- **No root to play:** the first run asks once for your password to let RelayPad reach the
  controllers and create virtual pads. After that the app runs as you.
- **Games see only the virtual pad:** RelayPad hides the real controllers from games, Steam and
  SDL, the job HidHide does on Windows, so no press is read twice.
- **Bluetooth help:** setup turns Bluetooth on if it is blocked and applies a BlueZ setting the
  Switch 2 controllers need, with a progress bar while it works.
- **Fast Bluetooth connection** for the Switch 2 controllers, without the long wait BlueZ adds
  while it reads the controller's services.
- **At home on the desktop:** a tray icon with the same menu as on Windows, notifications under
  RelayPad's name and icon, a title bar that follows the app theme, and links, folders, file
  dialogs and Bluetooth settings that open in your desktop's own apps.
- **Any player for any controller:** Linux numbers no Xbox pads, so you can move a controller
  to any of the four players.
- **Rumble** from games on the Switch 2 Pro Controller over USB.

#### Setup

- **A three-step setup wizard:** Preparation, Usage data and Controllers, on Windows and Linux.
  Drivers (Windows) or access and Bluetooth (Linux) install with a progress bar, and the last
  step shows how to connect each controller.
- **The usage-data example** opens in a dialog, so the step fits on screen.
- On Linux, setup tells a missing virtual-pad module apart from a missing permission and says
  what to do for each.

#### Switch Pro Controller pairs from the cable

- **Plug it in once and it pairs itself:** a Switch Pro Controller plugged in over USB is
  paired to this PC's Bluetooth, with no sync button. Unplug it and press a button: it comes
  back over Bluetooth. On Windows, and on Linux when the kernel's `hid-nintendo` driver is not
  in use; most distributions load it, so there you pair it from the Bluetooth settings.
- **Notices while it pairs:** RelayPad tells you when the pairing starts (keep the cable
  plugged in), when it is done (the cable can come out) and if it fails (hold the sync button
  instead).
- **Forget removes it from the system's Bluetooth list too,** and plugging it in again pairs it again.

#### Command line and AI assistants

- **Control RelayPad from other programs:** while the app runs, programs under your own user
  can ask how your controllers are doing and change what you can change in the window. Nothing
  is reachable from the network.
- **The `relaypad` command** reaches every action of the window: status, battery, logs,
  profiles, players, Joy-Con join and separate, rumble, NFC reading, amiibo backups, settings
  and more, with `--json` output for scripts and `relaypad watch` for live events. It is not in
  the installer yet; see [Control RelayPad from the command line](control.md).
- **AI assistants** that speak the Model Context Protocol (MCP), like Claude Code, get the same
  commands as tools with `relaypad mcp`, and can check your controllers and read the logs when
  something goes wrong.
- **You allow what cannot be undone:** writing a tag, forgetting a controller, deleting a
  profile, installing drivers and similar actions open a dialog in RelayPad first. It says who
  asks (the command line, an AI assistant by name, or another program), what it wants to do and
  what happens if you allow it. Nothing runs until you press Allow.

#### Activity log

- **The activity log is a panel inside the app,** next to the controllers.
- **Copy** one row, or every row of the open tab, to paste into a bug report.
- Rows show the whole controller name, and the log also records the app's own actions:
  Bluetooth listening on or off, and an available update.

#### Other

- **Write an amiibo backup without the keys file,** exactly as it was read, for tests. The tag
  stays unsealed and can be written again, but a console will not accept it as an amiibo. See
  [Back up your amiibo](amiibo-backup.md).
- A player slot flashes when its controller connects or disconnects.
- Views, panels, dialogs and menus open and close with a short animation.
- A controller waiting for a free player says on its page how to get one, and the main screen
  shows every controller while none has a player yet.
- Optional diagnostic reports name the operating system and its build.

### Changed

- **A controller that leaves keeps its player for 5 seconds,** so a quick reconnect gets it
  back. After that, a newly connected controller can take it.
- Joined Joy-Con 2 take the lowest free player.
- A joined Joy-Con 2 pair shows as one controller in the controller picker, and each half shows
  its own link and charge. Identify buzzes both halves.
- When Windows cannot load the virtual pad driver, RelayPad stops retrying after two failures
  and asks you to restart Windows, instead of reloading the driver on every try.

### Fixed

- **The Joy-Con 2 rumble:** games can make them vibrate.
- A Switch 2 controller whose cable was pulled reconnects over Bluetooth right away, instead of
  after a long wait.
- Reading an NFC tag with a Switch Pro Controller works again when the first read stalls.
- A silent Switch Pro Controller cable starts reporting on Linux, and the controller goes back
  to Bluetooth after the cable comes out.
- White button text stays readable on the light accent colors.
- The confirm dialogs no longer slow down with every click.
- Pairing drawings no longer flash when the guide closes.
- When the controller you were looking at leaves and another one waits, the main screen shows
  the overview instead of an empty page.

## [0.3.0] - 2026-11-19

The editor and NFC release: profiles you name yourself, NFC and amiibo on the Switch 2 Pro
Controller, the right Joy-Con 2 and the Switch Pro Controller, and a battery reading that is
the same everywhere you see it.

### Added

#### NFC on Switch 2 controllers

- **The Switch 2 Pro Controller reads and writes NFC,** over Bluetooth and over a USB cable,
  in the same NFC screen.
- **The right Joy-Con 2 does too,** on its own or joined with a left one: hold the tag over
  its right stick. The left Joy-Con 2 has no NFC reader, and the NFC screen says so.
- **Back up your own amiibo** and write that backup on a blank NTAG215, sealed like an
  original, with your own keys file. See [Back up your amiibo](amiibo-backup.md).

#### NFC (Switch Pro Controller, Switch 1)

- **NFC screen,** opened from a button on the main screen. The button is enabled when the
  connected controller has an NFC reader; otherwise it tells you why not.
- **Read amiibo and tags:** tap one on the controller to see what it is and, for an amiibo,
  the character's name.
- **Tap one after another:** the reader keeps going after each read, and a history lists
  everything you read, with export to CSV.
- **Write on blank NTAG tags:** a short text, or the ID of an amiibo
  you read earlier. RelayPad shows that text or character when it reads the tag again. The tag
  is not an amiibo: a Switch or a game will not recognize it.
- **Your tags are safe:** RelayPad refuses to write over an amiibo, a locked tag or a tag it
  cannot write safely, and it never locks a tag.
- **Works over Bluetooth.** With the cable plugged in, the controller also needs its Bluetooth
  connection to this PC; the screen tells you what to connect.

#### Controller editor

- **Named profiles per controller type,** with a redesigned profile menu and a controller
  picker in the header. Profiles saved by 0.2.0 open in a read-only view.
- **Sticks:** interactive deadzones on a live view of the stick, a response-curve preview,
  and X and Y inversion for each stick separately.
- **Buttons:** a compact layout next to a picture of the physical controller.
- **Turbo** and **Macros** tabs, each with a short guide on how to create one.
- **Output:** a clearer layout with help text, and **rumble preview**: try unsaved rumble
  settings on the controller you choose before saving.
- Tooltips on every editor tab.

#### Main screen and status

- **Four players, down from eight:** one controller per player, as on a console. A fifth
  controller stays connected and waits for a free player.
- Joy-Con 2 join with a gesture.
- **Disconnect** button for a connected controller.
- **Bluetooth listening switch:** stop RelayPad from looking for Bluetooth controllers while
  you do not need it.
- **Activity log** button on the main screen; pressing it again closes the window.
- **Waiting screen pairing steps per controller,** with Joy-Con 2 cards and a guide that lists
  the USB and Bluetooth steps of each model.
- Home and back buttons in the top bar replace the back button of each view.

#### Install and setup

- **First-run setup offers HidHide** next to ViGEmBus and says what each one is for. ViGEmBus is
  required; HidHide is recommended, so games see only the virtual pad and never read a press
  twice. Both install from their official, checksum-verified releases.
- **Uninstalling RelayPad shows any controller it left hidden** and removes RelayPad from
  HidHide's allowed programs. HidHide itself stays installed, and updates keep the setup as it is.
- **The uninstaller says what it removes:** the app, its shortcuts and its start-with-Windows
  entry; the drivers stay. Its "Delete the application data" box also deletes settings, logs,
  profiles and amiibo backups and keys kept in RelayPad's own folders.
- The installer and uninstaller are in Spanish when Windows is.

#### Other

- The Switch Pro Controller's player LEDs are corrected when they do not match its player.
- Every warning the app shows is translated (English and Spanish).
- Activity log entries keep the name of their controller after it disconnects.
- Optional diagnostic reports also record Bluetooth connection times.
- **License:** RelayPad is free for personal use. The license and the third-party notices come
  with the installer and are linked from About.
- **Report on GitHub:** after a crash, the next start offers to report it; the errors log has
  the button too, for the whole log or for one line. It opens a prefilled issue with the
  diagnostics report, with serial numbers and Bluetooth addresses hidden.
- **Controllers in the tray menu:** click a controller to open RelayPad on it, or its gear to
  open its settings.
- **Support RelayPad** in About opens the support page. Support is optional and unlocks
  nothing.

### Changed

- **Battery:** the percent is worked out once for each controller, so the tray and every line
  of the activity log show the same number.
- **Updates** come from the renamed public repository `ElegantCatterpillar/RelayPad`. If 0.2.0
  does not offer this update on its own, download the installer from Releases once; later
  versions update from the new name.
- **Settings → Drivers** lists only the drivers you can install today (ViGEmBus and HidHide).
- NFC moved out of the profile editor into its own view, because it belongs to the controller,
  not to a profile.
- The Appearance tab is gone from the editor.
- Each release lists the installer's SHA-256 and a link to its VirusTotal scan.

### Fixed

- A full battery reads 100 % while charging, instead of sticking at 99 % or flapping every
  second.
- The player slot strip no longer flashes "pending" while a connected controller looks for its
  other link (USB or Bluetooth) in the background.
- Starting NFC with only the cable connected no longer disconnects the Switch Pro Controller.

## [0.2.0] - 2026-10-21

The first public build, for friends: a Windows installer with automatic updates. Updates are
signed and the app checks that signature before installing one; the installer itself is not
code-signed yet.

### Added

- **Controllers:** Nintendo Switch 2 Pro Controller over Bluetooth LE and USB; Nintendo Switch
  Pro Controller (Switch 1) over USB and Bluetooth; Joy-Con 2 over Bluetooth LE, single
  (sideways) or a left and a right joined into one pad.
- **Virtual pads:** Xbox 360 or DualShock 4 through ViGEmBus, one per controller, up to eight
  controllers at once, each on a stable player slot. Players past the fourth Xbox user become a
  DualShock 4.
- **USB and Bluetooth handoff:** plugging in or unplugging the cable keeps the same virtual pad.
  Plugging a Switch 2 Pro Controller in over USB also pairs it, so Bluetooth reconnects later
  without the sync button.
- **Profiles (`.repad`):** button remapping, deadzones and response curves, turbo, macros, gyro
  aim and gyro mouse, rumble and player LEDs, with import and export. Stick calibration is
  stored per controller.
- **Tray app:** status with battery, player LEDs, nickname, identify (buzz), live stick values
  and a diagnostics window; tray popup, notifications and start with Windows.
- **Player position:** move a controller to a free player or swap it with the one there.
- **Drivers page:** install, check and remove ViGEmBus and HidHide. HidHide hides the real
  controller so games only see the virtual pad.
- **Switch 1 Pro pairing:** the status view opens Windows "Add device" and shows the sync
  button steps.
- **Joy-Con 2:** join and separate from the status view; joined pairs are remembered and
  rejoined.
- **Battery** percent from curves fitted to measured discharges for each model.
- **Activity log** split into events, power and errors, each in its own tab, tagged and
  filterable per controller.
- **Diagnostic reports:** optional and local only, asked for on first run.
- **Language:** English and Spanish, chosen from the top bar.
- **Automatic updates** from the public releases repository, installed when no controller is
  in use.

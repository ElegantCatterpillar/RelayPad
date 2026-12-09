# Control RelayPad from the command line

**English** · [Español (México)](es/control.md)

While the RelayPad tray app runs, other programs on your PC can ask it how your controllers are
doing and change a few things, the same ones you can change in its window. The `relaypad`
command line uses this, and so can an AI assistant (see [AI assistants](#ai-assistants)).

Only programs running under your own user can connect. Nothing is reachable from the
network. The app keeps owning the controllers: these commands never open them.

## Get the command

The command is not in the installer yet. Build it from the source code with
[Rust](https://rustup.rs):

```sh
cargo build --release -p relaypad
```

It lands in `target/release/relaypad.exe` on Windows and `target/release/relaypad` on Linux.

## Commands

Start the RelayPad app first. Then:

| Command | What it does |
|---------|--------------|
| `relaypad status` | The bridge, Bluetooth, and one line per controller: player, model, battery, link and id. |
| `relaypad activity [count]` | The newest entries of the activity log. |
| `relaypad errors [count]` | The newest lines of the errors log. |
| `relaypad log <events\|power\|errors> [count]` | The newest lines of one log file. |
| `relaypad identify [controller]` | Lights up the controller's player LEDs and rumbles it. |
| `relaypad listening [on\|off]` | Shows, or turns on or off, listening for Bluetooth controllers. |
| `relaypad profiles [controller]` | The controller's profile, its pad type and the profiles you can choose. |
| `relaypad use-profile <slug> [controller]` | Plays with that profile. Add `--legacy` for a profile from before named profiles. |
| `relaypad output <xbox360\|dualshock4> [controller]` | Changes the pad type of the controller's profile. The built-in profile cannot change. |
| `relaypad move <controller> <player>` | Moves the controller to player 1 to 4; whoever was there takes its place. |
| `relaypad disconnect <controller>` | Disconnects the controller until it connects again. |
| `relaypad join <left> <right>` | Joins a left and a right Joy-Con into one pad. |
| `relaypad separate <controller>` | Splits joined Joy-Con back into two pads. |
| `relaypad pause` / `relaypad resume` | Pauses the bridge (games stop seeing the virtual pads) or resumes it. |
| `relaypad ping [controller]` | Measures the controller's round trip in milliseconds. |
| `relaypad rumble <percent> [controller]` | Rumbles the controller briefly at that strength, from 1 to 100. |
| `relaypad nickname [controller]` | The controller's nickname. |
| `relaypad set-nickname <name> [controller]` | Saves the controller's nickname; `""` clears it. |
| `relaypad nfc on [controller]` / `relaypad nfc off` | Reads the next NFC tag or amiibo you hold on the controller, or stops. It never writes the tag; `relaypad watch` shows what it reads. |
| `relaypad amiibo` | Whether amiibo keys are loaded, and the last amiibo read. |
| `relaypad system` | What your PC has: virtual pad driver, Bluetooth, HidHide, whether Steam runs, and on Linux the access rules and BlueZ. |
| `relaypad updates` | Checks for a newer RelayPad. If you turned on installing updates by itself, it installs it, like the button in Settings. |
| `relaypad telemetry` | The telemetry report the app would write now. |
| `relaypad settings` | The app's settings and folders. |
| `relaypad autostart <on\|off>` | Starts RelayPad with the system, or stops doing so. |
| `relaypad open <status\|settings\|activity\|profiles\|nfc> [controller]` | Opens the window on that view. |
| `relaypad open-folder <logs\|profiles\|amiibo>` | Opens that folder in the file manager. |
| `relaypad profile <slug>` | One profile with all its settings, as JSON. |
| `relaypad create-profile <file.json>` | Saves a new profile from a JSON file shaped like `relaypad profile` prints it, and prints its slug. |
| `relaypad duplicate-profile <slug>` | Copies a profile into a new one. |
| `relaypad import-profile <file.repad>` | Imports a `.repad` file as a new profile. |
| `relaypad convert-profile <slug> [controller]` | Turns the controller's profile from before named profiles into a named profile with that slug. |
| `relaypad profiles-folder <folder\|default> [--move]` | Changes the folder profiles are saved in; `--move` takes the saved profiles along. |
| `relaypad calibration [controller]` | The controller's saved stick calibration, as JSON. |
| `relaypad nfc backup [controller]` / `relaypad nfc cancel-backup [controller]` | Backs up the next amiibo you hold on the controller, or cancels it. |
| `relaypad save-backup <name> [controller]` | Saves the amiibo the backup read into the amiibo folder. |
| `relaypad amiibo-folder <folder\|default>` | Changes the folder amiibo backups are saved in. |
| `relaypad amiibo-autosave <on\|off>` | Saves every amiibo backup into the amiibo folder by itself, or stops. |
| `relaypad crash` | Why the previous run crashed, if it did. |
| `relaypad watch` | Prints every event as it happens, until you press Ctrl+C. |
| `relaypad call <method> [params]` | Sends any method of the control API, with its params as JSON. |

A controller is named by the id `relaypad status` prints: its serial, its Bluetooth address
(`98:B6:E9:12:34:56`) or `anon-1`. When only one controller is connected you can leave it out.

Add `--json` to any command to get the app's reply as JSON instead of text, for scripts. An
error then comes as `{"error": {"code": ..., "message": ...}}`. The exit code is 0 on success,
1 when the app refused or could not be reached, and 2 when the command itself is malformed.

### Commands you allow in the window

These cannot be undone or change your system, so the app asks first. It shows a dialog with who
asks (the command line, an AI agent by the name it gives, or another program), what it wants to
do and what happens if you allow it. The command waits for your answer: Allow runs it, Deny or
two minutes without an answer refuses it with the `denied` error.

| Command | What it does |
|---------|--------------|
| `relaypad write-tag <text> [controller]` | Writes text on the next NFC tag you hold to the controller. |
| `relaypad write-amiibo <tag-uid> [controller]` | Writes the amiibo chosen in the NFC view on the blank tag with that UID and locks the tag for good. |
| `relaypad forget [controller]` | Removes the controller's Bluetooth pairing; profiles, nickname and calibration are kept. |
| `relaypad forget-amiibo-keys` | Deletes the amiibo keys saved on this PC. |
| `relaypad delete-profile <slug>` | Deletes a profile; its controllers go back to the default one. |
| `relaypad clear-log <events\|power\|errors>` | Deletes one log channel, older files included. |
| `relaypad clear-activity` | Clears the activity list. |
| `relaypad clear-calibration [controller]` | Deletes the saved stick calibration. |
| `relaypad save-profile <slug> <file.json>` | Replaces a profile's settings with the ones in the file. |
| `relaypad set-calibration <file.json> [controller]` | Replaces the saved stick calibration with the one in the file (shaped like `relaypad calibration` prints it). |
| `relaypad linux-access <on\|off> <on\|off>` | Linux: sets the access and hiding rules (asks for your password too). |
| `relaypad linux-bluetooth-fix` | Linux: applies the BlueZ fix and restarts Bluetooth. |
| `relaypad install-driver <vigembus\|hidhide>` | Windows: installs a driver. |
| `relaypad uninstall-driver <vigembus\|hidhide>` | Windows: uninstalls a driver. |
| `relaypad quit` | Quits RelayPad. |

The guided stick calibration and loading amiibo keys stay in the window: they need you there.

The control API methods behind the commands are `status`, `activity`, `recentErrors`, `readLog`,
`identify`, `listening`, `setListening`, `profiles`, `setProfile`, `setOutput`, `moveSlot`,
`disconnect`, `join`, `separate`, `setPaused`, `ping`, `rumble`, `nickname`, `setNickname`,
`nfcRead`, `amiibo`, `system`, `updates`, `telemetryPreview`, `settings`, `setAutostart`,
`open`, `openFolder`, `profile`, `createProfile`, `duplicateProfile`, `importProfile`,
`convertProfile`, `setProfilesFolder`, `calibration`, `backupNfc`, `saveNfcBackup`,
`setAmiiboFolder`, `setAmiiboAutosave` and `previousCrash`, plus the ones you allow in the
window: `writeNfc`, `writeAmiibo`, `forgetController`, `forgetAmiiboKeys`, `deleteProfile`,
`clearLog`, `clearActivity`, `clearCalibration`, `saveProfile`, `setCalibration`, `linuxAccess`,
`linuxBluetoothFix`, `installDriver`, `uninstallDriver` and `quit`. These take an
optional `requester` param, `{"kind": "agent", "name": ...}`, `{"kind": "cli"}` or
`{"kind": "program"}` (the default), that the dialog shows; `relaypad call` sends any of them.

## AI assistants

An AI assistant that can run commands, like Claude Code, can use the same `relaypad` commands to
check your controllers and read the logs when something goes wrong.

Assistants that speak the Model Context Protocol (MCP) can get the same commands as tools:
`relaypad mcp` is an MCP server over stdio. In Claude Code, add it with the full path to the
command:

```sh
claude mcp add relaypad -- C:\path\to\relaypad.exe mcp
```

On Linux:

```sh
claude mcp add relaypad -- /path/to/relaypad mcp
```

The tools are `status`, `activity`, `recent_errors`, `read_log`, `identify`, `listening`,
`set_listening`, `profiles`, `set_profile`, `set_output`, `move_player`, `disconnect`, `join`,
`separate`, `set_paused`, `ping`, `rumble`, `nickname`, `set_nickname`, `nfc_read`, `amiibo`,
`system`, `check_updates`, `telemetry_preview`, `settings`, `set_autostart`, `open_view`,
`open_folder`, `read_profile`, `create_profile`, `duplicate_profile`, `import_profile`,
`convert_profile`, `set_profiles_folder`, `calibration`, `backup_nfc`, `save_nfc_backup`,
`set_amiibo_folder`, `set_amiibo_autosave` and `previous_crash`, plus `write_nfc_text`,
`write_amiibo`, `forget_controller`, `forget_amiibo_keys`, `delete_profile`, `clear_log`,
`clear_activity`, `clear_calibration`, `save_profile`, `set_calibration`, `linux_access`,
`linux_bluetooth_fix`, `install_driver`, `uninstall_driver` and `quit`, which are marked
destructive and wait for you to allow them in the window. The dialog names the assistant by the
name its client gives; RelayPad cannot check that name, so allow only what you asked for. They
need the app running, like the commands.

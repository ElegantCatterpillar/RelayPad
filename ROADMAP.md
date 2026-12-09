# Roadmap

The app-level overview used to assign work to a tool. One line per item. Detail lives in each
feature's `odd/tasks/<feature>.md`; working rules live in [AGENTS.md](AGENTS.md). Older detail:
[PROGRESS.md](docs/internal/PROGRESS.md) (per-item status) and [PLAN.md](docs/internal/PLAN.md) (phases).

Last updated: 2026-12-08.

## Done (on `main` or on `feat/switch1-pro-quick-pairing`)

- Switch 2 Pro Controller over Bluetooth LE and USB, with USB/BLE handoff, rumble and calibration.
- Output as Xbox 360 or DualShock 4 through ViGEmBus; HidHide hides the real controller.
- Profiles (`.repad`): deadzones, curves, remap, turbo, macros, gyro aim/mouse, player LEDs.
- Stick calibration stored per controller serial.
- Switch 2 Joy-Con, single and joined pair, over BLE. Code is done; the user's hardware check
  of the pair is still owed ([odd/tasks/joycon2-pair.md](odd/tasks/joycon2-pair.md), T7).
- One `ControllerSession` port drives Bluetooth and USB alike.
- Claim the USB cable right after plug-in; notify when Steam or another app holds it.
- Tray app: status, controller detail, settings, tray popup, notifications, start with Windows.
- Drivers page manages HidHide and ViGEmBus.
- Status panel: nickname, diagnose window, identify blink, live stick values.
- Bluetooth adapter retry when it is not ready after sign-in (PR #1).
- Power level sampling over Bluetooth (PR #2).
- Logs split into rotated `events`, `power` and `errors` channels (PR #4).
- Local opt-in telemetry reports into a rotated outbox (PR #5) and first-run consent (PR #6).
- Activity log shows each log channel's history in its own tab (PR #8).
- Multi-controller: up to four controllers (one per player, down from eight in 1.0), each with
  its own virtual pad and stable slot
  ([odd/tasks/multi-controller.md](odd/tasks/multi-controller.md)).
- Switch 1 Pro Controller over USB and Bluetooth (crates `switch1-protocol`, `switch1-hid`),
  activity log tagged and filtered per controller. Pending items below
  ([odd/tasks/switch1-pro.md](odd/tasks/switch1-pro.md)).
- Switch 1 Pro quick pairing: the status view opens Windows Bluetooth "Add device"
  (`ms-settings:bluetooth`) and shows the sync-button steps, until in-app pairing (T7).
- Player position: the status view moves a controller to a free player or swaps it with the
  one there (players past the four Xbox users become a DualShock 4).
- Unknown model: a neutral "Unknown" label until device info arrives.
- Switch 1 Pro hardware, user 2026-10-06: HidHide hides it, status data reads well, and it
  plays together with the Switch 2 Pro. Paired from the app the same day.
- Switch 1 Pro pairs to this PC's Bluetooth from the USB cable, with no sync button, and Forget
  removes it from Windows; tray notices while it pairs. User check 2026-12-04
  ([odd/tasks/switch1-usb-bluetooth-pairing.md](odd/tasks/switch1-usb-bluetooth-pairing.md)).
- Windows check before 1.0, user 2026-12-04/05: Pro Controller over USB; with HidHide on, Steam
  sees only the virtual Xbox 360 pad; Forget's confirm dialog cancels cleanly; Joy-Con 2 pair,
  join with ZL+ZR, separate and play alone with SL+SR, disconnect and reconnect.
- Friends build **0.2.0**: public releases-only repo `ElegantCatterpillar/RelayPad`,
  signed NSIS + updater feed + Actions on `v*` tags
  ([odd/tasks/relaypad-releases.md](odd/tasks/relaypad-releases.md)).
- Controller editor: named profiles per controller type, redesigned profile menu, header
  picker, interactive stick deadzones with response curve preview, per-stick inversion, compact
  buttons layout with physical preview, output layout and draft rumble preview. Committed
  2026-11-02; visual, keyboard and hardware checks are still owed by the user (each feature's
  task document under `odd/tasks/`).
- Durable controller identity on saved activity events.
- CI: the checks run on pull requests into `main` and on `main`, and a release needs them.
- Waiting screen: per-controller pairing steps and Joy-Con 2 cards.
- 2D art: Switch 1 Pro in the app; Joy-Con 2 and Joy-Con 1 sets accepted 2026-10-08; Joy-Con 2
  pair views in the app. The Joy-Con 1 set stays in `design/2d/joycon1/` until its input exists.
- Battery curves per model, fitted to measured discharges: Switch 2 Pro, Joy-Con 2 and Switch 1
  Pro ([odd/tasks/battery-curves.md](odd/tasks/battery-curves.md)).
- New RelayPad app icons and logo.
- Switch 1 Pro NFC tab (read-only: tag, UID, type, amiibo ID), with continuous reading
  and amiibo names (PR #13). Read on hardware 2026-11-06; the other link (USB or Bluetooth) is
  still owed ([odd/tasks/switch1-nfc.md](odd/tasks/switch1-nfc.md), T5).
- NFC view opened from the main screen (read and write a text or a read amiibo ID onto a blank
  NTAG); the NFC tab leaves the profile ([odd/tasks/nfc-window.md](odd/tasks/nfc-window.md)).
- Amiibo backup and restore in the NFC view (the user's own keys file), with its public guide
  in `docs/public/amiibo-backup.md` ([odd/tasks/amiibo-backup.md](odd/tasks/amiibo-backup.md)).
- Switch 2 NFC (PRs #20, #21): the Pro Controller reads, writes text, backs up, writes and
  seals amiibo over Bluetooth and USB, seen working on hardware. The right Joy-Con 2 does the
  same over Bluetooth, seen working in the app as part of a joined pair (the amiibo write of
  L29). The left Joy-Con 2 has no reader (probe: every NFC command refused)
  ([odd/tasks/switch2-nfc.md](odd/tasks/switch2-nfc.md)).
- Website user guide (`/guide/`, `/es/guide/`): install, setup, every controller, players,
  profiles, NFC, tray, settings, updates, troubleshooting, logs and reports, privacy and
  uninstall; three more FAQ entries on the landing page
  ([odd/tasks/site-guide.md](odd/tasks/site-guide.md)).
- Release 0.3.0 (2026-11-19): NFC writing and amiibo on every NFC controller and the Joy-Con 2
  pair confirmed on hardware by the user.
- Linux version (AppImage, Ubuntu 22.04 or newer): every controller, virtual Xbox 360 pad
  through `uinput`, controllers hidden from games, tray and notifications, Bluetooth setup.
  Checked by the user on Ubuntu 26.04 on 2026-12-07 (PR #37,
  [odd/tasks/release-1-0.md](odd/tasks/release-1-0.md), T3).
- Three-step setup wizard (Preparation, Usage data, Controllers) on Windows and Linux.
- Control API: the tray app serves a local API; the `relaypad` CLI, the `relaypad mcp` server
  and the `relaypad` skill drive it, and irreversible actions wait for Allow in the app (PR #38,
  [odd/tasks/control-api.md](odd/tasks/control-api.md)).
- 1.0.0 changelog (EN, ES), website for Windows and Linux, and promo videos: seven clips in
  Spanish and English, 16:9 and vertical, kept outside the repository
  ([odd/tasks/release-1-0.md](odd/tasks/release-1-0.md)).

## In progress

- Release 1.0.0: PR #37 and PR #38 merged into `main` (2026-12-08); the `v1.0.0` tag, the
  release and the public sync are the user's. Then upload the new videos and point the website video at them
  ([odd/tasks/release-1-0.md](odd/tasks/release-1-0.md), T6).

## Next (planned)

- macOS through CoreHID, pending the Apple entitlement (PLAN phase 7).
- DualShock 4 output on Linux (today a DualShock 4 profile gets an Xbox 360 pad there).
- Public packaging polish: product **website** from `docs/public-readme.md`, optional
  Authenticode so SmartScreen stops warning. Source repo name/visibility stays a separate
  decision. Done: **freeware** `LICENSE`, `THIRD_PARTY_LICENSES` (cargo-about) + About credits.
- Battery level flapping: the percent is already smoothed. Check on hardware whether the level
  still flaps, and debounce it if it does.
- Switch 1 Joy-Con, single and pair, over Bluetooth Classic (controller roadmap #4). Today
  `crates/switch1-hid` only enumerates the Pro (PID 0x2009); Joy-Con L/R are 0x2006/0x2007.
  They share the Pro's battery byte and 0x50 voltage subcommand, so a discharge capture for
  their own battery curve comes with this item.

## Ideas / backlog

- Bluetooth report interval with two controllers. On connect the Switch 2 Pro asks Windows for
  its shortest interval (about 15 ms). The shown gap has still sat near 30 ms, and that
  controller has reached 60 ms; on USB it stays at 4 ms. The Switch 1 Pro's own USB rate is
  about 15 ms. Later, check whether the activity log and the other event traffic keep the
  report path slow, besides the radio.
- Switch 1 Pro in-app pairing (WinRT, sync button) only if opening Windows Bluetooth settings
  from the app is not enough. The user paired from the app on 2026-10-06.
- Hardware checks still owed: HidHide on Switch 2 controllers, DualShock 4, gyro axis signs,
  player LEDs off switch,
  calibration capture, auto-pair over USB, tray / notifications / autostart.
- Report 0x09 research: decode the bit-packed motion data.
- Controller sounds: let the user pick and play the built-in vibration samples of the Switch 2
  Pro (command 0x0A/0x02 over USB; samples 1-16 answer and several are audible, mapping each
  number to its sound is still owed), later custom sounds through HD rumble.
- Low-battery notice as a custom card instead of the native Windows one (user decision). The
  tray tooltip is already a custom card.
- Status follow-ups: tray icon states, a switch for the Bluetooth scan, and a notice about what
  a good Bluetooth adapter needs ([odd/tasks/status-followups.md](odd/tasks/status-followups.md)).
- Final 3D controller model and its license (user decision). The 3D work lives on branch `3d`;
  its meshes are kept outside git.
- Project name before a wider public launch (license: freeware, see `LICENSE`).
- ViGEmBus is archived: evaluate a successor driver behind the output adapter.
- Android app (planned, later). Android cannot pair Switch 2 controllers itself (custom BLE
  GATT, not HID), but an app can: reuse `core` and `switch2-protocol`, a btleplug Android BLE
  adapter, and an output adapter that publishes system-wide virtual gamepads through Shizuku
  (wireless debugging or ADB, no root). Reference: github.com/JoeGeC/joycon2android. Switch 1
  controllers already pair natively on Android. iOS stays out: a third-party app cannot expose
  a controller to other apps, so it could only be an in-app tool (status, battery).

## How to pick up an item

1. Read [AGENTS.md](AGENTS.md) and this item's task document, if any.
2. Work in the main checkout, on the branch the user has checked out. No worktrees.
3. Never pick an item another row of [odd/claims.md](odd/claims.md) already holds. Claim yours
   there (task, files or folders, time) before the first edit.
4. Substantial work: create or update `odd/tasks/<feature>.md` before the first source edit.
5. When done, commit only your paths, remove your claim, and update the item's line here and in
   the task document; the human pushes and merges.

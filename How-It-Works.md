This page describes how Harbor is built: the stack, the code layout, and how it scans for,
connects to, switches and watches base stations; the bytes it sends are on
[Base station protocol](Base-Station-Protocol).

## Stack

| | |
|---|---|
| Flutter / Dart | 3.50.3 / 3.14.3 (`environment: sdk: ^3.14.3`) |
| Android | minSdk 31 (Android 12); compileSdk and targetSdk 36, the Flutter 3.50.3 defaults; Java/Kotlin target 17 |
| UI | Material widgets and theming from `package:material_ui` 1.14 |
| Bluetooth LE | [universal_ble](https://pub.dev/packages/universal_ble) 3.5.1, BSD-3-Clause |
| Storage | [shared_preferences](https://pub.dev/packages/shared_preferences) 2.5.6 from the Flutter team, BSD-3-Clause |
| Time | [clock](https://pub.dev/packages/clock) 1.1.3 from the Dart team, Apache-2.0 |
| License | GPL-3.0 (or later) |

The runtime dependencies are the Flutter SDK, `material_ui`, `universal_ble`,
`shared_preferences` and `clock`, nothing else. `clock` is only there so the Room tab's timing
and the Bluetooth log's timestamps run on a fake clock in tests. There is no state-management
package; screens keep their state in `StatefulWidget`s, and a few `ChangeNotifier`s hold the
rest: the saved nicknames, groups and IDs (see [Saved data](#saved-data)), the settings (see
[Settings](#settings)), the Room tab's readings (see [Room tab](#room-tab)) and the Bluetooth
log (see [Bluetooth log](#bluetooth-log)).
Development dependencies are `flutter_test`,
`shared_preferences_platform_interface` (for the in-memory store the tests use) and
`flutter_lints` 6, with strict casts, strict raw types and a few extra lint rules
(`unawaited_futures`, `always_use_package_imports`, `prefer_final_locals` and others) in
`analysis_options.yaml`.

### Look

Harbor has a dark theme and a light one, with the same layout. Which one shows is up to the
user (see [Settings](#settings)), and dark is the default. Both come from `lib/theme.dart`,
where `HarborTheme._harbor` builds them the same way, so they differ only in their colors.

`HarborTheme.dark()` starts from `ColorScheme.fromSeed` with the seed `0xFF1387B8` in dark
brightness, then swaps in the app icon's colors: Steam blue `0xFF66C0F4` as primary, lantern
amber `0xFFFFC857` as tertiary, and a dark navy `0xFF0F1C2C` as the surface that sheets and
dialogs sit on. Message bars and tooltips use a muted blue instead of the default near-white.

`HarborTheme.light()` uses the same seed in light brightness. Steam blue is too pale to read on
white, so its primary is a deeper `0xFF0C70A0`, and sheets and dialogs sit on an off-white
`0xFFF6F9FC`. Message bars and tooltips keep the dark theme's muted blue. The app bar asks for
dark status bar icons, which would otherwise stay white on the pale sky.

`HarborBackground` (`lib/screens/harbor_background.dart`) is the `MaterialApp`'s `builder`, so
it paints behind every screen: a gradient from sky down to sea, and a soft, blurred beam and
glow from the top-right corner. It picks its colors from the theme's brightness. At night that's
`0xFF08111E` down to `0xFF0E2A40` with a faint amber beam; by day it's a pale sky `0xFFEDF4FA`
down to `0xFFBCD7EA` with a warm `0xFFFFE6AE` beam. It only repaints when those colors change.
Scaffolds and the app bar are transparent so it shows through. Cards have 16 px rounded corners
and a faint edge, and are white at 6% opacity on the dark theme, 70% on the light one.
`LighthouseMark`, a small lighthouse drawn to match the app icon, sits next to "Harbor" in the
app bar. Its tower takes the text color, so it stays visible on the day sky.

Nothing slides or ripples. `NoSplash.splashFactory` turns off ink ripples (pressed states
still show), a `PageTransitionsBuilder` that returns the page as is replaces page transitions,
the sheets, dialogs and message bar are shown with `AnimationStyle.noAnimation`, the
navigation bar's `animationDuration` is zero, and so is the `MaterialApp`'s
`themeAnimationDuration`, so switching themes doesn't fade.

The Android `LaunchTheme` and `NormalTheme` set the window and splash screen background to the
sky color, so there's no white flash before Flutter draws its first frame. `values/styles.xml`
has the day sky (`#EDF4FA`, with dark status and navigation bar icons) and
`values-night/styles.xml` the night sky (`#08111E`). Harbor tells Android which one to use
(see [Launch screen theme](#launch-screen-theme)).

### Why universal_ble and not flutter_blue_plus

flutter_blue_plus is the most widely used Flutter BLE plugin, but since version 2 it ships
under its own non-free license, which restricts commercial use and forbids relicensing. Those
terms are incompatible with GPL-3.0, so Harbor can't depend on it. universal_ble is BSD-3-Clause,
actively maintained, and covers everything Harbor needs: scanning with a name-prefix filter,
runtime permissions, Bluetooth availability, connect with a timeout, service discovery, read
and write, and RSSI reads on an open link. Its platform interface can also be replaced in tests
(see [Testing](#testing)).

## Project layout

```
lib/
  main.dart                    Entry point, loads Settings and SavedStations and runs HarborApp
  app.dart                     MaterialApp with the light and dark themes and background, HomeScreen as home
  saved_stations.dart          SavedStations: nicknames, groups and 1.0 IDs kept on the device
  settings.dart                Settings: theme, standby, scan duration and Room interval kept on the device;
                               launch theme sync, appVersion and openUrl over the settings channel
  theme.dart                   HarborTheme: light and dark ThemeData, no ripples or page transitions
  bluetooth/
    station_version.dart       StationVersion enum: name prefix and label per generation
    connection.dart            withConnection: connect, discover, run one action, disconnect
    v2_power.dart              2.0 UUIDs, V2Power enum, readV2Power, readConnectedV2Power, writeV2Power
    v1_power.dart              1.0 UUID, V1Power enum, packet builder, ID check, writeV1Power
    room_monitor.dart          RoomMonitor: samples each station over a held link, one call at a time
    ble_log.dart               BleLog: the last 300 lines of Bluetooth activity, in memory
  screens/
    harbor_background.dart     HarborBackground (sky-to-sea gradient and beam, night or day), LighthouseMark
    home_screen.dart           Status flow, scanning, station list with groups, switching, the three tabs
    room_view.dart             Room tab: connected summary, a card per station, the shared-channel warning
    help_view.dart             Help tab: troubleshooting tips and firmware update steps
    station_header.dart        Top of both sheets: nickname, advertised name, status, Group/Rename dialogs
    v2_station_sheet.dart      Bottom sheet: reads the 2.0 state, On / Standby / Sleep
    v1_station_sheet.dart      Bottom sheet: 1.0 station ID field, On / Sleep
    settings_page.dart         Settings page: theme, scan duration, Room interval, standby, saved data,
                               log, about, version and source link
    ble_log_page.dart          Bluetooth log page with Copy and Clear
test/
  saved_stations_test.dart     Nicknames, groups and 1.0 IDs kept across loads, cleared and forgotten
  settings_test.dart           Theme, standby, scan duration and Room interval kept across loads, launch theme synced
  bluetooth/
    station_version_test.dart  Generation detection from advertised names
    v2_power_test.dart         Decoding of 2.0 power readings
    v1_power_test.dart         Exact 1.0 packet bytes and ID matching
    room_monitor_test.dart     Sampling, retry, stop and no overlapping calls, against a timed fake
    ble_log_test.dart          The 300-line cap and timestamps, and the log page's Copy and Clear
  screens/
    home_screen_test.dart      Widget tests of the whole app against a fake BLE platform
    room_view_test.dart        Room cards, the summary, signal and response words, hints, the shared-channel warning, large text
```

The only native code is `MainActivity.kt`, which registers the settings channel and the
shortcut channel described below. The launcher shortcuts themselves are declared in
`android/app/src/main/res/xml/shortcuts.xml`, and reach `MainActivity` through the
`.ShortcutActivity` alias in `AndroidManifest.xml` (see [Launcher shortcuts](#launcher-shortcuts)).

## Android permissions

With minSdk 31 Harbor only targets Android versions that have the Nearby devices permission, so
the manifest declares just two permissions and no location access:

```xml
<uses-feature android:name="android.hardware.bluetooth_le" android:required="true" />

<uses-permission
    android:name="android.permission.BLUETOOTH_SCAN"
    android:usesPermissionFlags="neverForLocation" />
<uses-permission android:name="android.permission.BLUETOOTH_CONNECT" />
```

- `BLUETOOTH_SCAN` with `neverForLocation` asserts that scan results are never used to derive
  the user's location, which is what lets Android 12+ grant scanning without
  `ACCESS_FINE_LOCATION`.
- `BLUETOOTH_CONNECT` covers connecting, service discovery, reads and writes.
- There are no legacy `BLUETOOTH` / `BLUETOOTH_ADMIN` entries, because no supported Android
  version uses them.
- `bluetooth_le` is a required feature, so Google Play hides Harbor from devices without BLE.

Android presents both permissions to the user as one Nearby devices prompt. The app requests it
through `UniversalBle.requestPermissions()`, which throws if the user denies it.

### The `harbor/settings` channel

After repeated denials Android stops showing the prompt, and only the app's system settings page
can grant the permission. Flutter has no built-in way to open that page, so `MainActivity` registers a
`MethodChannel` named `harbor/settings`. Its `openAppSettings` method starts
`Settings.ACTION_APPLICATION_DETAILS_SETTINGS` for Harbor's package. Its three other methods,
`setNightMode`, `appVersion` and `openUrl`, serve Harbor's own settings page (see
[Settings](#settings)); any other method returns `notImplemented`.

Harbor can't tell a first denial from a permanent one, so it treats every denial the same way:
once `requestPermissions()` throws, the home screen switches to **Nearby devices is off** with an
**Open settings** button that calls the channel. It keeps that state while the permission is
missing, and re-checks when the user comes back from Settings. User-facing steps are on
[Troubleshooting](Troubleshooting).

## Scanning

`HomeScreen` owns the whole scan flow. Each check works out a status, and only a `ready` status
starts a scan, or the [Room tab](#room-tab)'s monitor if that tab is selected:

| Status | When | Screen shows | Action |
|---|---|---|---|
| `checking` | First frame, before the first check finishes | Spinner | |
| `needsPermission` | `hasPermissions()` is false and there was no denial yet | **Find your base stations** | **Allow**: `requestPermissions()`, then re-check |
| `permissionDenied` | `requestPermissions()` threw; kept while the permission is missing | **Nearby devices is off** | **Open settings**: the `harbor/settings` channel |
| `bluetoothOff` | Availability is anything but `poweredOn` | **Bluetooth is off** | **Turn on**: `enableBluetooth()` |
| `failed` | A `UniversalBleException` during the check or while starting the scan | **Couldn't start scanning** | **Try again**: re-check |
| `ready` | Permission granted and Bluetooth on | Station list, the Room tab, or an empty state | **Scan again** (button and app bar) |

The [Help tab](#help-tab) is the exception: it shows the same tips whatever the status.

The full-screen messages are one `_Message` widget, a `SingleChildScrollView` inside a
`Center`. It stays centred while it fits and scrolls at large text sizes, so the button can
always be reached.

### The scan

- `startScan` gets a `ScanFilter` with `withNamePrefix: ['LHB-', 'HTC BS']`, taken from
  `StationVersion`. Android's native scan filters can't match a name prefix, so universal_ble
  applies it in its plugin code and non-matching advertisements never reach Dart.
- Every result still goes through `StationVersion.fromName`, because advertisement data comes
  from the radio and the filter is not trusted blindly. Devices without a matching name are
  dropped.
- Results are kept in a map keyed by device ID (the Bluetooth address), so repeated
  advertisements update a station's entry and RSSI in place. Each entry's title is its nickname
  if it has one, otherwise its advertised name, and the list is sorted by that title. The
  subtitle shows the generation and signal strength, for example `Base Station 2.0 · -60 dBm`;
  a nicknamed station puts its advertised name first, `LHB-D20A32D4 · Base Station 2.0 · -60 dBm`.
- Each new scan clears the list. A `Timer` stops the scan after `Settings.scanDuration` (20 s
  unless changed in Settings) to save battery; the empty state then reads
  **No base stations found** with a **Scan again** button. The duration is read when each scan
  starts, so a change applies from the next one.
- The timer is set once `startScan` returns, and only if `_scanning` is still true. Opening
  the Help tab, say, can stop the scan while it's still starting; without that check, the
  orphaned timer would cut the next scan short. `_startScan` also cancels any older timer first.
- While `_scanning` is true, the app bar shows a `LinearProgressIndicator` under it, with the
  `semanticsLabel` "Scanning" for screen readers.
- Selecting **Stations** while the list is empty and the status is `ready` runs a re-check,
  which scans. That covers **Clear found stations** from the Room or Help tab, and the Room
  tab's **Go to Stations** button.
- `stopScan()` errors are ignored: stopping fails harmlessly if Bluetooth was switched off
  mid-scan.

### Lifecycle

- An `AppLifecycleListener` re-checks on `onShow`, which rescans or restarts the Room tab's
  monitor, and stops the scan and the monitor on `onHide`.
  It uses `onShow` rather than `onResume` because the permission dialog only pauses the app, and
  the permission flow re-checks by itself afterwards.
- If a sheet or the settings page is on top (`ModalRoute.isCurrentOf(context) == false`), a
  re-check still updates the status but stops before scanning or starting the monitor, since a
  new scan would empty the list under the sheet. A launcher shortcut is the exception (see
  [Launcher shortcuts](#launcher-shortcuts)).
- `UniversalBle.availabilityStream` also triggers a re-check, so switching Bluetooth on from
  quick settings starts a scan without any tap.
- Lifecycle and availability events often arrive together. Overlapping checks share one
  `Future` (`_check ??= _runCheck().whenComplete(() => _check = null)`), so only one check and
  one `startScan` run at a time.
- `dispose` cancels the listener, both stream subscriptions and the timer, stops a running
  scan, and stops and disposes the monitor.

## Talking to a station

Tapping a station opens a bottom sheet for its generation. All of the sheets' Bluetooth traffic,
and that of [switching from the list](#switching-from-the-list), goes through one helper in
`lib/bluetooth/connection.dart` (the Room tab has its own, see [Room tab](#room-tab)):

```dart
Future<T> withConnection<T>(
  String deviceId,
  Future<T> Function(List<BleService> services) action,
) async {
  _running++;
  _allDone ??= Completer();
  try {
    bleLog.add('$deviceId connecting');
    final stopwatch = clock.stopwatch()..start();
    await UniversalBle.connect(deviceId, timeout: const Duration(seconds: 15));
    bleLog.add('$deviceId connected in ${stopwatch.elapsedMilliseconds} ms');
    final services = await UniversalBle.discoverServices(deviceId);
    bleLog.add('$deviceId found ${services.length} services');
    return await action(services);
  } on TimeoutException catch (e) {
    // universal_ble's own timeouts slip through unwrapped, and callers only catch its exceptions.
    bleLog.add('$deviceId failed: operationTimeout, $e');
    throw UniversalBleException(
      code: UniversalBleErrorCode.operationTimeout,
      message: '$e',
    );
  } on UniversalBleException catch (e) {
    bleLog.add('$deviceId failed: ${e.code.name}, ${e.message}');
    rethrow;
  } finally {
    try {
      await UniversalBle.disconnect(deviceId);
      bleLog.add('$deviceId disconnected');
    } on UniversalBleException catch (e) {
      // already gone
      bleLog.add('$deviceId disconnect failed: ${e.code.name}, ${e.message}');
    }
    if (--_running == 0) {
      _allDone!.complete();
      _allDone = null;
    }
  }
}
```

Every command connects with a 15 s timeout, discovers services, runs exactly one action and
always disconnects, whether the action succeeded or threw. A failed disconnect means the link is
already gone, so it is swallowed. A `UniversalBleException` from connect, discovery or the action
propagates to the sheet, which shows an error message and re-enables its controls, or to the
list's switch, which counts the station as unreachable. Each step, and each error, also goes
into the [Bluetooth log](#bluetooth-log).

`withConnection` also counts the commands in flight. `commandsDone` completes once every one of
them has disconnected. A sheet's command keeps running after the sheet is swiped away, so the
Room tab's monitor awaits `commandsDone` before its first call, and so do `_openStation` and
`_switch` in `HomeScreen`. Otherwise, when a station is reopened straight after its sheet is
swiped away, the old command's disconnect could cut the new sheet's link to the same station
and leave it on **Couldn't reach this base station**.

universal_ble reports its own timeouts (the connect timeout, and its per-command GATT timeout) as
a plain `TimeoutException` rather than one of its exceptions. `withConnection` rewraps them as a
`UniversalBleException`, so the sheets only need one `catch` and an unreachable station always
ends in an error message instead of a sheet stuck on **Connecting…**.

- **2.0 sheet:** opening it reads the power state (one connection). Each tap on On, Standby or
  Sleep writes the new value (one more connection) and the sheet then shows the written state
  without reading it back.
- **1.0 sheet:** a 1.0 station can't report its state, so nothing is read. Each tap on On or
  Sleep writes all packets for that command over a single connection, then saves the ID if the
  write succeeded (see [Saved data](#saved-data)).

### Why connect per command

Base stations are touched briefly: switch on before a session, sleep after it. Holding the link
open would mean tracking connection state, reconnecting after drops, and deciding when to let
go, for no benefit in that usage pattern. Not holding it also leaves the station free for
SteamVR's own power management and for other phones or PCs. The cost is a connect and
service discovery round trip on every command. The Room tab is the exception: it holds links,
but only while it's on screen (see [Room tab](#room-tab)).

### Stop scanning first

Opening a sheet stops the running scan first. Android connects more reliably when it isn't
scanning at the same time. It also waits for the Room tab's monitor to finish disconnecting
(see [Why it works this way](#why-it-works-this-way)), then for any command still running from
a sheet that was swiped away (`commandsDone`). Switching from the list does the same.

## Switching from the list

The **All stations** card, each group's heading and each station's **Sleep** button all call
`_switch` in `HomeScreen`, with the stations to switch and whether to switch them on. It:

1. Returns straight away if a switch is already running or a sheet or the settings page is
   opening, then sets `_switching`.
2. Stops the scan and awaits the Room tab's `RoomMonitor.stop()`, then `commandsDone`, the
   same as opening a sheet.
3. Goes through the stations one at a time. A 2.0 gets `writeV2Power` with `V2Power.on`, or
   with `V2Power.sleep` (`V2Power.standby` if the standby setting is on). A 1.0 gets
   `writeV1Power` with its saved ID (`SavedStations.v1Id`), or is skipped if it has none.
   `_switchingNow` holds the station in progress, and its card shows a spinner over its
   **Sleep** button, which stays laid out but hidden (`Visibility.maintain`) so the card keeps
   its size.
4. Each write is its own `withConnection`, with the usual 15 s connect timeout. A
   `UniversalBleException` puts the station on the failed list and the loop moves on.
5. Clears `_switching` and shows one `SnackBar` that joins up to three sentences: how many
   stations were switched ("4 stations switched on.", "1 station put to sleep.", or with the
   standby setting "2 stations put in standby. 1 station put to sleep.", since a 1.0 has no
   standby and is counted apart), "Couldn't reach …" with the
   failed stations, and "Skipped … A 1.0 needs its ID saved first: switch it once from its
   panel." with the skipped ones. Stations are named by title, so by nickname if they have one.

While `_switching` is set, the list gets `null` for its open and switch callbacks, so the cards
and buttons are disabled, the refresh and settings buttons are disabled, `_selectTab` ignores
the tabs and `_startScan` returns without scanning.

- **One at a time.** Android tends to fail Bluetooth connections that overlap, the same reason
  the Room tab's monitor never runs two calls at once. The cost is that an unreachable station
  holds up the rest for up to the 15 s connect timeout.
- **Sleep unless set to standby.** By default the list sends `V2Power.sleep` to a 2.0, so a 2.0
  and a 1.0 end up in the same state. With **Standby instead of sleep** on (`Settings.standby`,
  read once when `_switch` starts) it sends `V2Power.standby` instead, and the **Sleep** buttons
  say **Standby**, with tooltips that say "in standby" ("Put all in standby"). A 1.0 still gets
  `V1Power.sleep`, since it has no standby. The launcher shortcuts go through `_switch`, so
  **Sleep all** follows the setting too.
- **Labelled buttons.** The list's buttons are `FilledButton.tonalIcon`s: **On** with a power
  icon, and **Sleep** or **Standby** with a moon. Icons alone aren't clear: the power icon
  reads as "off" to most people. Each is wrapped in a `Tooltip` that names what it switches
  ("Switch all on", "Put Office to sleep"), which is also what tests find them by.
- **Narrow screens and large text.** Beside a card's button, a 2.0's Bluetooth name gets only
  a few letters a line once the screen is narrow or the text large. `_StationList` puts the
  button under the station's details when the screen is under 340 dp wide per 1× of text scale
  (370 dp with **Standby**, the wider label), and then puts the heading buttons on their own
  line too, to match. The headings are `Wrap`s, so a long group name also moves its buttons
  down instead of squeezing.
- **1.0 without an ID.** Commands to a 1.0 need its printed ID, and the list has no field for
  it. The saved ID is only there once a command from the sheet went through, so until then the
  station is skipped and named in the message.

### Groups on the list

`_StationList` sorts the stations by title, case-insensitive, then splits them by
`SavedStations.group`. The groups are sorted by name, also case-insensitive, and each gets a
heading row with its own **On** and **Sleep** buttons that call `_switch` with just its stations.
Stations without a group come last. The **No group** heading only appears when the list has
both grouped and ungrouped stations. The **All stations** card always switches every station in
the list.

The list is built from the stations the scan found, so a group only gets a heading when at least
one of its stations was found. The **Group** dialog in `StationHeader` offers every saved group
as an `ActionChip` (except the station's current one), and tapping a chip saves it at once.

### Launcher shortcuts

- `android/app/src/main/res/xml/shortcuts.xml` declares two static shortcuts, **All on** and
  **Sleep all**, through the `android.app.shortcuts` meta-data on `MainActivity`. Each one's
  intent targets `app.harbor.basestations.ShortcutActivity` and carries an extra `switchAll`
  set to `on` or `sleep`.
- `.ShortcutActivity` is an `activity-alias` of `MainActivity` in `AndroidManifest.xml`, with
  `android:exported="false"`. The launcher starts a static shortcut as Harbor itself, so it can
  reach the alias; other apps can't.
- `MainActivity` is exported, since it's the launcher entry, so any app could start it with a
  `switchAll` extra. It only reads the extra when the intent's component is the alias
  (`"$packageName.ShortcutActivity"`), so other apps can't make Harbor switch stations.
- `MainActivity` keeps that value until the Dart side takes it. It ignores an intent that
  Android replays (`FLAG_ACTIVITY_LAUNCHED_FROM_HISTORY`), as it does when Harbor is opened
  from Recents, and the intent of a restored activity, so an old shortcut tap doesn't switch the
  stations again.
- Whenever Bluetooth is ready, the Dart side asks for the value once over a `MethodChannel`
  named `harbor/shortcuts`, method `takeShortcut`. A missing permission or Bluetooth being off
  never gets that far, so the shortcut waits until the user has sorted it out.
- A value that arrives during a switch is dropped. The switch has stopped the scan, so there's
  nothing for the shortcut to wait on, and it would fire on some later scan instead.
- Otherwise, if a sheet or the settings page is open, `Navigator.popUntil` closes it, since
  the user asked for the shortcut. `_selectTab(0)` then goes to **Stations**, and `HomeScreen`
  scans and waits until no new station has turned up for 2 seconds. Then it switches every
  station it found through `_switch`, the same as the **All stations** buttons. 1.0s without a
  saved ID are skipped the same way, and a closed sheet's command finishes first, since
  `_switch` awaits `commandsDone`.
- If the scan's own timer runs out while that 2 second wait is still pending, `_scanTimedOut`
  switches the stations found so far instead of dropping the shortcut. A scan that found
  nothing ends without switching.
- Tapping a station, switching tabs, opening the settings page or the app being hidden before
  then cancels it: each of these calls `_stopScan`, which clears `_shortcutOn` and cancels the
  2 second timer.
- A station that first shows up more than 2 seconds after the last new one is missed. The user
  can then use the **All stations** buttons.

## Room tab

A `NavigationBar` at the bottom of `HomeScreen` switches between **Stations**, **Room** and
**Help** (see [Help tab](#help-tab)). The Room tab shows `RoomView`
(`lib/screens/room_view.dart`) for the stations the last scan found; if it found none, the tab
shows **Nothing to watch yet** with a **Go to Stations** button.
Selecting **Room** stops a running scan, and the app bar hides its refresh button while the tab
is selected, so scanning and watching never run together.

The readings come from `RoomMonitor` (`lib/bluetooth/room_monitor.dart`), a `ChangeNotifier`
owned by `HomeScreen`. `RoomView` rebuilds through a `ListenableBuilder` on the monitor and
`SavedStations`.

### The monitor

`start` takes a map of device ID to `StationVersion` and runs one loop that samples the
stations round-robin. A round gives each station one turn, then waits out the rest of
`interval` if the round was shorter. `_watchRoom` in `HomeScreen` sets `interval` from
`Settings.roomInterval` (1, 2 or 5 s, 1 s by default) before each `start`. Changing it means
opening the settings page, which stops the monitor, so the new interval applies when the page
closes and the monitor starts again. A station's turn:

1. If it isn't connected and its retry time has passed: `connect` with a 5 s timeout and
   `AndroidConnectionOptions(closeGattOnDetach: true)`, so a killed app releases the station
   instead of holding it until the link times out. Then `discoverServices`, once per
   connection. The 2.0 uses its fixed service; the 1.0 uses the first service that holds
   `cb01`, as the 1.0 sheet does.
2. One timed read: the channel characteristic (`00001524-…`) on a 2.0, the power
   characteristic (`cb01`) on a 1.0. The response time is the median of the last 5 of these
   reads.
3. On a 2.0, the power state, through `readConnectedV2Power`: the part of `readV2Power` that
   runs inside a connection. Like the sheet, it treats `characteristicDoesNotSupportRead`,
   `readNotPermitted` and `characteristicNotFound` as "can't report" and returns `null`, shown
   as **Unknown**. Android reports a characteristic it won't read as `characteristicNotFound`.
4. `readRssi`, for the signal in dBm.

The result is a `StationReading` record with `connected`, `unreachable`, `rssi`,
`responseTime`, `power` and `channel`. Every station starts as not connected and not
unreachable. A failed turn sets the reading to `unreachable: true` (and `connected: false`)
until a later turn connects again, so the view can tell "still connecting" from "tried and
failed". Listeners are only notified when a station's reading changed. A channel byte outside
1 to 16 is stored as `null`, because old radio firmware returns leftovers such as 234 instead of
a channel (see [Base station protocol](Base-Station-Protocol#mode-channel-characteristic)).

### Why it works this way

- **Links only while the tab is visible.** The sheets connect per command, but a reading every
  second or few can't afford a connect and service discovery each time. So the monitor holds its
  links, and only while the tab is on screen. `HomeScreen` calls `start` when **Room** is
  selected, and again after a re-check (`onShow`, the availability stream) or when the settings
  page closes, if it still is. It calls `stop` when the user switches to another tab, when
  the settings page opens, on `onHide`, when a re-check finds Bluetooth off or the permission
  missing, and in `dispose`. `stop` ends the loop and
  disconnects every station the loop connected.
- **One Bluetooth operation at a time.** Every call is awaited before the next, across all
  stations. Android loses replies when operations overlap, even on different stations; its RSSI
  read is phone-wide. A new session also waits for the previous one to finish disconnecting,
  and for any sheet command still running (`commandsDone`), before its first call. The loop
  checks between calls whether its session has ended, so `stop` waits for at most the call in
  flight, plus the disconnects.
- **Timing a read, not the connect.** A connect waits for the station to advertise and then sets
  up the link, so its time varies widely. A small read on an open link is one request and one
  response, so it mostly measures the BLE connection interval, roughly tens of milliseconds.
  The number is a Bluetooth round trip between phone and station and says nothing about
  tracking latency. Taking the median of 5 keeps one slow read from making it jump.
- **Retry with a pause.** Any exception in a station's turn, including universal_ble's plain
  `TimeoutException`s, marks the station not connected, clears its samples, disconnects it
  (which also cancels a connection attempt that's still pending) and leaves it alone for 10 s
  while the others keep being sampled. The short connect timeout limits how long a station
  that's off or out of range holds up the rest.
- **Sessions.** `start`, `stop` and `dispose` each complete the current session's `Completer`
  and begin a new one, so a loop or a `stop` from an earlier session can tell and leaves the
  state alone. `stop` clears the readings only if no newer session started while it waited, so
  leaving and reopening the tab quickly works.
- **The sheet waits for the monitor.** Leaving the tab doesn't wait for `stop`, so the monitor
  may still be disconnecting when the user taps a station. `_openStation` awaits `stop()`
  before it opens the sheet, because a late disconnect from the monitor would cut the sheet's
  own link to the same station. `_switch` awaits it for the same reason. Both then await
  `commandsDone`, for a sheet that was swiped away mid-command.

### The view

- A summary card at the top reads **Connecting to your stations…** until a station connects or
  one is unreachable, then **2 of 3 stations connected** and so on. Its icon is a check once all
  are connected, a warning while any is unreachable, and a searching icon otherwise.
- A station's values show only while its reading is `connected`. Otherwise its card shows
  **Connecting…**, or, if the reading is `unreachable`,
  **Can't reach this station. Trying again…** and **Make sure it's plugged in and close enough.**
  2.0 cards show **Signal**, **Response**, **State** and **Channel**; 1.0
  cards show **Signal** and **Response** and the line
  **1.0 stations can't report their state or channel.** A missing state or channel shows
  **Unknown**.
- **Signal** puts a word and a bars icon after the dBm: **Strong** at -65 or above, **Good**
  down to -75, **Weak** down to -85, **Very weak** below that. **Response** puts a word after the
  milliseconds: **Fast** under 150, **OK** up to 400, **Slow** above. Below -75 dBm the card
  adds **Weak signal. Move your phone closer for steadier readings.**
- Cards are sorted by title (the nickname, or else the advertised name), as in the station list.
- Connected 2.0 stations with a known channel are grouped by channel. Each channel with two or
  more stations adds to a **Stations share a channel** card at the top, which names them
  ("… are both on channel 3.", or "all" for three or more) and points to SteamVR's Devices >
  Base Station Settings > Configure Base Station Channels. 2.0 stations that light the same
  space need different channels. The affected **Channel** values also turn the error color with
  a warning icon, so the warning doesn't rely on color alone.
- Each label and value pair is wrapped in `MergeSemantics`, so screen readers read them
  together.
- A note at the bottom says Harbor stays connected while the tab is open and how often it
  checks ("about once a second", or "every 5 seconds" from the monitor's `interval`), and that
  only SteamVR on the PC knows which tracker sees which station, because base stations only send
  out light.

## Help tab

The third tab shows `HelpView` (`lib/screens/help_view.dart`), a `ListView` of cards with
bulleted tips: **What you need**, **Stations don't show up**,
**A station shows up but won't switch** (with the firmware update steps for 2.0 and 1.0),
**Room tab** and **Still stuck?**. The text is fixed in the code, with no state. Each card's
title is wrapped in `Semantics(header: true)`, so screen readers can jump between them.

`HomeScreen` checks `_tab == 2` before it looks at the status, so Help shows even while the
permission is missing or Bluetooth is off; those are often the problem. Selecting Help stops a
running scan and the Room tab's monitor, and the app bar hides the refresh button while it's
open.

### Not verified yet

It hasn't been checked on hardware whether stations keep advertising while Harbor holds a
connection to them, or whether SteamVR can still manage their power meanwhile. The Room tab's
read of `cb01` hasn't been tried on a 1.0 station either.

## Saved data

`SavedStations` in `lib/saved_stations.dart` holds what the user has told Harbor about their
stations. It wraps a `SharedPreferencesWithCache` from shared_preferences and stores three
kinds of string:

| Key | Value | Written when |
|---|---|---|
| `nickname:<advertised name>` | The nickname, trimmed | The user taps **Save** in the **Rename** dialog; a blank nickname, or the advertised name itself, removes the key |
| `group:<advertised name>` | The group name, trimmed, spelled as another station's group if it matches one ignoring case | The user taps **Save** in the **Group** dialog, or one of its group chips; a blank name removes the key |
| `v1Id:<advertised name>` | The 1.0 station ID | A 1.0 command with that ID was written without an error |

- Entries are keyed by advertised name, not device ID. The name is unique to each station, it's
  what the list and sheets show, and the 1.0 ID check is already tied to it: the buttons only
  enable for an ID whose last 4 digits match the name, so a saved ID always matches the name it
  is stored under.
- A 1.0 station can't confirm a command, so a successful write is the only sign Harbor gets
  that an ID works. An ID with a typo in its first 4 digits passes the check and gets saved;
  sending a command with the right one replaces it.
- A station has one `group:` key, so it's in one group at most. There's no list of groups of
  its own: the `groups` getter collects the distinct values of every `group:` key, sorted
  case-insensitively, so a group disappears once no station is in it.
- `setGroup` looks through the other stations' `group:` keys for a name that matches ignoring
  case and saves that spelling, so typing "office" joins "Office" instead of making a second
  group. The station's own key is left out of that search, so a station alone in its group can
  still change the group's case.
- `setNickname` treats a nickname equal to the advertised name like a blank one and removes the
  key, so the list doesn't show the same name twice.
- `main()` awaits `SavedStations.load()` before `runApp`, so the first frame already has every
  saved value and reads are synchronous from the cache. The instance is passed down by
  constructor: `HarborApp` to `HomeScreen`, which hands it to each sheet and its
  `StationHeader`.
- `SavedStations` is a `ChangeNotifier`. A save updates the cache, calls `notifyListeners()`,
  then awaits the platform write, so screens update at once. The station list and
  `StationHeader` rebuild through `ListenableBuilder`, so a rename or a group change in a sheet
  also updates the list behind it.
- `forgetAll`, behind **Forget saved stations** on the settings page, removes every
  `nickname:`, `group:` and `v1Id:` key and leaves any other key alone, so the settings stay.
  `clearNicknames`, behind **Clear nicknames**, removes only the `nickname:` keys. Both go
  through `_removeWhere`, which, like a save, notifies before it awaits the removals.
- Harbor keeps the data on the phone and never sends it anywhere itself. Installing a newer APK
  over the old one keeps it. Uninstalling removes it from the phone, though Android's own app
  backup may bring it back on a reinstall.

## Settings

The gear in the app bar opens `SettingsPage` (`lib/screens/settings_page.dart`). The choices
on it live in `Settings` (`lib/settings.dart`), a `ChangeNotifier` that `main()` loads before
`runApp`, along with `SavedStations`, and passes down by constructor the same way.

| Key | Value | Default |
|---|---|---|
| `theme` | The `ThemeMode` name: `system`, `light` or `dark` | `dark`, also for a value it doesn't recognize |
| `standby` | `bool`: send 2.0s to standby instead of sleep from the list and shortcuts | `false` |
| `scanSeconds` | `int`: how long a scan runs, offered as 10, 20, 30 or 60 (`scanDuration`) | 20 |
| `roomSeconds` | `int`: how often the Room tab samples each station, offered as 1, 2 or 5 (`roomInterval`) | 1 |

- `Settings` has its own `SharedPreferencesWithCache`, with an allow list of just those four
  keys. It shares the device's shared_preferences store with `SavedStations`, whose cache has no
  allow list and sees the settings' keys too. That's why `groups`, `clearNicknames` and `forgetAll`
  only look at keys with their own prefixes.
- A change works like a save in `SavedStations`: it updates the cache, calls
  `notifyListeners()`, then awaits the write. `HarborApp` builds its `MaterialApp` in a
  `ListenableBuilder` on `Settings`, with `themeMode: settings.themeMode`, so a new theme
  applies at once. The station list listens to it too, so the **Sleep** buttons' labels and
  tooltips follow the standby choice.
- Scan duration and Room interval are `SegmentedButton`s labeled **10 s** … **1 min** and
  **1 s**, **2 s**, **5 s**. The standby switch's subtitle says it only works on Base Station
  2.0, and that on 2.0s the list's **Sleep** buttons and the **Sleep all** shortcut use standby.
- The section headings are wrapped in `Semantics(header: true)`, so screen readers announce
  them as headings.
- **Clear nicknames** and **Forget saved stations** ask first in an `AlertDialog`, then call
  `clearNicknames` or `forgetAll` (see [Saved data](#saved-data)). **Clear found stations**
  asks too, then calls back into `HomeScreen`, which stops the scan and the monitor and empties
  its station map; a `SnackBar` says **Found stations cleared**. When the page closes,
  `HomeScreen` runs a full re-check, which scans again if **Stations** is selected. If **Room**
  or **Help** is selected, selecting **Stations** later scans, since the list is empty.
- **About Harbor** opens the stock `AboutDialog` with the version and the GPL line. The version
  comes from `appVersion()`, which asks the `harbor/settings` channel for the package's
  `versionName`. The dialog's own **View licenses** button lists the licenses of
  the packages Harbor is built with.
- A footer at the bottom shows **Harbor** and the version (fetched once with `appVersion()`) and
  a **Source code on GitHub** button. It calls `openUrl('https://github.com/Enigmyy/Harbor')`,
  which goes over the `harbor/settings` channel; `MainActivity` starts an `ACTION_VIEW` intent
  for it, so the browser opens the page. Harbor has no `INTERNET` permission and doesn't need
  one for this. If no app handles the intent, `MainActivity` returns a `noBrowser` error and the
  page shows **No app to open the link**.
- `_openSettings` in `HomeScreen` stops the scan and awaits `RoomMonitor.stop()` before it
  pushes the page, since the page covers the Room tab. It notes whether a scan was running
  (`wasScanning`). When the page is popped, it runs a full re-check if the found stations were
  cleared or a scan was interrupted, so the scan picks up again. Otherwise, if **Room** is
  selected, it calls `_watchRoom()` to connect again, with the interval from the settings, and
  on **Stations** the list stays until the user taps refresh. It shares the `_opening` flag
  with `_openStation`, so a second tap while the monitor lets go is ignored, and the gear is
  disabled during a switch.

### Launch screen theme

Android draws the launch screen from `LaunchTheme` before Flutter starts, so Flutter's theme
can't reach it. Android picks `values/styles.xml` (day) or `values-night/styles.xml` (night) by
the app's night mode, and Harbor sets that mode to match its own setting.
`Settings.syncLaunchTheme()` sends the theme name as `setNightMode` over the `harbor/settings`
channel, and `MainActivity` passes it on to `UiModeManager.setApplicationNightMode`:

| `theme` | Night mode |
|---|---|
| `light` | `MODE_NIGHT_NO` |
| `dark` | `MODE_NIGHT_YES` |
| `system` | `MODE_NIGHT_AUTO`, which follows the phone |

Android keeps the mode across restarts, so the next launch screen matches. `setThemeMode` calls
`syncLaunchTheme` after each change, and `main()` calls it on every start without waiting for
it. On the very first start, before Harbor has sent a mode, the launch screen follows the
phone's own setting. `setApplicationNightMode` needs Android 12, which is Harbor's minSdk
anyway.

## Bluetooth log

`bleLog` in `lib/bluetooth/ble_log.dart` is one app-wide `BleLog`, a `ChangeNotifier` holding
a list of strings. `add` puts the local time in front of each message, `HH:mm:ss.mmm` cut out
of `DateTime`'s `toString()` (from `clock`, so tests can fix it), and drops the oldest line
once there are more than 300. Nothing is written to disk, so the log starts empty every time
the app process does.

The Bluetooth code logs these. Each message names the station by its device ID (its Bluetooth
address), not by name:

| Where | What |
|---|---|
| `withConnection` (sheets and the list) | `connecting`, `connected in … ms`, `found … services`, `failed: <code>, <message>`, `disconnected`, `disconnect failed: …` |
| `writeV2Power` | `write power 0x01 (On)` and so on, before the write |
| `readV2Power` (the 2.0 sheet) | `read power 0x02 (Standby)` and so on, or `can't read power (<code>), returning null` |
| `writeV1Power` | Each 20-byte packet in hex, with `(On)` or `(Sleep)` |
| `RoomMonitor` | `room` and the ID, then `connecting`, `connected`, `failed: …, retrying in 10 s` or `disconnected` |

The Room tab's reads, which run every second or few, aren't logged: `readConnectedV2Power` only
logs when `readV2Power` passes `log: true`. Scans, permissions and Bluetooth availability
aren't logged either.

`BleLogPage` (`lib/screens/ble_log_page.dart`) rebuilds through a `ListenableBuilder` on
`bleLog`. It shows the lines as one monospace `SelectableText` in a reversed
`SingleChildScrollView`, so a long log opens on the newest lines. **Copy** puts every line on
the clipboard with `Clipboard.setData` and shows **Copied**; **Clear** empties the list. Both
are disabled while the log is empty.

## Testing

Run the checks from the repository root:

```sh
flutter analyze
flutter test
```

**Unit tests** cover the protocol logic, the saved data, the settings and the log without any
Bluetooth:

- `station_version_test.dart`: `LHB-…` and `HTC BS …` names map to the right generation; other
  names and `null` map to none.
- `v2_power_test.dart`: `0x01`, `0x09` and `0x0B` decode to On, `0x02` to Standby, `0x00` to
  Sleep; unknown values and `null` decode to `null`.
- `v1_power_test.dart`: the exact 20-byte packets for On and Sleep, with upper- and lower-case
  IDs, and the ID check (match, mismatch, too short, non-hex).
- `saved_stations_test.dart`: a nickname is kept (trimmed) across loads and a blank one removes
  it, as does the advertised name itself; a 1.0 ID is kept across loads; groups are kept
  (trimmed), `groups` lists each one once, sorted, and a blank group takes the station out; a
  group typed in another case joins the existing one, while a station alone in its group can
  change its case; `clearNicknames` clears nicknames but keeps
  groups and 1.0 IDs; `forgetAll` clears a nickname, a group and a 1.0 ID but leaves a
  `standby` key alone.
- `settings_test.dart`: `Settings` starts dark with standby off, a changed theme and standby are
  kept across loads, and the theme change sends `system` as `setNightMode` to a mocked
  `harbor/settings` channel. The scan duration starts at 20 s and the Room interval at 1 s, and
  changed values (1 min, 5 s) are kept across loads.
- `ble_log_test.dart`: after 301 lines on a fixed clock the log holds the last 300, each starting
  with `09:05:07.042`. A widget test of `BleLogPage` checks the empty text, that a new line shows
  up, that **Copy** puts the lines on a mocked clipboard and shows **Copied**, and that **Clear**
  empties the log.

Tests that need `SavedStations` or `Settings` run them against shared_preferences' in-memory
store instead of the device's:
`SharedPreferencesAsyncPlatform.instance = InMemorySharedPreferencesAsync.empty()`, from
`shared_preferences_platform_interface`.

**Monitor tests** in `room_monitor_test.dart` run `RoomMonitor` against its own fake
`UniversalBlePlatform`. Every fake call takes 20 ms and the fake records each call and the most
calls ever running at once, so overlapping calls show up. The tests check that:

- a 2.0 and a 1.0 station are both sampled: connected, with an RSSI and a response time, and
  channel 3 and Standby on the 2.0 but no channel or state on the 1.0;
- a channel byte of 234 and an unreadable power characteristic give no channel and no state;
- a station that never connects is disconnected after the 5 s timeout, reported as
  unreachable, and not retried within the next few seconds, while the other station keeps being
  sampled;
- an unreachable station loses that flag once a retry connects;
- `stop` disconnects every station, clears the readings and makes no more calls;
- with an unreachable station in the mix, no two calls ever run at once over 12 s;
- a sheet command that's still running finishes before the monitor connects, still one call at
  a time;
- starting again while the last `stop` is still disconnecting connects only the new station,
  still one call at a time.

**Widget tests** in `home_screen_test.dart` pump the real `HarborApp` and `HomeScreen`. A fake
`UniversalBlePlatform` is injected with `UniversalBle.setInstance`, so the app code runs
unchanged while the test controls permissions, availability, scan results, reads, RSSI and
service discovery, records every write and tracks which stations are connected. The fake
pushes advertisements with `updateScanResult`. The tests check that:

- 2.0 and 1.0 stations are listed with their generation and RSSI, and other devices are skipped;
- an empty scan ends in **No base stations found** with **Scan again** after the default 20 s,
  and after 10 s once **10 s** is picked under **Scanning** in Settings;
- the Room tab shows **Nothing to watch yet** before any station is found, and
  **Go to Stations** starts a new scan (**Looking for base stations**);
- after **Clear found stations** from the Room tab, **Go to Stations** scans again;
- leaving Settings picks up a scan that opening it interrupted;
- the Help tab shows its tips, hides the refresh button and stops the scan, and shows the same
  tips while the permission is missing or Bluetooth is off;
- a missing permission shows **Allow**, and Bluetooth off shows **Turn on**;
- the 2.0 sheet shows the state read from the station (Standby), and tapping On writes `[0x01]`
  to the power characteristic;
- a station that never accepts the connection ends, after the 15 s timeout, in the
  **Couldn't reach this base station** message rather than a stuck sheet;
- the 1.0 sheet keeps its buttons disabled until a matching ID is entered, flags a mismatched ID,
  and sends exactly the two Sleep packets to the service that holds the 1.0 characteristic. The
  fake lists an unrelated service first, so the test proves Harbor searches for it;
- renaming a station from its sheet shows the nickname;
- a 1.0 ID is remembered and pre-filled the next time the sheet opens;
- **Switch all on**, a labelled **On** button 48 dp tall, with two 2.0s and a 1.0 with no saved
  ID writes `[0x01]` to each 2.0, leaves nothing connected and skips the 1.0 by name in the
  message bar;
- a 1.0's **Sleep** button on the list sends the two Sleep packets with its saved ID and shows
  **1 station put to sleep.**;
- putting a station in the group "Office" from its sheet shows an **Office** heading and
  **No group** for the other station, and **Put Office to sleep** writes `[0x00]` to that one
  station only;
- a **Sleep all** shortcut writes nothing while stations are still turning up, then puts both
  stations to sleep 2 seconds after the last one;
- turning on **Standby instead of sleep** in Settings changes the list's **Sleep** buttons to
  **Standby** and makes **Put all in standby** write
  `[0x02]` to the 2.0, send the sleep packet to a 1.0 with a saved ID, and show
  **1 station put in standby. 1 station put to sleep.**;
- on a 360 × 640 screen at twice the text size, with a long group name and nickname, the list
  doesn't overflow and a card's button sits under the station's name, with Sleep and Standby;
- **Forget saved stations** in Settings clears a nickname and a group;
- **Clear found stations** in Settings shows **Found stations cleared**, and coming back
  shows an empty list with a new scan running;
- after **Put all to sleep**, the Bluetooth log shows
  `f4:7f:ad:38:ca:a2 write power 0x00 (Sleep)`;
- picking **Light** in Settings switches the `MaterialApp`'s `themeMode` from dark to light;
- on the Room tab a scanned 2.0 station shows the fake's signal, state and channel
  (**-55 dBm · Strong**, Standby, channel 2) while Harbor is connected to it, and switching back to **Stations**
  disconnects it and shows the list again;
- a double tap on a station while the Room tab is still letting go opens one sheet;
- reopening a station while its swiped-away sheet is still connecting, then **Put all to sleep**,
  gives three connections one after another and **1 station put to sleep.**;
- a shortcut that comes in during a switch is dropped, and doesn't fire on the next scan;
- a shortcut whose station turns up 1 second before the scan's 20 s are up still switches it;
- a scan stopped while it's still starting leaves no timer that cuts the next scan short;
- coming back to the app with a sheet or Settings open doesn't scan, and the list stays;
- a shortcut that comes in while a sheet is open closes it, scans and switches the station, once
  the sheet's read has disconnected;
- the permission message and **No base stations found** scroll on a 360 × 640 screen at twice
  the text size, and their buttons can be reached.

**Room view tests** in `room_view_test.dart` pump `RoomView` on its own with made-up readings.
They check a 2.0 card's values, the 1.0 card's line in place of a state, a station that dropped
out shown as **Connecting…**, an unreachable one shown as
**Can't reach this station. Trying again…**, the summary card's text and icon for none, some and
all connected, the signal and response words at each threshold, the weak-signal hint from
-76 dBm, the footer's "about once a second" and "every 5 seconds", the shared-channel
warning's "both" and "all" wording with names sorted, no warning for different, unknown or 1.0 channels, a nickname as the card's title, and
a 360 × 640 screen at twice the text size without overflow.

Real radio behavior can't be covered by these tests and needs a physical device; the Android
emulator can't see real base stations.

## Building

With Flutter 3.50.3 installed:

```sh
flutter pub get
flutter run            # on a connected Android 12+ device
flutter build apk
```

The application ID is `app.harbor.basestations`.

The release build type is signed with the key set in `android/key.properties` (`storeFile`,
`storePassword`, `keyAlias`, `keyPassword`) when that file exists. It's gitignored. Without it,
release builds fall back to the debug key, so `flutter build apk` works on a fresh checkout.
The APKs on the Releases page are signed with the project's release key. Android refuses an
update signed with a different key, so a build signed with another key only installs after the
release is uninstalled.

## Roadmap

1.0.0 is the first release, with everything described on this wiki.

Being looked into, with no promises: a Google Play release, an iPhone version, and a PC
companion that reads from SteamVR which tracker sees which station, which the Room tab can't
know on its own. Ideas and bug reports go in [GitHub Issues](https://github.com/Enigmyy/Harbor/issues).

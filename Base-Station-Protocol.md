This page documents the Bluetooth Low Energy protocol of both SteamVR base station generations
as Harbor implements it; for scanning, connections and error handling see
[How it works](How-It-Works).

## Overview

| | Valve Base Station 2.0 | HTC Vive Base Station 1.0 |
|---|---|---|
| Advertised name | `LHB-` + 8 hex digits, e.g. `LHB-D20A32D4` | `HTC BS` + 6 hex digits, e.g. `HTC BS 3A34CD` |
| Detected by prefix | `LHB-` | `HTC BS` |
| States Harbor switches to | On, Standby, Sleep | On, Sleep |
| Power state readable | Yes, on newer firmware | No |
| Read by the Room tab | Channel and power state | `cb01`, only to time a round trip |
| Station ID needed | No | Yes, the 8 hex digits printed on the back |
| Write | 1 byte | 20-byte packets |

Harbor tells the generations apart only by advertised name (`StationVersion.fromName` in
`lib/bluetooth/station_version.dart`); both prefixes also go into the scan filter. Every command
runs on its own connection, and all writes are write-with-response (universal_ble's default).
The buttons on the station list and the launcher shortcuts send the same On and Sleep commands
as the panels, one station at a time. With the standby setting on, a 2.0 gets Standby in place
of Sleep (see [Switching from the list](How-It-Works#switching-from-the-list)). The Room tab
only reads, over connections it holds while it's open (see [Room tab](How-It-Works#room-tab)).

## Valve Base Station 2.0

### GATT

| Item | UUID | Harbor |
|---|---|---|
| Service | `00001523-1212-efde-1523-785feabcd124` | Used directly, no lookup |
| Power characteristic | `00001525-1212-efde-1523-785feabcd124` | Read and written, 1 byte |
| Mode (channel) characteristic | `00001524-1212-efde-1523-785feabcd124` | Read by the Room tab, 1 byte |

### Writing the power state

| Byte written | State | Harbor button |
|---|---|---|
| `0x00` | Sleep (off) | Sleep |
| `0x01` | On | On |
| `0x02` | Standby | Standby |

Harbor writes the single byte and then shows the requested state. It does not read the
characteristic back after a write.

### Reading the power state

| Byte read | Meaning | Harbor shows |
|---|---|---|
| `0x00` | Sleep (off) | Sleep |
| `0x02` | Standby | Standby |
| `0x01`, `0x09`, `0x0B` | On; a running station reports one of several values depending on what it's doing | On |
| Anything else | Transitional or unknown state | Unknown state |

Older firmware may not allow reading the power characteristic. Harbor treats the
`characteristicDoesNotSupportRead`, `readNotPermitted` and `characteristicNotFound` errors as an
unknown state rather than a failure, so the buttons still work. Android reports a
characteristic it won't read as `characteristicNotFound`. `V2Power.fromReading` in
`lib/bluetooth/v2_power.dart` does the decoding. The Room tab reads the state the same way,
through `readConnectedV2Power`, and shows an unknown one as **Unknown**.

### Mode (channel) characteristic

`00001524-…` holds the station's channel as 1 byte and is readable. Valid channels are 1 to 16.
The Room tab reads it on every round; it's also the read Harbor times for the response time. A
value outside 1 to 16 shows as **Unknown**: on older radio firmware the characteristic holds a
leftover value, such as 234 or 138, while the station still transmits on its correct channel.
Harbor never writes it.

Every station that lights the same space needs its own channel, so the Room tab warns when two
connected 2.0 stations report the same one. SteamVR changes channels under Devices > Base
Station Settings > Configure Base Station Channels.

### Identify

Not implemented. No public source confirms which characteristic and value make a 2.0 station
identify itself, so Harbor doesn't guess.

## HTC Vive Base Station 1.0

1.0 support is built from the public documentation listed under [Sources](#sources). It has not
yet been verified on hardware by the author; the packet bytes are covered by unit tests.

### Advertised name and station ID

A 1.0 station advertises as `HTC BS xyABCD`:

| Part | Meaning |
|---|---|
| `xy` | The last byte of the station's Bluetooth address |
| `ABCD` | Half of the station's 32-bit ID: the last 4 hex digits of the 8-digit ID printed on the back |

Commands need the full ID but the name carries only half of it, so the user types the ID in.
For a station with the printed ID `12AB34CD` the name ends in `34CD`, for example
`HTC BS 3A34CD`.

`v1IdMatches` in `lib/bluetooth/v1_power.dart` accepts an ID only if it is exactly 8 hex digits
and the advertised name ends with its last 4 digits, case-insensitive. That catches a typo in the
last four digits or an ID meant for a different station; a typo in the first four digits passes.
The ID field accepts only hex characters, up to 8, and the On and Sleep buttons stay disabled
until the check passes. Once a command with an ID has been written, Harbor saves the ID for that
station and pre-fills the field next time (see [Saved data](How-It-Works#saved-data)). The
station list's buttons and the launcher shortcuts send their commands with the saved ID, and
skip a 1.0 that doesn't have one yet.

### GATT

| Item | UUID |
|---|---|
| Service | Undocumented |
| Power characteristic | `0000cb01-0000-1000-8000-00805f9b34fb` (handle `0x0035` in the sources) |

No public source names the service UUID. After service discovery Harbor uses the first service
that contains the `cb01` characteristic, comparing UUIDs with `BleUuidParser.compareStrings`. If
no service has it, the command fails with `characteristicNotFound`.

The sources differ on the write type: `lhctrl` and LighthouseRedox use gatttool's
`char-write-req` (with response), ShayBox writes without response. Harbor writes with response.

### Packet layout

Every command is one 20-byte write:

| Offset | Size | Field | Encoding |
|---|---|---|---|
| 0 | 1 | `0x12` | Constant |
| 1 | 1 | Command | See below |
| 2 | 2 | Timeout in seconds | u16, big-endian |
| 4 | 4 | Station ID | u32, little-endian |
| 8 | 12 | `0x00` | Padding |

### Commands

| Command | Meaning |
|---|---|
| `0x00` | Run indefinitely: wake the station and turn its power management off |
| `0x01` | Turn power management on, with a fixed 60 s timeout |
| `0x02` | Wake with the given timeout; the station goes to sleep when it runs out. Re-sending it with the real ID works as a keep-alive. Sent with the ID `0xFFFFFFFF` it wakes the station, but that station can't be kept alive. |

There is no off command. A station sleeps when a timeout runs out, so "off" means a `0x02`
with a very short timeout.

### What Harbor sends

| Action | Packets, in order |
|---|---|
| On | `0x00`, timeout 0 |
| Sleep | `0x01`, timeout 0; then `0x02`, timeout 1 s |

ShayBox found that a station woken with `0x00` ignores sleep requests until power management is
turned back on with `0x01`; `lhctrl` sends only the `0x02`. Sending `0x01` first works in both
cases, so Sleep always sends it, then a `0x02` whose 1-second timeout runs out almost
immediately. Both packets go out over one connection, each waiting for the write response
before the next. `v1Commands` builds the packets and `writeV1Power` sends them.

A 1.0 station can't report whether it's on, so the sheet never reads the characteristic. It
shows what was sent: **Switched on** or **Going to sleep**.

The Room tab does read `cb01`, once a round, only to time a round trip on the open link.
`lhctrl`'s `PROTOCOL.md` documents what a read returns: an error code (`0x00` for OK) and the
current timeout in seconds, big-endian. Harbor ignores the value. This read hasn't been tried on
a 1.0 station yet.

### Worked example

For the printed ID `12AB34CD` the ID field is `CD 34 AB 12` (little-endian). The three packets,
in hex:

```
On          12 00 00 00 CD 34 AB 12 00 00 00 00 00 00 00 00 00 00 00 00
Sleep (1/2) 12 01 00 00 CD 34 AB 12 00 00 00 00 00 00 00 00 00 00 00 00
Sleep (2/2) 12 02 00 01 CD 34 AB 12 00 00 00 00 00 00 00 00 00 00 00 00
```

These are the exact bytes asserted in `test/bluetooth/v1_power_test.dart`.

## Sources

Harbor's Bluetooth code is written from these public sources:

- [nouser2013/lighthouse-v2-manager](https://github.com/nouser2013/lighthouse-v2-manager)
  (Python, GPL-3.0): 2.0 power control; the service and power characteristic UUIDs and the
  power values.
- [risa2000/lh2ctrl](https://github.com/risa2000/lh2ctrl) (MIT): 2.0 command-line control; the
  GATT layout and connection details.
- [risa2000/lhctrl](https://github.com/risa2000/lhctrl) (MIT), including its `PROTOCOL.md`: the
  1.0 protocol; the 20-byte packet, the commands, the timeout and the ID encoding, and what a
  read of the characteristic returns.
- [nairol/LighthouseRedox](https://github.com/nairol/LighthouseRedox), `docs/Base Station.md`
  (documentation CC-BY 4.0): reverse-engineering notes on the 1.0 station; the advertised name
  format, the `cb01` characteristic and its handle, and the command packet.
- [ShayBox/Lighthouse](https://github.com/ShayBox/Lighthouse) (MIT, Rust): power-control tool;
  the source for matching a 1.0 ID against the advertised name, the 1-second sleep timeout, and
  sending `0x01` before `0x02`.
- [g4bri3lDev/lighthouse-ble](https://github.com/g4bri3lDev/lighthouse-ble) (Python,
  Apache-2.0): BLE control library for both generations; the 2.0 channel range, 1 to 16.
- [ArisMorgens/lh2-management-tool](https://github.com/ArisMorgens/lh2-management-tool)
  (Python): 2.0 management tool for Linux; older radio firmware returning leftover values such
  as 234 or 138 instead of the channel, while the station keeps its real one.
- [Bitcraze crazyflie-firmware lighthouse documentation](https://www.bitcraze.io/documentation/repository/crazyflie-firmware/master/functional-areas/lighthouse/multi_base_stations/):
  every base station needs a unique channel.
- [Steam Support: Index Base Station & Lighthouse Tracking](https://help.steampowered.com/en/faqs/view/1AF1-670B-FF5C-3323):
  channel conflicts, and changing channels under Devices > Base Station Settings > Configure
  Base Station Channels.

Harbor is an Android app that switches SteamVR base stations on, to standby and to sleep over
Bluetooth, so they don't have to be unplugged after every VR session. Standby is only on 2.0
stations; 1.0 stations switch between on and sleep.

## For users

- [Using Harbor](Using-Harbor): installing, the permission, finding your stations, controlling
  2.0 and 1.0 stations, switching them all or by group from the list, launcher shortcuts,
  watching them in the Room tab, the Help tab, and the settings
- [Troubleshooting](Troubleshooting): what to do when a station won't show up or won't switch,
  and how to update your base stations' firmware

## For developers

- [How it works](How-It-Works): the stack, project layout, scanning, connections, switching
  from the list, shortcuts, the Room tab, the Help tab, settings, the Bluetooth log and tests
- [Base station protocol](Base-Station-Protocol): the Bluetooth commands Harbor sends to each
  station model

## Status

Harbor is in early development. Releases, starting with 1.0.0, are on the
[Releases page](https://github.com/Enigmyy/Harbor/releases). 1.1.0 adds a Help tab, more
feedback on the Room tab and more settings. Base Station 1.0 support follows
the public protocol documentation and hasn't been tried on a 1.0 station yet. Report bugs and
ideas in [GitHub Issues](https://github.com/Enigmyy/Harbor/issues).

The source code is in [the Harbor repository](https://github.com/Enigmyy/Harbor), under the
GPL-3.0 license.

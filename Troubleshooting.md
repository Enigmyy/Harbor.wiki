Find the message or problem you're seeing below, then try the steps under it. For how things
normally work, see [Using Harbor](Using-Harbor). The **Help** tab in Harbor has a short version
of these tips, and works even when Bluetooth is off.

## Installing

### "App not installed"

Android may also say **App not installed as package conflicts with an existing package.** It
usually means the Harbor already on your phone was signed with a different key than the APK
you're installing, for example a build you made yourself and a release from the Releases page.
Android only updates an app with an APK signed by the same key.

1. Uninstall Harbor: long-press its icon, tap App info, then Uninstall. Menu names vary a little
   between phones.
2. Open the APK again and tap **Install**.

Uninstalling removes your nicknames, groups and saved IDs from the phone.

Test builds from before 1.0.0 have a different app ID, so 1.0.0 installs next to them instead of
over them. Uninstall the test build so you don't end up with two Harbor apps.

## Permission and Bluetooth

### Harbor keeps showing "Find your base stations"

Harbor doesn't have the **Nearby devices** permission yet.

1. Tap **Allow**, then choose **Allow** in Android's dialog.
2. If no dialog appears, open Android's Settings app and go to Apps > Harbor > Permissions >
   Nearby devices. Choose Allow, then go back to Harbor. Menu names vary a little between
   phones.

### "Nearby devices is off"

The screen also says **Allow Nearby devices for Harbor in Settings so it can find your base stations.**
This appears after the permission was denied. Android may not ask again, so you turn it on in
Settings instead.

1. Tap **Open settings**. Harbor's page in Android's Settings opens.
2. Go to Permissions > Nearby devices and choose Allow.
3. Go back to Harbor. It checks again by itself and starts scanning.

### "Bluetooth is off"

The screen also says **Turn on Bluetooth to find your base stations.**

- Tap **Turn on** and accept Android's prompt, or switch Bluetooth on from quick settings.
- Harbor starts scanning as soon as Bluetooth is on. If you decline the prompt, Bluetooth stays
  off and this screen stays.

### "Couldn't start scanning"

The screen also says **Bluetooth ran into a problem. Try again in a moment.**

1. Wait a few seconds, then tap **Try again**.
2. If it keeps happening, turn Bluetooth off and on again, then tap **Try again**.
3. If that doesn't help, restart your phone.

## Finding stations

### "No base stations found"

While a scan runs, the screen shows **Looking for base stations**. If the scan ends (after 20
seconds, unless you changed it) with no stations found, it changes to **No base stations found**
and **Plug your base stations in and keep your phone close by.**

- Check that your stations are plugged in and the socket is switched on.
- Move your phone closer. Bluetooth only reaches a few metres, and walls cut that down. The same
  room works best.
- Tap **Scan again**.
- Make scans last longer: open Settings and pick **30 s** or **1 min** under **Scanning**.

Harbor only lists stations whose Bluetooth name starts with **LHB-** (Base Station 2.0) or
**HTC BS** (Base Station 1.0). Other devices, such as headsets or controllers, don't appear.

### A station is missing from the list

Move closer to that station and tap the refresh button in the top bar to scan again. If it turns
up late, make scans last longer under **Scanning** in Settings.

### A station that's gone is still in the list

The list only changes when Harbor scans. Tap the refresh button to scan again, or open Settings
and tap **Clear found stations**.

### The list stopped updating

Harbor stops scanning when the scan time is up (20 seconds unless you changed it under
**Scanning** in Settings), when you open a station, the **Room** or **Help** tab or Settings,
when you switch stations from the list, and when you leave the app. Tap the refresh button on the
**Stations** tab to scan again. Coming back to Harbor on the **Stations** tab also starts a new
scan.

### The refresh button is greyed out

A scan is running. Wait for it to finish. It takes 20 seconds, or however long you picked under
**Scanning** in Settings.

It's also greyed out while Harbor is switching stations from the list. It comes back once the
message bar at the bottom shows up.

## Base Station 2.0

### "Couldn't reach this base station. Check it's plugged in and close by."

Harbor couldn't connect to the station or read its state. It waits up to 15 seconds for a
connection before showing this.

- Check that the station has power.
- Move your phone closer.
- Close the panel and tap the station again.

The **On**, **Standby** and **Sleep** buttons still work, so you can also try the state you
want directly.

### "Unknown state"

Harbor connected but didn't get a state it recognizes. The station may have reported a state
Harbor doesn't know, or its firmware may be too old to report one.

- You can still use **On**, **Standby** and **Sleep**.
- If you just switched the station, wait a moment, close the panel and tap the station again.
- If every station shows this, updating their firmware may help. See
  [Updating base station firmware](#updating-base-station-firmware).

If the panel also shows the "Couldn't reach this base station" message, Harbor couldn't connect
at all. See the entry above.

### "Couldn't switch it to on. Try again."

You may see **standby** or **sleep** instead of **on**. Harbor couldn't send the command.

1. Tap the button again.
2. If it keeps failing, check that the station has power and move your phone closer.
3. Close the panel and tap the station again.
4. If it still fails, the station's firmware may be too old to switch over Bluetooth. See
   [Updating base station firmware](#updating-base-station-firmware).

### The station doesn't seem to change

After you switch, the panel shows the state Harbor sent, not a fresh reading. Close the panel
and tap the station again to read its actual state. Coming back from **Sleep** takes longer
than coming back from **Standby**, so give it a moment.

## Base Station 1.0

### The On and Sleep buttons are greyed out

They only work once all 8 characters of the ID are in and the ID matches the station. They're
also greyed out while the panel shows **Connecting…**.

### "This ID doesn't match this base station"

The last 4 characters you typed don't match the end of the station's Bluetooth name.

- Check for typos.
- Make sure you're reading the sticker on the station you tapped. The last 4 characters of the
  ID should match the end of the Bluetooth name at the top of the panel (under the nickname, if
  the station has one).

### Some characters won't type in the Station ID field

The field only accepts the digits 0-9 and the letters A-F. If the sticker seems to show a
letter O, it's a zero.

### "Couldn't switch it to on. Check it's plugged in and close by."

You may see **sleep** instead of **on**. Harbor couldn't connect to the station or couldn't
send the command.

1. Check that the station has power.
2. Move your phone closer.
3. Tap the button again.

If it keeps failing with the station close by and powered, please report it. 1.0 support hasn't
been tested on a real station yet.

### "Switched on" or "Going to sleep" shows, but the station doesn't change

A 1.0 station can't confirm a command, so this only means Harbor sent it.

- Harbor only checks the last 4 characters of the ID. Compare the first 4 with the sticker too.
  A wrong ID can make the station ignore the command. If Harbor filled the ID in for you, see
  [The saved ID is wrong](#the-saved-id-is-wrong).
- After **Sleep**, the station waits out a 1-second timeout before it goes to sleep.

If it still doesn't work, please report it. 1.0 support hasn't been tested on a real station
yet, so your report helps.

### The saved ID is wrong

Harbor saves an ID once a command with it goes through. A 1.0 station can't confirm a command,
so an ID with a typo in its first 4 characters can get saved even if the station ignored it.

1. Type the correct ID over the saved one in the **Station ID** field.
2. Tap **On** or **Sleep**. Once that command goes through, the new ID replaces the saved one.

To clear every saved ID at once, open Settings and tap **Forget saved stations**. That also
clears every nickname and group.

### The ID wasn't remembered

Harbor only saves an ID after a command with it goes through. If you saw
**Couldn't switch it to on. Check it's plugged in and close by.** (or **sleep**), nothing was
saved. Try again once the station is reachable.

## Switching from the list and shortcuts

### A 1.0 station gets skipped

The message bar says something like
**Skipped HTC BS 3A34CD. A 1.0 needs its ID saved first: switch it once from its panel.**
This happens with the **All stations** and group buttons, a station's moon button, and the
**All on** and **Sleep all** shortcuts. They all need the 1.0's saved ID, and there's nowhere to
type it in the list.

1. Tap the station to open its panel.
2. Type its ID and tap **On** or **Sleep**.
3. Once that command goes through, Harbor saves the ID. From then on the list's buttons and the
   shortcuts include the station.

If the ID still isn't saved, see [The ID wasn't remembered](#the-id-wasnt-remembered).

### "Couldn't reach …"

The message bar names the stations that didn't answer, for example **Couldn't reach Desk left.**
The other stations were still switched.

- Check that the station has power.
- Move your phone closer.
- Try again with the station's moon button, or open its panel.

### Switching all stations is slow

Harbor switches stations one at a time. A station it can't reach holds up the rest for up to
about 15 seconds before Harbor gives up on it and moves on. That usually means a station was
unplugged, or moved out of range, after the scan found it. The list only changes when Harbor
scans, so the station is still in it.

- Tap the refresh button and wait for the scan to finish, so the list only holds stations that
  are there, then switch again.
- If you often leave a station unplugged, put the others in a [group](Using-Harbor#groups) and
  use that group's buttons.

### A shortcut didn't switch a station

A shortcut waits until no new station has turned up for 2 seconds, then switches the stations
it found. A station that turns up much later, for example one that's far away or just got
power, can be missed.

- Once the station shows in the list, use the **All stations** buttons, or open the station.
- Move your phone closer to your stations before using the shortcut.

A shortcut is also cancelled if you tap a station, switch tabs or leave Harbor before it runs,
and it waits while the Nearby devices permission or Bluetooth is missing.

## Nicknames

### I want the Bluetooth name back

Open the station, tap the pencil button (**Rename**), clear the **Nickname** field and tap
**Save**. The station shows its Bluetooth name again, in the panel and in the list.

To clear the nicknames of every station at once, for example after you've moved your stations
around, open Settings and tap **Clear nicknames**. Groups and saved 1.0 IDs stay.
**Forget saved stations** clears those too.

## Groups

### A group shows up twice

Group names are matched exactly, so "Office" and "office" are two different groups. Open each
station in the one you don't want, tap the folder button (**Group**) and tap the right group
under the field. A group with no stations left in it disappears.

### A group is missing from the list

A group only shows on the **Stations** tab when the last scan found at least one of its
stations. See [A station is missing from the list](#a-station-is-missing-from-the-list).

## Room tab

### "Nothing to watch yet"

The screen also says **Find your base stations on the Stations tab first.** The Room tab only
watches stations the last scan found, and that scan found none.

1. Tap **Go to Stations**.
2. Tap **Scan again** and wait for your stations to show up. If they don't, see
   ["No base stations found"](#no-base-stations-found).
3. Open **Room** again.

Opening **Room** stops a scan that's still running, so a station the scan hadn't found yet
won't be on the tab.

### "Stations share a channel"

The card names the stations and their channel, then says
**Stations that light the same space need their own channel. In SteamVR, open Devices > Base Station Settings > Configure Base Station Channels.**
Two or more 2.0 stations report the same channel. Stations that light the same space disturb
each other's tracking when they share one.

1. Switch Harbor to **Stations** so it disconnects from the stations. It isn't known yet whether
   SteamVR can reach them while Harbor is connected.
2. On your PC, open the SteamVR status window's menu and choose Devices > Base Station Settings >
   Configure Base Station Channels.
3. Wait for SteamVR to find your stations, then choose Automatic Configuration, or click each
   channel to change it.
4. Open **Room** again. The warning goes away once the stations report different channels.

Stations that don't light the same space, for example in different rooms, can share a channel.
1.0 stations don't report a channel, and a 2.0 showing an **Unknown** channel isn't checked.

### A card stays on "Connecting…"

Harbor connects to the stations one at a time, so when you open the tab, the last cards can
take a few seconds. The card at the top counts them as they connect, for example
**2 of 3 stations connected**. If a station can't be reached, its card changes to the message
below.

### "Can't reach this station. Trying again…"

The card also says **Make sure it's plugged in and close enough.** Harbor tried to connect to
the station, or to read from it, and got no answer. It tries for up to 5 seconds, leaves the
station alone for about 10 seconds while it checks the others, then tries again. Once the
station answers, its readings come back by themselves.

- Check that the station is plugged in and the socket is switched on.
- Move your phone closer.
- Switch to **Stations** and back to **Room** to try every station again straight away.

### "Weak signal. Move your phone closer for steadier readings."

The station's signal is **Weak** or **Very weak** (weaker than -75 dBm). Harbor can still read
it, but the readings are less steady. Move your phone closer to the station, ideally into the
same room.

### The Room tab uses too much battery

Open Settings and pick **2 s** or **5 s** under **Room tab**, so Harbor checks each station
less often. Switch back to **Stations** when you're done with the Room tab.

### "Unknown" channel or state

On a 2.0 card:

- **Channel** shows **Unknown** when the station reports something other than a channel from 1
  to 16. Older radio firmware reports a leftover value instead of the channel, though the station
  still uses its real one. Updating the station's firmware may help, see
  [Updating base station firmware](#updating-base-station-firmware).
- **State** shows **Unknown** when the station reports a state Harbor doesn't recognize, or its
  firmware doesn't let Harbor read it. It's the same as **Unknown state** in the station's
  panel; see ["Unknown state"](#unknown-state).

1.0 stations can't report either, so their cards show neither.

## Updating base station firmware

Older base station firmware may not support switching over Bluetooth, may not report its state,
or may report a leftover value instead of its channel. Update it from SteamVR on your PC. The
same steps are on Harbor's **Help** tab.

**Base Station 2.0**

1. Connect your headset to your PC and open SteamVR.
2. In SteamVR's menu, choose Devices > Update Device, then pick your base stations.
3. SteamVR updates them over Bluetooth. Keep them plugged in until it finishes.

**Base Station 1.0**

1. Unplug the station and connect it to your PC with a micro-USB cable.
2. Hold the Channel button on the back while you plug the power back in.
3. SteamVR starts the update once it sees the station.
4. Do one station at a time, and unplug nothing until it finishes.

HTC's support pages have the full steps:

- Updating the base stations via Bluetooth:
  https://www.vive.com/uk/support/vive-pro-hmd/category_howto/updating-the-base-stations-via-bluetooth.html
- Updating the base stations via cable connection:
  https://www.vive.com/au/support/vive-pro2/category_howto/updating-the-base-stations-via-cable-connection.html

## Reporting a bug

Open an issue in [GitHub Issues](https://github.com/Enigmyy/Harbor/issues). The
**Source code on GitHub** button at the bottom of Harbor's Settings takes you to the project
too. Please include:

- Your phone model
- Your Android version
- Your station model (Base Station 2.0 or Base Station 1.0)
- What you tapped, and the exact message Harbor showed
- Harbor's Bluetooth log: open Settings > **Bluetooth log**, tap the copy button (**Copy**) and
  paste it into the issue

Copy the log soon after the problem, before you close Harbor. It's only kept in memory, so
closing Harbor clears it. It shows your stations' Bluetooth addresses, and a 1.0's ID inside its
commands, but no nicknames. See [Using Harbor](Using-Harbor#debug) for more on the log.

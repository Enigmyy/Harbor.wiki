This page walks you through finding your base stations with Harbor and switching them on, to
standby (2.0 only), and to sleep, one at a time, by group or all at once.

## Before you start

You need:

- A phone running Android 12 or newer, with Bluetooth Low Energy. Most phones have it.
- Your base stations plugged into power.
- Your phone close to the stations. The same room works best.

You don't need a PC or SteamVR running. Harbor talks to the stations directly from your phone.

## Installing

Harbor is installed from its APK, which you download from the
[Releases page](https://github.com/Enigmyy/Harbor/releases).

1. On your phone, download the latest `.apk` from the Releases page, for example
   `harbor-1.0.0.apk`.
2. Open the downloaded file. If Android asks, allow your browser or file manager to install
   unknown apps.
3. Tap **Install**.

To update, install a newer APK over the old one. Your nicknames, groups, saved IDs and settings
stay.

If Android says **App not installed**, see
[Troubleshooting](Troubleshooting#app-not-installed).

## First launch and permission

Harbor needs one permission: Android's **Nearby devices**. It doesn't ask for your location.
Harbor tells Android that it never uses Bluetooth scans to work out where you are.

1. Open Harbor. It shows **Find your base stations** and explains:
   **Harbor needs the Nearby devices permission to find base stations over Bluetooth.**
2. Tap **Allow**.
3. Android asks whether Harbor may find nearby devices. Choose **Allow**.

If Bluetooth is off, Harbor shows **Bluetooth is off**. Tap **Turn on** and accept Android's
prompt, or switch Bluetooth on from quick settings. Harbor starts looking as soon as Bluetooth
is on.

If you denied the permission, see [Troubleshooting](Troubleshooting).

## Finding your stations

Once the permission is granted and Bluetooth is on, Harbor starts scanning by itself. A thin
progress bar runs under the top bar while it scans; screen readers call it **Scanning**. Until
the first station turns up, the screen shows **Looking for base stations**.

Harbor recognizes stations by their Bluetooth name:

| Station | Bluetooth name |
| --- | --- |
| Valve Base Station 2.0 | **LHB-** followed by 8 characters, for example `LHB-1A2B3C4D` |
| HTC Vive Base Station 1.0 | **HTC BS** followed by 6 characters |

Each station appears in the list as a card with its Bluetooth name. Under the name you see its
model and signal strength, for example **Base Station 2.0 · -58 dBm**. A station you've renamed
shows its nickname instead, with its Bluetooth name first in the line under it, for example
**LHB-1A2B3C4D · Base Station 2.0 · -58 dBm**. The list is sorted by the name each station
shows. If you've put stations in [groups](#groups), each group has its own part of the list.

A scan runs for 20 seconds, then stops to save battery. You can make it shorter or longer under
[Scanning](#scanning) in Settings. To look again, tap the refresh button
(the circular arrow, labeled **Scan again**) in the top bar. It's greyed out while a scan is
running. If nothing was found, the screen shows **No base stations found** with a
**Scan again** button. Going to the **Stations** tab while the list is empty, for example after
**Clear found stations**, starts a scan too.

Tap a station's card to control it. The **Sleep** button on the right of each card puts that
station to sleep without opening it, see [Switching from the list](#switching-from-the-list).

## Controlling a Base Station 2.0

Tapping a 2.0 station opens a panel at the bottom of the screen. The station's name is at the
top, with two buttons next to it: a folder for [putting it in a group](#groups) and a pencil for
[renaming the station](#renaming-a-station).

1. Harbor connects and reads the station's current state. While it works, you see
   **Connecting…** and a progress bar.
2. The line under the name then shows **On**, **Standby** or **Sleep**, and the matching button
   is highlighted.
3. Tap **On**, **Standby** or **Sleep** to switch the station. The line under the name updates
   once the command goes through.

If Harbor can't tell what state the station is in, it shows **Unknown state**. The buttons
still work.

What the states mean:

- **On**: the station runs normally.
- **Standby**: the station turns its lasers off but stays ready, so it comes back quickly.
  Only 2.0 stations have standby.
- **Sleep**: the station powers down further and its motor stops. This uses the least power,
  but it takes longer to come back.

The panel connects for each read or command and disconnects right after. It never holds on to
the station, so SteamVR on your PC can still talk to it. The
[Room tab](#watching-your-stations-in-the-room-tab) works differently.

Swipe the panel down to close it. If it was still connecting or sending a command, Harbor lets
that finish before it connects to a station again, so the next panel you open, or the next
switch from the list, can take a moment longer.

## Controlling a Base Station 1.0

1.0 stations work differently. They can't report whether they're on, and every command has to
carry the station's ID. They offer **On** and **Sleep**, but no standby.

First, find the station's ID. It's 8 characters, printed on a sticker on the back of the
station.

1. Tap the 1.0 station in the list. The panel shows the station's name and the line
   **1.0 stations can't report whether they're on**.
2. Type the ID into the **Station ID** field. The hint under it reads
   **The 8 characters printed on the back**. The field only takes the digits 0-9 and the
   letters A-F. If you've switched this station with Harbor before, the field already holds
   the ID you used last time.
3. Harbor checks the ID against the station. The last 4 characters of the ID must match the
   end of the station's Bluetooth name, shown at the top of the panel (under the nickname, if
   you gave the station one). If they don't, you see
   **This ID doesn't match this base station** and the buttons stay greyed out.
4. Tap **On** or **Sleep**.

After a command goes through, the line under the name shows **Switched on** or
**Going to sleep**. That means Harbor sent the command. The station can't confirm what it did.

- **On** wakes the station and tells it to stay on, with no timeout.
- **Sleep** sends two commands: the first turns the station's power management back on, the
  second sets a 1-second timeout. The station goes to sleep when that runs out.

Harbor remembers the ID once a command with it goes through, and fills it in the next time you
open that station. A 1.0 station can't confirm anything, so a command that was sent counts as
working. To use a different ID, type over it. The new ID replaces the saved one once a command
with it goes through.

The buttons on the station list and the launcher shortcuts use the saved ID too. Until a 1.0
has one, they skip it.

Harbor's 1.0 support follows the public protocol documentation (see
[Base station protocol](Base-Station-Protocol)), but it hasn't been tested on a real 1.0
station yet. If you own one, please report whether it works in
[GitHub Issues](https://github.com/Enigmyy/Harbor/issues).

## Renaming a station

You can give each station a nickname, such as "Desk left", so you don't have to tell them apart
by Bluetooth name. This works the same way for 2.0 and 1.0 stations.

1. Tap the station in the list to open its panel.
2. Tap the pencil button next to the name (labeled **Rename**). The **Rename** dialog opens.
3. Type a nickname in the **Nickname** field, up to 32 characters.
4. Tap **Save**, or **Cancel** to leave the name as it was.

The nickname then shows at the top of the panel and in the station list. The Bluetooth name
stays visible under it in both places, so you can still check a 1.0 station's ID against it.

To go back to the Bluetooth name, open **Rename**, clear the field and tap **Save**. The text
under the field reminds you: **Leave empty to show its Bluetooth name**. Saving the Bluetooth
name itself as the nickname does the same.

## Switching from the list

You don't have to open each station to switch it. At the top of the **Stations** tab is an
**All stations** card with two buttons:

- **On**, with a power icon, switches every station in the list on. Hold it down and it says
  **Switch all on**.
- **Sleep**, with a moon icon, puts every station in the list to sleep (**Put all to sleep**).

Each station's card has a **Sleep** button on the right too. Hold it down and it names the
station, for example **Put Desk left to sleep**. It puts just that station to sleep. Tapping the
rest of the card still opens the station's panel.

The **Sleep** buttons put stations to sleep, 2.0 and 1.0 alike. To have them put 2.0 stations in
standby instead, turn on **Standby instead of sleep** in [Settings](#settings). They then say
**Standby**, and holding one down says standby too, for example **Put all in standby**. 1.0
stations have no standby, so they still go to sleep. To put just one 2.0 in standby, use
**Standby** in its panel.

On a narrow screen or with a large font size, each card's button moves under the station's
name, and the **All stations** and group buttons go on a line of their own under the heading.
A long group name does the same.

Harbor switches the stations one at a time, because Android tends to fail Bluetooth connections
that overlap. The station being switched shows a small spinner where its **Sleep** button was. Until
Harbor is done, the other buttons and the cards can't be tapped, the other tabs and Settings
won't open, and no scan starts. Starting a switch also stops a scan that's still running.

If Harbor can't reach a station, it tries for up to about 15 seconds, then gives up on it and
moves on to the next one.

When it's done, a message bar at the bottom of the screen sums up. It can say up to three
things, for example:

- **4 stations switched on.** or **1 station put to sleep.**
- **Couldn't reach Desk left.** Harbor names every station that didn't answer.
- **Skipped HTC BS 3A34CD. A 1.0 needs its ID saved first: switch it once from its panel.**

A 1.0 station's commands need its ID (see
[Controlling a Base Station 1.0](#controlling-a-base-station-10)), and the list has nowhere to
type it. So Harbor skips a 1.0 until a command from its own panel has saved its ID. After that,
the list's buttons include it.

## Groups

If you have stations in more than one room, or a few you always switch together, you can put
them in groups.

1. Tap the station in the list to open its panel.
2. Tap the folder button next to the pencil (labeled **Group**). The **Group** dialog opens.
3. Type a name in the **Group name** field, up to 32 characters, and tap **Save**. If you've
   made groups before, they're also shown under the field. Tap one to put the station in it
   straight away.

A station is in one group at most, so picking another group moves it. Group names ignore case:
typing "office" when another station is already in "Office" puts this one in "Office" too.

To take a station out of its group, open **Group**, clear the field and tap **Save**. The text
under the field reminds you: **Leave empty to take it out of its group**.

On the **Stations** tab, each group has its own heading, and the groups are sorted by name.
Each heading has its own **On** and **Sleep** buttons (for example **Switch Office on** and
**Put Office to sleep**). They work like the **All stations** buttons, but only for that
group's stations. Stations that aren't in a group come last, under **No group**. That heading
only shows once at least one station in the list is in a group. The **All stations** buttons
still switch every station in the list, grouped or not.

A group only shows on the list when the scan has found at least one of its stations.

## Launcher shortcuts

Long-press Harbor's icon to get two shortcuts: **All on** and **Sleep all**. You can also drag
either one onto your home screen.

A shortcut opens Harbor on the **Stations** tab, which scans and waits until no new station has
turned up for 2 seconds. Then it switches every station it found, the same way the
**All stations** buttons do. That includes skipping a 1.0 that has no saved ID yet, and putting
2.0 stations in standby instead of sleep if you've turned that on in [Settings](#settings). If
the scan time runs out first, Harbor switches the stations it has found by then.

- If a station's panel or Settings is open, the shortcut closes it and carries on.
- If Harbor is still switching stations from the list, the shortcut is ignored.
- If Harbor doesn't have the Nearby devices permission yet, or Bluetooth is off, the shortcut
  waits until that's sorted out.
- If you tap a station, switch tabs, open Settings or leave Harbor before it runs, the shortcut
  is cancelled.
- A station that shows up much later than the others can be missed. Then just use the
  **All stations** buttons.

## Watching your stations in the Room tab

The bar at the bottom of the screen has three tabs: **Stations**, the list described above,
**Room** and [Help](#help-tab). The Room tab keeps an eye on the stations your last scan found,
so you can check that they're all reachable and set up right.

If no scan has found a station yet, the tab shows **Nothing to watch yet**. Tap
**Go to Stations**, which starts a scan, wait for your stations to show up, then open **Room**
again. Opening **Room** stops a scan that's still running, and the refresh button is hidden
while the tab is open.

A card at the top sums up how many stations Harbor is connected to, for example
**2 of 3 stations connected**. Until the first one connects, it says
**Connecting to your stations…**. Its icon is a tick once every station is connected, and a
warning sign if Harbor can't reach one of them.

Each station gets a card of its own, sorted by the name it shows. A renamed station has its
nickname at the top of the card and its Bluetooth name under it. Until Harbor has connected, the
card shows **Connecting…**. Then it shows:

- **Signal**: signal strength in dBm, as in the station list, followed by a word and a bars
  icon, for example **-58 dBm · Strong**. Closer to zero is stronger.
- **Response**: how many milliseconds the station takes to answer a small Bluetooth request,
  followed by a word, for example **42 ms · Fast**. Harbor shows the middle value of its last 5
  checks.
- **State** (2.0 only): **On**, **Standby** or **Sleep**, or **Unknown** if Harbor can't read
  or doesn't recognize it.
- **Channel** (2.0 only): the station's channel, 1 to 16, or **Unknown** if the station reports
  something else.

What the words mean:

| Signal | dBm |
| --- | --- |
| **Strong** | -65 or closer to zero |
| **Good** | -66 to -75 |
| **Weak** | -76 to -85 |
| **Very weak** | below -85 |

| Response | Milliseconds |
| --- | --- |
| **Fast** | under 150 |
| **OK** | 150 to 400 |
| **Slow** | over 400 |

When the signal is **Weak** or **Very weak**, the card adds
**Weak signal. Move your phone closer for steadier readings.**

If Harbor can't reach a station, its card says **Can't reach this station. Trying again…** and
**Make sure it's plugged in and close enough.** Harbor keeps trying, see
[Harbor stays connected while the tab is open](#harbor-stays-connected-while-the-tab-is-open).

A 1.0 card shows only **Signal** and **Response**, with the line
**1.0 stations can't report their state or channel.**

### What the response time means

The **Response** number is a Bluetooth round trip between your phone and the station. Most of it
is the wait for the next moment the two exchange Bluetooth packets, so tens of milliseconds is
normal. It says nothing about tracking: it isn't a delay between the station and your headset or
controllers.

Base stations only send out light, so which tracker sees which station is only known to SteamVR
on your PC. Harbor can't show it, and the note at the bottom of the tab says so.

### When stations share a channel

Each 2.0 station that lights the same space needs its own channel, or the stations disturb each
other's tracking. If two or more 2.0 stations report the same channel, a warning card at the top
of the tab shows **Stations share a channel** and names them, for example
**Desk left and Desk right are both on channel 3.** The **Channel** on each of their cards is
marked with a warning sign.

To fix it, change the channels in SteamVR on your PC: open the SteamVR status window's menu,
then Devices > Base Station Settings > Configure Base Station Channels. Switch Harbor to
**Stations** first, because it isn't known yet whether SteamVR can reach the stations while
Harbor is connected to them. The steps are in
[Troubleshooting](Troubleshooting#stations-share-a-channel).

### Harbor stays connected while the tab is open

While the Room tab is open, Harbor holds a Bluetooth connection to each station and checks them
one after another, about once a second. You can make that every 2 or 5 seconds under
[Room tab](#room-tab) in Settings, which uses less battery. The note at the bottom of the tab
says how often Harbor checks.

A station that Harbor can't reach, or that stops answering, shows
**Can't reach this station. Trying again…**. Harbor tries it again after about 10 seconds, and
keeps checking the others meanwhile. Once it answers, its readings come back.

Switching to another tab, opening Settings, leaving Harbor or turning Bluetooth off ends the
connections. Coming back to Harbor, or back from Settings, with the Room tab open connects again.

It isn't known yet whether stations keep advertising, or whether SteamVR can still manage their
power, while Harbor is connected to them. Switch back to **Stations** when you're done with the
Room tab, and before you start a VR session.

## Help tab

The **Help** tab, the third tab in the bottom bar, has troubleshooting tips you can read without
leaving Harbor: what Harbor needs, what to try when stations don't show up or won't switch, how
to update your base stations' firmware, fixing a shared channel on the Room tab, and what to do
if you're still stuck.

It works even when Bluetooth is off or Harbor doesn't have the Nearby devices permission yet,
since that's often what's wrong. Opening **Help** stops a scan that's still running. The full
version of these tips is on [Troubleshooting](Troubleshooting).

## Settings

Tap the gear button (labeled **Settings**) in the top bar. It's there on every screen, but
greyed out while Harbor is switching stations from the list. Opening Settings stops a scan
that's still running, and Harbor scans again when you leave Settings. The Room tab lets go of
the stations until you come back. Harbor remembers your choices.

### Appearance

Choose **System**, **Light** or **Dark**. Harbor is dark until you change it. **Light** swaps
the night sky for a pale daytime one; everything else stays where it was. **System** follows
your phone's dark theme setting.

The screen Android shows while Harbor starts up follows your choice from the next time you
open Harbor.

### Scanning

Choose how long a scan runs before it stops on its own: **10 s**, **20 s**, **30 s** or
**1 min**. It's **20 s** until you change it. The page reminds you:
**Scans stop on their own after this long, to save battery.** A longer scan gives a far-away
station more time to show up. The new length applies from the next scan.

### Room tab

Choose how often the [Room tab](#watching-your-stations-in-the-room-tab) checks each station:
**1 s**, **2 s** or **5 s**. It's **1 s** until you change it. As the page says:
**How often each station is checked. Checking less often uses less battery.** The note at the
bottom of the Room tab follows your choice, for example **every 5 seconds**.

### Base stations

**Standby instead of sleep** only works on Base Station 2.0. The line under it says so:
**Only works on Base Station 2.0. 1.0 stations have no standby and still go to sleep. On 2.0s, the list's Sleep buttons and the Sleep all shortcut use standby instead.**

It's off at first. Turn it on and the **Sleep** buttons on the
**Stations** tab (for all stations, a group or one station) and the **Sleep all** shortcut put
2.0 stations in standby instead of sleep. The buttons change to **Standby** to match, and so
does what they say when held down, for example **Put Desk left in standby**. The message bar
says something like
**2 stations put in standby.** 1.0 stations have no standby, so they still go to sleep, and
the message counts them on their own, as in **1 station put to sleep.**

The **Sleep** button in a 2.0's panel always means sleep, whatever this is set to.

### Saved data

Each of these asks first. Tap **Clear** or **Forget** to go ahead, or **Cancel**. None of them
change your settings.

- **Clear nicknames** clears every nickname, so each station shows its Bluetooth name again.
  Groups and 1.0 IDs stay. It can't be undone.
- **Clear found stations** empties the station list, and Harbor shows
  **Found stations cleared**. When you go back to the **Stations** tab, Harbor scans again.
  Nicknames, groups and 1.0 IDs stay. Use it when the list still shows a station that's gone,
  for example one you've unplugged.
- **Forget saved stations** clears every nickname, group and 1.0 ID Harbor has saved on your
  phone. It can't be undone. Afterwards every station shows its Bluetooth name again, the list
  has no groups, and you have to type each 1.0's ID once more before the list's buttons and the
  shortcuts include it.

### Debug

**Bluetooth log** shows what Harbor has done over Bluetooth recently: connecting to and
disconnecting from stations, the states it read, the commands it sent, the Room tab's
connections and retries, and any errors. Each line starts with the time, down to the
millisecond, and the newest lines are at the bottom.

- Tap the copy button (**Copy**) to copy the whole log, for example to paste into a
  [bug report](Troubleshooting#reporting-a-bug).
- Tap the trash can (**Clear**) to empty it.

Stations show up in the log by their Bluetooth address, not their name. Nicknames aren't in it,
but a 1.0's ID is, inside the commands Harbor sent it.

The log keeps the last 300 lines. It's only kept in memory, never saved or sent anywhere, so
it's empty again once Harbor has been closed. If it says **Nothing logged yet**, switch a
station or open the Room tab, then come back.

### About

**About Harbor** shows the version you have installed, the license (the GNU GPL, version 3 or
later, with no warranty) and a **View licenses** button that lists the licenses of the
open-source code Harbor is built with.

At the very bottom of Settings is the version you have, for example **Harbor 1.0.0**, and a
**Source code on GitHub** button. It opens [Harbor's repository](https://github.com/Enigmyy/Harbor)
in your browser, where you can also report a bug. Harbor itself has no internet access; your
browser opens the page. If your phone has no app that can open the link, Harbor says
**No app to open the link**.

## Tips

- Opening a station or switching from the list stops the scan, because Android connects more
  reliably when it isn't scanning. The list stays. Tap refresh when you want to scan again.
- Leaving Harbor stops the scan. Coming back to the **Stations** tab starts a new one, and
  coming back to the Room tab reconnects it. If a station's panel or Settings is open when you
  come back, Harbor doesn't scan underneath it, so the list stays as it was.
- The dBm number is signal strength. Closer to zero means stronger, so the station with the
  number nearest zero is usually the closest one.
- On a 2.0, the state shown after you switch is the one Harbor sent. To read the station again,
  close the panel and tap the station again.
- A 1.0 station's Bluetooth name ends with the last 4 characters of its ID. Use that to match a
  station in the list to the sticker on its back, then rename it so you don't have to match it
  again.
- Nicknames, groups, saved IDs and your settings are stored on your phone, and Harbor doesn't
  send them anywhere. Installing a newer version of Harbor over the old one keeps them.
  Uninstalling Harbor removes them from the phone, though Android's own app backup may bring
  them back if you reinstall. To clear them yourself, use **Clear nicknames** or
  **Forget saved stations** under [Saved data](#saved-data).
- Harbor is dark until you pick **Light** or **System** under [Appearance](#appearance).
  Panels, dialogs and messages show up straight away, without sliding in.
- With a large font size, the messages that fill the screen, such as **Bluetooth is off** or
  **No base stations found**, scroll, so their buttons stay within reach.

If something doesn't work, check the [Help tab](#help-tab) or see
[Troubleshooting](Troubleshooting).

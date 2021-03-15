# Elite Dangerous Market Connector (EDMC)

Elite Dangerous Market Connector ("EDMC") is a third-party application
for use with [Frontier Developments](https://www.frontier.co.uk)'
("Frontier") game
"[Elite Dangerous](https://www.elitedangerous.com/)" ("the game").
Its purpose is to facilitate supplying certain game data to, and in some
cases retrieving it from, a number of websites and other tools.

To do this it utilises the Journal Files written by the game when played
on a PC.  It also makes use of Frontier's Companion API ("Frontier's CAPI"),
accessible once you've authorised this application.

## Supported Platforms

The primary platform for this application is Windows 10 (any version
currently supported by Microsoft).  It will probably also function on
the following, but no testing is done on them: Windows 7, Windows 8,
Windows 8.1.

MacOS and Linux, and possible other platforms able to run a Python 3
program, are supported by
[running from source](https://github.com/EDCD/EDMarketConnector/wiki/Running-from-source).
Once you have the application working using the information on that page 
come back here for some configuration guidance.

You can run the application on the same PC on which you're running
Elite Dangerous or on another PC connected via a network share.

Consoles, i.e. PS4 and Xbox, are not supported.

## Supported websites and tools

 * [Elite Dangerous Data Network](https://github.com/EDCD/EDDN/wiki)
 (“EDDN”) - relays any data sent to it out to its listeners (EDDB,
 Inara, EDSM and others).
 * [Elite Dangerous Star Map](https://www.edsm.net/) ("EDSM") - one of
 the sites that keeps data about all player-known systems in the game to
 facilitate such activities as exploration and trading.
 * [Elite: Dangerous Database](https://eddb.io/) (“eddb”) - another of
 the general data sites.
 * [Inara.cz](https://inara.cz) ("Inara") - another of the general data
 sites.
 * [Elite &amp; Dangerous Roguey](https://roguey.co.uk/elite-dangerous/)
 ("Roguey's") - a collection of tools to assist players with things like
 trading.
 * [E:D Shipyard](http://edsy.org) ("EDSY") - a website for examining
 ship builds and seeing the effects of changes to them.
 * [Coriolis.io](http://coriolis.io) ("Coriolis") - another ship builds
 tool.
 * [Trade Dangerous](https://github.com/eyeonus/Trade-Dangerous/wiki) -
 a set of powerful trading tools for Elite Dangerous.

These are just a few of the third-party tools that have built up around
the game.
The [Elite Dangerous Community Developers](https://edcd.github.io/)
("EDCD" website lists some more, and we're sure there are others.

## Contributing
If you think you have a good idea for extending or improving EDMC then please read [Contributing.md](https://github.com/EDCD/EDMarketConnector/blob/main/Contributing.md).

## Functionality

 * Optionally saves station commodity market prices to files on your
 computer that you can load into trading tools such as Trade Dangerous.

 * Optionally saves a record of your ship loadout to files on your
 computer that you can load into outfitting tools such as EDSY or Coriolis.

 * Optionally sends station commodity market prices, other station data,
 system and faction information and body scan data to: EDDN, EDSM, Inara.

 * Optionally sends your Cmdr's details, ship details, cargo, materials
 and flight log to EDSM.

 * Optionally sends your Cmdr's details, ship details, cargo, materials,
 missions, community goal progress, and flight log to Inara.

 * Command-line tool `EDMC.exe` which can be used to save various data
 to files or send it over EDDN.  See `EDMC.exe -h` for options.

 * Export your current ship's build to either EDSY or Coriolis.

 * View the EDDB, EDSM or Inara page for a game star system.

 * View the EDDB, EDSM or Inara page for a game station.

There is also support for third-party [plugins](Plugins) which offer
extra functionality.

---
# Usage

Start the application before entering the game to ensure that you don't miss any
data.

## Journals

This application needs to know where your Game Journal files are in order to
function.

###  Windows
On Windows these will always be in one standard location, because
that's determined by where the game writes them.  It will always be:

`Saved Games\Frontier Developments\Elite Dangerous`

and this is the default.  To access this reliably in a File Explorer window use
the path:

`shell:SavedGames\Frontier Developments\Elite Dangerous\`

*If you ever have a need to move `Saved Games` to another drive then you must
do this via the `Properties` on its right-click menu, else neither the game nor
this application will be able to find the new location.*

### Linux
If you're running the Game via Steam on Linux then your journal files should
be located at:

`~/.steam/steam/steamapps/compatdata/359320/pfx/drive_c/users/steamuser/Saved Games/Frontier Developments/Elite Dangerous`

So set `Settings` > `Configuration` > `E:D journal file location` to point to 
there.

If you have file-shared the Game Journals from another machine that's 
running the game and mounted them on your Linux machine then you will need to
configure this to point to where you mounted them.

### macOS
It has not been possible to run the Game on macOS for many years now, so the
only use of this Application is if you have file-shared the Game Journals and 
mounted them on your macOS machine.

Thus you will need to configure `Preferences` > `Configuration` > 
`E:D journal file location` to point to where you have mounted them.


## Caveat on starting EDMC first
However, *if your most recent game session didn't include you logging
all the way into the game* then:

 * No 'Cmdr' name will be displayed - the application doesn't yet
 know this.  EDMC has multi-account/commander support, and doesn't
 assume it should use the last Commander.
 * No 'Ship' name will be displayed.
 * No 'System' name will be displayed.
 * No 'Station' name will displayed.
 * You might not be able to click the 'Update' button.

This can also be caused by a corrupt or incomplete most recent Journal
file.
See
[Troubleshooting - Credentials settings are greyed out](Troubleshooting#credentials-settings-are-greyed-out)

If the 'Update' button is clickable then using it will fetch the latest
data from the Frontier CAPI and the fields mentioned above should be
filled in.

---

The user-interface is deliberately minimal - your choice of data is automatically downloaded, transmitted and/or saved when you start Elite: Dangerous, land at a station, jump to a system or scan a body. 

## Commander Name
This is the part of the UI with the label "Cmdr:".

If you aren't in a Private Group, nor taking part in Multi-Crew, then
the text to the right of the label will simply show your current Commander's
name.

If you are in a Private Group then then it will be of the form:
`<Command Name> / <Group Name>`.  Keeping in mind that `<Group Name>`
will simply be the name of the Commander whose Private Group you are
currently using.

If you are taking part in Multi-Crew activities on another Commander's
ship then this will be of the form: `<Commander Name> / <Name of Commander whos ship you're in>`.

You can differentiate this from the Private Group case by checking if you
have a 'Ship:' or 'Role:' label, see below.

## Ship Name
The text next to the label 'Ship:' will contain either the model of
your ship, or if you have set a ship name in the game 'Livery'
interface it will show that instead.

Click on the ship name to view its loadout on your chosen 'Shipyard'
provider in your web browser.

 * Change which provider you use on 'File' &gt; 'Settings' &gt;
 'Configuration' (tab) &gt; 'Preferred websites' &gt; 'Shipyard'.

If you are in Multi-Crew on another Commander's ship then
the label will change to 'Role:' and the text will be the role you're
currently fulfilling on the ship.  You **cannot** click the text to
access the build of the ship you're Multi-Crewing in.

## System name
Click on the system name to view its entry on your chosen 'System'
provider in your web browser.

 * Change which provider you use on 'File' &gt; 'Settings' &gt;
 'Configuration' (tab) &gt; 'Preferred websites' &gt; 'System'.
 * If your selected provider doesn't yet have data for the system in
 question then mouse-over will show a 'stop sign' icon.
 * Whether you use EDSM as the provider or not you might see an extra
 image at the end of the System name:
 	1. &lt;Green Circle&gt; - This system is known to EDSM,
	   including co-ordinates.
	1. &lt;Red Circle&gt; - This system is *not* known to EDSM.
	1. &lt;Yellow Star&gt; - You were the first to report this
	   system to EDSM.
	1. &lt;?&gt; - An error occurred checking the status of the
	   system on EDSM.

## Station name
Click on the station name to view its entry on your chosen 'Station'
provider in your web browser.

 * Change which provider you use on 'File' &gt; 'Settings' &gt;
 'Configuration' (tab) &gt; 'Preferred websites' &gt; 'Station'.
 * This works whilst docked, or after requesting docking permission.
  You might see an `×` character as the name sometimes when not docked.
  This means the application has determined that you are in a populated 
  system and clicking this `×` will open the *system* page so you can
  see a listing of stations in the current system.
 * Similarly to the 'System' name, this might not be clickable if your
 chosen 'Station' provider doesn't have data for the station in question.
 You'll see the 'stop sign' icon on mouseover if this is the case.

## Update button

This button will not be available until
[Frontier Authentication](Troubleshooting#problems-with-frontier-authentication)
is completed for the currently active Commander.

**Remember, the application will automatically respond to game data so as
to update and/or send it as needed**.  *Under normal circumstances you
won't ever need to press this button.*

But if, for instance, you've been docked in a station for 15 minutes and
want to ensure that EDDB etc have the latest commodities information
then you can press the 'Update' button to trigger this.

There is an enforced cooldown on how often you can do this so as to not
over-tax the Frontier CAPI service. The text 'Update' will change to
'cooldown XXs' during this cooldown.

Plugins might have their own internal cooldowns or queues which
cause pressing this button to not necessarily send/update data,
immediately or at all.

## Bottom status line

The bottom-most line of EDMC, just below the 'Update' button, is used
for short messages conveying status information and/or errors.

## If you encounter problems

Please see [Troubleshooting](Troubleshooting.md), including the location of
the [Log Files](Troubleshooting#debug-log-files).

--- 
![Windows screenshot](https://github.com/EDCD/EDMarketConnector/raw/main/img/win.png) &nbsp; ![Mac screenshot](https://github.com/EDCD/EDMarketConnector/raw/main/img/mac.png)

![Windows screenshot](https://github.com/EDCD/EDMarketConnector/raw/main/img/win_dark.png) &nbsp; ![Mac screenshot](https://github.com/EDCD/EDMarketConnector/raw/main/img/mac_dark.png)

![Windows screenshot](https://github.com/EDCD/EDMarketConnector/raw/main/img/win_transparent.png)

---
# Miscellaneous
To get started with the application see
[Installation & Setup](Installation-&-Setup)
and [New user guide](New-user-guide).

Support is available in the #edmc channel of the
[![Discord chat](https://img.shields.io/discord/164411426939600896.svg?style=social&label=Discord%20chat)](https://discord.gg/usQ5e6n)
for [EDCD (Elite Dangerous Community Developers)](https://edcd.github.io/).

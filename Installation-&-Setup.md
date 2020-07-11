Installation
===

* Windows:

    * Requires Windows 7 or later, but note only Windows 10 is tested.
    * Download the `.msi` package of the [latest release](https://github.com/EDCD/EDMarketConnector/releases/latest).
    * Double-click on it to install.
    * Run **Elite Dangerous Market Connector** from the Start Menu or Start Screen.

* Windows in custom location, i.e. a different drive:
    * In Windows "Apps" uninstall "Elite Dangerous Market Connector".
    * At a Command Prompt type, e.g.:

        `msiexec /i "X:\path\to\EDMarketConnector_win_NNN.msi" INSTALLDIR="Y:\destination\EDMarketConnector`

    Future updates will also be installed to this location.


* Linux with Steam Play:

    * Copy and paste the following into a Terminal app window:

        `mkdir -p ~/.steam/steam/steamapps/compatdata/359320/pfx/drive_c/users/steamuser/Saved\ Games/Frontier\ Developments/Elite\ Dangerous`

        and press Enter (assuming that your Steam library is in the default `~/.steam` location).
    * (Re)-start the game.
    * Follow the instructions on [running from source](https://github.com/EDCD/EDMarketConnector/wiki/Running-from-source).
    * Adjust the “E:D journal file location” setting on the Configuration tab to point to `~/.steam/steam/steamapps/compatdata/359320/pfx/drive_c/users/steamuser/Saved Games/Frontier Developments/Elite Dangerous`.

* Linux with Wine:

    * Follow the above instructions for Windows.

* Mac:

    * For EDMC 3.44 and later you'll need to [run from source](https://github.com/EDCD/EDMarketConnector/wiki/Running-from-source).
    * For EDMC 3.43 and earlier there are packages available.
        * Requires Mac OS 10.10 or later.
        * Download the `.zip` archive of the [latest release](https://github.com/EDCD/EDMarketConnector/releases/latest).
        * The zip archive contains the **EDMarketConnector** app - move this app to **Applications** or wherever you want it.
        * Double-click on the app to run it.

Setup
--------
The first time that you run the app while playing the game you are redirected to Frontier's authentication website and prompted for your username and password. This is the same username and password combination that you use to log into the Elite: Dangerous launcher.

This step is required so that the Frontier servers can send the app *your* data and the data for the station that *you* are docked at. Refer to the [Privacy Policy](Privacy-Policy.md) for how this app handles your data.

Some options work by reading the Elite: Dangerous game's log files. If you're running this app on a different machine from the Elite: Dangerous game then adjust the “E:D journal file location” setting on the Configuration tab to point to the game's log files.

### Output

This app can save a variety of data in a variety of formats:

* Market data
  * Trade Dangerous format file - saves commodity market data as files that you can load into [Trade Dangerous](https://github.com/eyeonus/Trade-Dangerous/wiki).
  * CSV format file - saves commodity market data as files that you can upload to [mEDI's Elite Tools](https://github.com/mEDI-S/mEDI_s-Elite-Tools).

  Note that the above tools can be configured to consume data from the “[EDDN](https://github.com/EDCD/EDDN/wiki)” data feed (see below). You may find using the EDDN feed easier and more productive than using these data files.

* Ship loadout
  * After every outfitting change saves a record of your ship loadout as a file that you can open in a text editor and that you can import into [E:D&nbsp;Shipyard](http://www.edshipyard.com), [Coriolis](https://coriolis.edcd.io) or [Elite Trade Net](http://etn.io/).

By default these files will be placed in your Documents folder. Since this app will create a lot of files if you use it for a while you may wish to create a separate folder for the files and tell the app to place them there.

### EDDN

* Station data
  * Sends station commodity market, outfitting and shipyard data to “[EDDN](https://github.com/EDCD/EDDN/wiki)” from where you and others can use it via trading tools such as [eddb](http://eddbs.io/), [EDSM](https://www.edsm.net/), [Elite Trade Net](http://etn.io/), [Inara](https://inara.cz), [mEDI's Elite Tools](https://github.com/mEDI-S/mEDI_s-Elite-Tools), [Roguey's](https://roguey.co.uk/elite-dangerous/), [Trade Dangerous](https://github.com/eyeonus/Trade-Dangerous/wiki) with the [EDDBlink](https://github.com/eyeonus/Trade-Dangerous/wiki/Plugin-Options#eddblink) plugin, etc.
  * Sends system and faction information and the results of your planet scans to “[EDDN](https://github.com/EDCD/EDDN/wiki)” from where you and others can use it via online prospecting tools such as [eddb](https://eddb.io/), [EDSM](https://www.edsm.net/), [Inara](https://inara.cz), etc.
  * You can choose to delay sending this information to EDDN until you're next safely docked at a station. Otherwise the information is sent as soon as you enter a system or perform a scan.

### EDSM

You can send a record of your Cmdr's details, ship details, cargo, materials, missions and flight log to [Elite Dangerous Star Map](https://www.edsm.net/). You will need to register for an account and then follow the “[Elite Dangerous Star Map credentials](https://www.edsm.net/settings/api)” link to obtain your API key.

### Inara

You can send a record of your Cmdr's details, ship details, cargo, materials, missions, community goal progress, and flight log to [Inara](https://inara.cz/). You will need to register for an account and then follow the “[Inara credentials](https://inara.cz/settings-api/)” link to obtain your API key. Your flight log on Inara is updated in real-time. Other information is updated on startup and then less frequently - typically on leaving a station.


Uninstall
===
Mac:

* Delete the **EDMarketConnector** app.

Windows:

* Uninstall **Elite Dangerous Market Connector** from Control Panel → Programs.  NB: Registry keys will remain in place.

Note: Uninstalling the app does not delete any output files that it has previously written.

See also [Location of configuration files](Troubleshooting#location-of-configuration-files).

# SC Flight Deck

Live Star Citizen telemetry on a CORSAIR XENEON EDGE, any spare monitor or a browser, plus a stats dashboard.
For Windows and Star Citizen Alpha 5.0 or later. Free.

## [⬇ Download SC Flight Deck](https://github.com/Stephbysteph16/sc-flight-deck-releases/raw/main/SC-Flight-Deck.zip)

![Flight view](images/widget-flight.png)

## Install
1. Download the zip and unzip it somewhere permanent, for example `C:\SCFlightDeck`.
2. Double-click **`Install.bat`**. It turns on telemetry in the game, opens the app and offers to add the iCUE widget.
   The app isn't signed, so if Windows warns you, click "More info", then "Run anyway".
3. In game, set a passphrase under Options → Comms, FOIP, VR & Head Tracking → Game Telemetry Passphrase. Enter the same
   one in the app under Settings.

## Updates
The app's Control page shows when a new version is out. Press **Update** to get it. Major versions (like 2.0) download by
themselves. Either way, the new version starts the next time you open the app, and your settings and stats are kept.

**Coming from 1.0.0 or 1.0.1?** Quit the app, download the zip above and unzip it over your current folder once. After that,
you can update from the app.

## Screenshots
Made-up demo data.

![On foot](images/widget-on-foot.png)
![Stats](images/stats.png)

## What it does with your data
It reads the game's local telemetry and `Game.log`, and keeps your stats on your PC. Nothing is uploaded. It only goes online
to check this page for updates and download them. It never controls the game. `Install.bat` adds three lines to the game's
`user.cfg` (after backing it up) and sets the Windows variable `GRPC_CLIENT_SERVER_ENABLED`.

**Limits:** the game sends one overall ship health number, shown as "Hull armor", and no ammo or target info. A game update may
break some values until Flight Deck is updated.

**Questions or problems:** open an issue on this page.

## License
SC Flight Deck is released under the [MIT License](LICENSE). That doesn't cover other people's work: the Star Citizen telemetry
schema in `proto` stays under RSI's own terms (`proto/LICENSE-RSI.txt`), which only allow free, non-commercial Star Citizen
projects.

This is an unofficial fan project, not endorsed or supported by RSI or Cloud Imperium Games.

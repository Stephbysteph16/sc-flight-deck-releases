# SC Flight Deck

Live Star Citizen telemetry on a CORSAIR XENEON EDGE, any spare monitor or a browser, plus a stats dashboard.
For Windows and Star Citizen Alpha 5.0 or later. Free.

## [⬇ Download SC Flight Deck](https://github.com/Stephbysteph16/sc-flight-deck-releases/releases/latest/download/SC-Flight-Deck.zip)

![Flight view](images/widget-flight.png)

## Install
1. Download the zip and unzip it somewhere permanent, for example `C:\SCFlightDeck`.
2. Double-click **`Install.bat`**. It turns on telemetry in the game, opens the app and offers to add the iCUE widget.
   The app isn't signed, so if Windows warns you, click "More info", then "Run anyway".
3. In game, set a passphrase under Options → Comms, FOIP, VR & Head Tracking → Game Telemetry Passphrase. Enter the same
   one in the app under Settings.

## Updates
Flight Deck updates itself. It downloads a new version in the background and uses it the next time you open the app. Your
settings and stats are kept. You can turn this off in the app's Settings.

**Coming from 1.0.0 or 1.0.1?** Quit the app, download the zip above and unzip it over your current folder once. After that,
updates are automatic.

## Screenshots
Made-up demo data.

![On foot](images/widget-on-foot.png)
![Stats](images/stats.png)

## What it does with your data
It reads the game's local telemetry and `Game.log`, and keeps your stats on your PC. Nothing is uploaded. It only goes online
to check this page for updates and download them. It never controls the game. `Install.bat` adds three lines to the game's
`user.cfg` (after backing it up) and sets the Windows variable `GRPC_CLIENT_SERVER_ENABLED`.

**Limits:** the game sends one overall ship health number, shown as "Ship health", and no ammo or target info. A game update may
break some values until Flight Deck is updated.

**Questions or problems:** open an issue on this page.

## License
All rights reserved, free for personal use. Please share the link to this page, not the files. See [LICENSE](LICENSE).
Versions 1.2.2 to 1.7.0 were published under the MIT License and stay under it. The Star Citizen telemetry schema in `proto` is
under RSI's own terms, included in the download.

This is an unofficial fan project, not endorsed or supported by RSI or Cloud Imperium Games.

## Hunt KDA Overlay

A stats board for Hunt: Showdown 1896 that updates as you play. Add it to OBS as a Browser Source and your kills, deaths, assists, KDA, matches and win rate stay current on screen all stream, with no typing between matches.

## Features

- Animated numbers: each change burns out the old value and sears in the new one. Kills get a hotter flash.
- Automatic match tracking: watches Hunt's Game.log to count each match. Extracting counts as a win and dying counts as a loss.
- Automatic deaths: count every down (including ones you were revived from), only matches where you died, or turn it off and count deaths by hand.
- Stamps: a green EXTRACTED or black DEAD stamp slams onto the board when a match ends.
- Lifetime comparison: enter your lifetime kills, deaths and assists. The board shows how tonight's games move your lifetime KDA, with a green arrow when it goes up and a red arrow when it goes down.
- Touch Portal support: simple HTTP GET links for adding or removing kills, deaths and assists, undo, manual extract or died, and starting a new session.
- Control panel: backup buttons, lifetime settings, stamp previews and live status at /control.
- Saved between restarts: the session lives in state.json, so restarting OBS or the server keeps tonight's numbers.

## Requirements
- Windows with Hunt: Showdown 1896 installed through Steam
- Node.js 18 or newer. There are no npm packages to install.
- OBS Studio
- Touch Portal (optional)

## Quick start
- Double-click start.bat.
- In OBS, add a Browser Source with URL http://localhost:7777/, size 533 × 920.
- Open http://localhost:7777/control to enter your lifetime stats.
- Optionally, point Touch Portal buttons at the /api/... links listed in the README.

Everything runs on your own PC. Nothing connects to Hunt's servers or changes game files; the overlay only reads the log file the game already writes.


## OBS
Add a **Browser Source**:
- URL: `http://localhost:7777/`
- Width `533`, Height `920`. Any size with the same shape works, because the board scales to fit.
- Tick **Refresh browser when scene becomes active**.

## Touch Portal
For each button, add the action **HTTP GET** and use the URL below:

| Button     | URL |
|------------|-----|
| Kill +1    | `http://localhost:7777/api/kill` |
| Kill −1    | `http://localhost:7777/api/kill?n=-1` |
| Death +1   | `http://localhost:7777/api/death` |
| Death −1   | `http://localhost:7777/api/death?n=-1` |
| Assist +1  | `http://localhost:7777/api/assist` |
| Assist −1  | `http://localhost:7777/api/assist?n=-1` |
| Undo       | `http://localhost:7777/api/undo` |
| Extracted (manual) | `http://localhost:7777/api/extract` |
| Died (manual)      | `http://localhost:7777/api/died` |
| New session        | `http://localhost:7777/api/reset` |

If Touch Portal runs on your phone or tablet rather than this PC, it needs to reach the PC over your network.

## What's automatic
- **Matches and extracts** come from `Game.log`. A match that ends with the game sending you out (`MissionRequested`) counts as an extract. If you died and clicked Leave Mission (`UserRequested`), it counts as a death. This rule matched all 3,755 matches in your log history.
- **Deaths**: Automatically tracked as "downs" 
- The stamp **EXTRACTED** (green) or **DEAD** (red) hits the board when each match ends.
- Stats are saved in `state.json`, so restarting OBS or the server keeps tonight's numbers. Use **New session** to start from zero.

## Settings (`config.json`)
- `lifetime`: your lifetime kills, deaths and assists from before this session. Set them in the control panel. "vs lifetime" shows how tonight's numbers move your lifetime KDA, to 3 decimals.
- `kdaFormula`: `"hunt"` = (kills + assists) ÷ deaths, Hunt's own formula. `"kd"` = kills ÷ deaths.
- `deathTracking`: `"match"` (default) adds 1 death automatically when a match ends with you dead. `"downs"` counts every downed screen, including downs you were revived from. `"manual"` turns automatic deaths off. Don't also press a Touch Portal Death button for a death that's counted automatically, or it counts twice.
- `gameLog`: the path to Hunt's `Game.log`, if you ever move the game. It's typically `"Steam\steamapps\common\Hunt Showdown 1896\USER\Game.log"` and will auto-detect that through start.bat but if it's not in that folder on C: drive. You'll have to manually adjust that file location in config.

Restart `start.bat` after editing `config.json`.

## Hunt KDA Overlay

A stats board for Hunt: Showdown 1896 that updates as you play. Add it to OBS as a Browser Source and your kills, deaths, assists, KDA, matches and win rate stay current on screen all stream, with no typing between matches.

## Features

- Animated numbers: each change burns out the old value and sears in the new one. Kills get a hotter flash.
- Automatic match tracking: Matches conclude by extracting count as wins and dying counts as a loss.
- Automatic deaths: count every down (including ones you were revived from), only matches where you died, or turn it off and count deaths by hand.
- Stamps: a green EXTRACTED or black DEAD stamp slams onto the board when a match ends.
- Lifetime comparison: enter your lifetime kills, deaths and assists. The board shows how tonight's games move your lifetime KDA, with a green arrow when it goes up and a red arrow when it goes down.
- Win streak: green **W5** for extracts in a row, red **L3** for deaths in a row. 🔥 appears at 3 wins and becomes a big, flickering flame with a heat glow at 5+. 💩 appears at 3 losses. When a 3+ win streak ends, the flame fizzles into smoke. A **★ BEST** tag shows when a 3+ streak matches or beats tonight's best.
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

**Horizontal board** (for example, a matchmaking scene): add another Browser Source with URL `http://localhost:7777/horizontal`, Width `874`, Height `439`. It shows the same numbers, streak, arrow and stamps as the tall board, so you can use either or both.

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
- **Matches and extracts** come from `Game.log`. A match that ends with the game sending you out (`MissionRequested`) counts as an extract. If you died and clicked Leave Mission (`UserRequested`), it counts as a death.
- **Deaths**: tracked as "downs" (see `deathTracking`). Hunt writes an entry to `Game.log` with every real down, and each one counts, including being downed again after a revive. A death screen that comes back without log (your teammate died while you spectated, or you pressed Stop Spectating) isn't counted. This needs the Hunt 2.10 update (December 2026) or later; on older versions every death screen counts.
- **Kills and assists** come from your Touch Portal buttons during the match. When you open Hunt's **Last Mission Statistics** page afterwards, the server reads **Your Kills** and **Kill Assists** off the screen using Windows' built-in text recognition, through `last-mission-read.ps1`. If they differ from what was pressed that match, it adds or subtracts the difference. The screen grab is never saved. The console shows two lines each time: the numbers it read, then either `Match - no adjustments needed` or `Mismatch - ...` with what changed. Opening the page again for the same match changes nothing more, and Undo reverses a correction. It needs Hunt in **borderless or windowed** mode on your main monitor; stretched resolutions work. If the page closes before the numbers can be read, nothing changes. It only corrects a match the server saw from the start.
- The stamp **EXTRACTED** (green) or **DEAD** hits the board when each match ends.
- The **streak** updates with every match result, from the game log or the manual Extracted / Died buttons. Undo puts it back too.
- Stats are saved in `state.json`, so restarting OBS or the server keeps tonight's numbers. Use **New session** to start from zero, which also resets the streak and tonight's best.
- To correct the streak by hand: `http://localhost:7777/api/set?streak=4` (wins in a row) or `?streak=-2` (losses in a row).

## Settings (`config.json`)
- `lifetime`: your lifetime kills, deaths and assists from before this session. Set them in the control panel. The arrow line shows how tonight's numbers move your lifetime KDA, to 4 decimals.
- `kdaFormula`: `"hunt"` = (kills + assists) ÷ deaths, Hunt's own formula. `"kd"` = kills ÷ deaths.
- `deathTracking`: `"match"` (default) adds 1 death automatically when a match ends with you dead. `"downs"` counts every downed screen, including downs you were revived from, but not the death screen reopening after you spectated a teammate. `"manual"` turns automatic deaths off. Don't also press a Touch Portal Death button for a death that's counted automatically, or it counts twice.
- `lastMissionCheck`: `true` (default) reads Hunt's **Last Mission Statistics** page when you open it and corrects that match's kills and assists. `false` turns it off.
- `gameLog`: the path to Hunt's `Game.log`, if you ever move the game. It's typically `"Steam\steamapps\common\Hunt Showdown 1896\USER\Game.log"` and will auto-detect that through start.bat but if it's not in that folder on C: drive. You'll have to manually adjust that file location in config.

Restart `start.bat` after editing `config.json`.

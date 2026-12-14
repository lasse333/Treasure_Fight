# Treasure_Fight
2 Player versus game

This Project may not be used on your webside with out asking first
plus your are welcome to submit textures that fits with the background, players and the title

## Controls

| Action | Player 1 (blue) | Player 2 (red) | Controller |
| --- | --- | --- | --- |
| Move | A / D | ← / → | Stick or D-pad |
| Jump | W | ↑ | Button 1 (A) |
| Boost (in the air) | – | – | Button 2 (B) |
| Ground pound | S | ↓ | Stick down |
| Pause | Esc | Esc | Start |

Menus: arrow keys + Enter/Space, or stick + button 1. Connected controllers are assigned to players in
the order the browser reports them; missing players fall back to the keyboard.

## BEAM arcade cabinet

The game runs in [BEAM](https://github.com/Mercantec-GHC/BEAM). BEAM finds any folder in
`src/BEAM.Web/wwwroot/games/` that contains an `index.html`, so install it by copying the game files
(from this folder, adjust the BEAM path):

```powershell
$dest = "..\BEAM\src\BEAM.Web\wwwroot\games\treasure-fight"
New-Item -ItemType Directory -Force $dest | Out-Null
Copy-Item index.html, Script.js, *.png, *.wav, *.mp3, fonts $dest -Recurse -Force
```

Rebuild/redeploy BEAM, then open `/GameSlider?game=treasure-fight`. It appears in Homemade and Arcade
with the default cover; add an entry to `src/BEAM.Web/Data/demo-games.json` for a custom cover.

When BEAM launches it (`index.html?arcade=1`), the game goes straight to the main menu, does not request
fullscreen or pause on focus loss, and **Exit** returns to the BEAM selector (same as the cabinet's F8
button). The cabinet sticks are read as generic gamepads: X/Y axis to move, button 1 jump, button 2
boost and button 7 start/pause (change `GENERIC_START_BUTTON` in `Script.js` if the wiring differs).
Browsers may block music until the page has received a key press or click.

The bundled Press Start 2P font (`fonts/`) is licensed under the SIL Open Font License, see
`fonts/OFL.txt`.

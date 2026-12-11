# Clawparty

Clawparty is a browser party game: four small characters play six arcade minigames in a row. It is plain JavaScript on the browser's 2D canvas, with touch controls and a keyboard fallback.


## Layout

- `index.html`: The page: menus, the HUD and the canvas.
- `src/main.js`: The entry point.
- `src/scenes/ClawpartyScene.js`: The game: rounds, minigames, CPU players and drawing.
- `src/lib/`: The frame loop and game clock (`loop.js`), canvas shapes and text (`draw.js`), and number helpers (`math.js`).
- `src/ui/controls.js`: The joystick, the action button and the keyboard.
- `src/game/types.js`: Shared JSDoc types.
- `src/styles.css`: The styles.
- `assets/sprites/`: The pixel-art sprites and backgrounds.


## Status

| Check                                           | Result |
|-------------------------------------------------|--------|
| `node --check` on every file in `src/`         | Y      |
| `python3 -m http.server` serves `index.html` and `src/main.js` (HTTP 200) | Y |
| Playing a round in a browser                    | N      |

N: not run.


## Run

There is nothing to install or build. The game is made of ES modules, so serve the folder over HTTP. Opening `index.html` from disk does not load them.

```sh
python3 -m http.server 8000 --bind 127.0.0.1
```

Open http://127.0.0.1:8000 in a browser. For a phone on the same network, bind the server to the computer's own network address and open that address on the phone.


## Controls

- Touch: the on-screen joystick and action button.
- Keyboard: `WASD` or the arrow keys to move; `Space` or `Enter` to act.


## Game

- Four contestants, Invado, Shrimpy, Pip and Lobstar. One human player and three CPU players.
- Six minigames per party: Pearl Panic, Goal Rush, Beret Trace, Bone Nap, Critter Count and Tile Tide.
- The main menu can start one minigame for practice.
- Round results, crowns and final standings.
- The party's progress is saved in the browser's `localStorage`, so an interrupted party can be restored.


## Build

No packages, no bundler and no build step. The JavaScript has JSDoc types; an editor with TypeScript support checks them.


## Assets

The sprites and backgrounds under `assets/sprites/` are made for this project. The README banner, `docs/clawparty-banner.png`, was made for the open-source version.


## Credits

The project started from the Vibe Jam Starter Pack (VibeGameDev template). The starter files and sample projects were removed.


## License

MIT, see [LICENSE](LICENSE).

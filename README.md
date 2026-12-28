# Scrapyard 3D

Scrapyard 3D is a first-person desktop shooter. Play a gun-game match against
bots across four maps, or explore the maps without a match.

## Run from source

1. Install Node.js 20 or newer.
2. Run `npm ci`.
3. Run `npm start` to launch the game.

## Build the Windows app

Run `npm run dist:win`. The portable x64 `.exe` will be written to `release/`.
The app bundles its game files and Three.js locally.

Prebuilt Windows downloads are available on the
[Releases page](https://github.com/nahombekele28-maker/scrapyard-3d/releases).

## Controls

- **WASD** move, **Shift** sprint, **Space** jump, **C** crouch
- **Mouse** look, **left-click** fire, **right-click** aim
- **R** reload, **V** knife, **F** inspect weapon, **Tab** scoreboard
- **P** pause and release the mouse; press **P** again to resume

The bundled Three.js runtime is distributed under the MIT license; its license
notice is included in `three.min.js`.

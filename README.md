# Sierra Rally

A 3D open-world rally game that runs in the browser: drift through 10 levels, run over (and shoot) zombies, fight bosses, earn cash and spend it in the garage. Built with [three.js](https://threejs.org/) in a single HTML file.

## Play

Open `index.html` in a modern browser (Chrome, Edge, Firefox or Safari). It needs an internet connection the first time, because three.js and the fonts load from a CDN.

To put it online for free, turn on **GitHub Pages** for this repository (Settings → Pages → Deploy from branch → `main` / root). The game will then be live at `https://<your-username>.github.io/<repo-name>/`.

## Controls

| Key | Action |
|---|---|
| W / ↑ | Throttle |
| S / ↓ | Brake, then reverse |
| A D / ← → | Steer |
| Space | Handbrake (flick it to drift) |
| Shift | Nitro |
| F / left mouse | Fire the roof turret (auto-aims at zombies) |
| G | Fire a homing rocket (buy the Rocket launcher first) |
| R | Reset to the last gate |
| C | Switch camera |
| B | Music on/off |
| M | All sound on/off |
| Esc / P | Pause |

On phones and tablets, on-screen buttons appear for steering, gas, brake, handbrake, nitro, turret and rockets.

## What's in it

- **10 levels**: Desert Sierra, Pine Valley, Neon City, Mountain Pass, Frostbite Ridge, Bayou Swamp, Sunset Beach, Ember Volcano, Midnight City (with a police chase) and Haunted Hollow, which has a surprise on lap 2.
- **Zombies**: every level has its own zombie look, plus fast runners, armoured brutes and one giant monster.
- **Boss fights**: each level has a boss on lap 2, and the finish stays locked until you beat it.
- **Level extras**: ramps, boost pads, explosive barrels, stunt rings, zombie hordes and kill combos.
- **Garage**: 12 cars, 12 upgrades (engine, tyres, turret, rockets, shield and more), paints, patterns, rims and underglow.
- **Music**: a different procedurally generated soundtrack for each level, menu music, and the option to play your own song file.
- **Lobby**: a world boss every 10 minutes, with 5 different bosses, a locked arena, car health and a $20,000 prize shared by damage dealt.

Progress (cash, cars, upgrades, unlocked levels) is saved in your browser's local storage.

## Multiplayer

Online multiplayer (live cars, the lobby world boss shared between players, friends, groups and join settings) uses the live room feature of Claude artifacts. It only works when the game is opened as a Claude artifact on claude.ai. When you run it from this repository or GitHub Pages, the game works fully in single-player and the multiplayer screen says it isn't connected.

## Files

- `index.html`: the whole game (HTML, CSS and JavaScript in one file).

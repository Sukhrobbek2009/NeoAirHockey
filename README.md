# Neon Air Hockey

A 3D air hockey game you play against the computer, set in a dark arcade at night with pink and cyan neon.
It is a single `index.html` file: no install, no build step, no images or sound files.

**Play it:** `https://YOUR-USERNAME.github.io/neon-air-hockey/` *(replace after publishing, see below)*

## How to play

You are the **pink** paddle at the near end. The computer is **cyan** at the far end.
Hit the puck into the cyan goal. First to **7** wins.

| Action | Mouse / touch | Keyboard |
|---|---|---|
| Move your paddle | Move the mouse, or drag a finger | Arrow keys or `W` `A` `S` `D` |
| Pick a game mode | MODE button (top left) | `N` (then arrows/`Tab`, `Enter`; `Esc` closes) |
| Sound on / off | Speaker button (bottom left) | `M` |
| Change difficulty | EASY / NORMAL / HARD buttons | `Tab` to a button, then `Enter` |
| Rematch after a win | REMATCH button | `Enter` or `Space` (it is focused for you) |

Your paddle stays on your half of the table. Changing difficulty starts a new match.
Click or tap once on the page to switch the sound on (browsers require this).

## Game modes

Pick one with the MODE button. Each mode changes the look, the arena, the sounds and how the puck behaves. Your choice is remembered.

| Mode | Look | Physics |
|---|---|---|
| Neon Arcade | Dark arcade, glowing rails, 9 machines | Balanced |
| Arctic Ice | Frozen lake, crystals, pines, snowfall | Very slippery, long glides |
| Ancient Temple | Sandstone, pillars, flaming braziers | Grippy, softer walls |
| Wasteland | Wrecks, tyres, burning barrels, dust | Heavy and rough, small random kicks |
| Deep Space | Station deck, planet, asteroids, stars | Almost no friction, super-bouncy walls |
| Volcano | Lava pools, obsidian, embers | Bouncy paddles, fast and hot |

Physics now runs in fixed 1/480 s steps, and the puck spins when it scrapes a wall or paddle (spin changes the next bounce).

## Features

- 3D table with glowing rails, two goals and a glossy surface (Three.js)
- Puck physics run in small steps, so the puck never passes through a wall or paddle
- Computer opponent that defends and attacks, with Easy, Normal and Hard speeds
- Serves, score bar, goal banner, first to 7 and a win screen with rematch
- Neon bloom, a puck trail, sparks, screen shake, and sound effects made live in the browser
- Nine animated arcade machines around the table
- Works on desktop and phones (the camera adjusts to the screen shape)
- Remembers your difficulty and sound choice between visits

## Run it on your computer

1. Download or clone this folder.
2. Double-click `index.html`.

It needs an **internet connection**, because it loads Three.js and the fonts from the web.
If double-clicking does not work in your browser, run a tiny local server instead:

```bash
cd NeoAirHockey
python3 -m http.server 8000
# then open http://localhost:8000
```

## Tweak it

All the numbers are in `index.html`. Search for the name:

| Name | What it changes |
|---|---|
| `WIN_SCORE` | Points needed to win (default 7) |
| `LEVELS` | Computer speed, reaction time and accuracy for each difficulty |
| `THEMES` (`phys` inside each) | Per-mode friction, bounce, grip, speed limit |
| `UnrealBloomPass(` | Glow strength (first number) |
| `COLORS` | The palette |

## Built with

- [Three.js](https://threejs.org/) r160, loaded from the jsDelivr CDN (MIT license)
- Google Fonts: Orbitron and Rajdhani (SIL Open Font License)
- Web Audio API for all sounds

## Browser support

Any recent Chrome, Edge, Firefox or Safari (Safari 16.4 or newer) with WebGL.
If the game cannot start, it shows a message after 8 seconds explaining what to check.

## Known limits

- Your score is not saved on refresh (difficulty and sound are).
- Needs internet to load Three.js and the fonts.
- Heavy glow effects can be slow on very old phones.

## Project layout

```
NeoAirHockey/
  index.html   the whole game
  README.md    this file
  DEMO_SCRIPT.md  a 3-minute demo script
```

# 偷偷挤奶 (side-project-game)

A first-person stealth comedy game that runs in the browser. You and your partner go through one day in six public places. Your job is to fill a bottle without any bystander noticing.

Adult-themed humour, 18+. The game opens with an age gate. Both characters are consenting adults, and everything is drawn in a cartoon style.

The game is a single HTML file with no build step, no dependencies and no asset files. All art is drawn in code and all sound is synthesized.

![Street corner bus stop](shots/v2-real-01-street-park.png)

| Library | Mall | Level clear |
|---|---|---|
| ![Library](shots/v2-real-03-library.png) | ![Mall](shots/v2-real-04-mall.png) | ![Galaxy](shots/v2-real-14-galaxy-final.png) |

## Play

Open `index.html` in a desktop browser. Chrome is the one it has been checked in.

```bash
open index.html
```

The interface is in Chinese.

## Controls

| Action | Keyboard and mouse | Touch |
|---|---|---|
| Walk | `W` `A` `S` `D` | Tap the ground |
| Look | Mouse, or `←` `→` / `Q` `E` | Drag |
| Squeeze | Left click or `C` | Tap the chest |
| Jump over low obstacles | `Space` | 跳 button |
| Act innocent (lower your hands) | Hold `Shift` | Hold 装 |
| Second technique (unlocks at level 3) | Right click or `F` | Hold 吸 |
| Restart / mute / tuning panel | `R` / `M` / `T` | |
| Release the mouse | `Esc` | |

## How it works

- **Greed loop.** Alternate left and right to raise a multiplier up to ×4. Milk stays in your hands until you stop for about a second, and only then goes into the bottle. If someone sees you while your hands are moving, what you are holding spills.
- **Act innocent.** When a bystander catches you mid-squeeze, time slows for under a second. Press `Shift` inside that window for a perfect cover, which banks what you hold with a 25% bonus.
- **Sight and sound.** Every bystander's field of view is drawn on the floor (yellow is looking, red has seen you). Noise has a red line; cross it and people come to check.
- **Your partner keeps watch.** He whispers which side someone is coming from and glances that way.
- **Level events.** A phone rings, a book drops, the bus brakes hard, the PA comes on, a barbell hits the floor. For a few seconds everyone looks there and the noise is masked.
- **Progress.** Up to three stars per level raise your player level, which unlocks characters, wardrobe rows and the next level. There are 10 partner characters, 6 body builds, 12 caught-endings to collect and a daily challenge.

## The six levels

| Time | Level | What is special |
|---|---|---|
| 07:40 | 公交车站 (bus stop) | A street corner with a small park; the queue only watches the bus when it pulls in |
| 08:05 | 公交车上 (on the bus) | You sit in the back row; riders turn round, the driver checks the mirror, a stop every 16 seconds |
| 10:30 | 图书馆 (library) | Very quiet, so the noise limit is low; a hall full of students at desks |
| 15:20 | 商场 (mall) | An atrium with a fountain, café tables, shoppers, a guard and a sweeping camera |
| 18:45 | 健身房 (gym) | Loud, so noise is safe; eyes everywhere |
| 22:10 | 地铁 (subway) | Noisy while moving, silent at each stop |

## Repository layout

| Path | What it is |
|---|---|
| `index.html` | The game, version 2 (in progress). About 5,000 lines of HTML, CSS and JavaScript in one file |
| `v1/` | Version 1, frozen: the game, a one-page showcase and its screenshots |
| `shots/` | Screenshots. `v2-real-*` are the most recent |

## Inside `index.html`

- **Rendering.** Three stacked canvases: a 2D backdrop (sky), a hand-written WebGL scene (toon lighting, height-map shadows, props built from small boxes, people as billboards) and a 2D overlay (hands, targets, HUD, effects). If WebGL is unavailable it falls back to a Canvas raycaster.
- **Maps.** Each level is a character grid in `LEVELS`. Props smaller than a cell have their own collision footprint (`FOOT`), and anything in `LOWH` does not block sight; under 0.6 high it can be jumped.
- **People.** Bystanders are generated from a seed (`castLook`) and drawn with an 8-frame walk cycle. The partner is drawn from per-build proportions (`BUILDS`) with 15 expressions and an 8-frame walk.
- **Sound.** The `Amb` module synthesizes one ambience per level, footsteps by floor material and positional one-shots with Web Audio.

### Debug hooks

The game exposes `window.__game` in the browser console.

```js
__game.debug.paused = true          // freeze the simulation
__game.debug.flat = true            // use the fallback raycaster
__game.debug.sheet = 'builds'       // design sheets: builds, faces, looks, looks2, cast, crowd, crowd2, walk, seats, pwalk
__game.debug.sheet = null           // back to the game
__game.save.unlockAll = true        // open every level and wardrobe row
__game.setLevel(2); __game.start(false)
__game.startEvent('phone')          // trigger a level event
```

## Status

Version 2 is a work in progress.

- Scripted runs clear all six levels without errors.
- Not yet checked by a person: how the audio sounds, difficulty of the larger levels, and play on a phone.
- Not built: recorded voice, online leaderboard, a portrait layout.

## License

No license is granted. This is a private personal project, all rights reserved.

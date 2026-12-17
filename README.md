# Milk Run

**Fill the bottle. Don’t get caught.** A first-person stealth comedy that plays offline in a single HTML file.

Pick a topless partner and use the two rings on his chest to fill the bottle. Watch the people around you. A commuter reaching for a rail or a reader lowering a book can give you just enough time to hide.

**Adults only (18+).** The game features consenting adults and suggestive humor.

[Watch the movement preview](design/motion/character-movement.mp4) · [Compare the concepts and gameplay](design/index.html) · [See the controls](#controls) · [Explore all six stops](#one-day-six-stops)

![Milk Run menu with all six stops and the 80 ml starter bottle](design/preview/menu.png)

## Start playing

1. Open [index.html](index.html) on GitHub and select **Download raw file**. If you already have a local copy, skip this step.
2. Open the downloaded file in a desktop browser. Chrome has been tested. You don’t need a server, an install or an internet connection to play.
3. Pick any stop and press **Play**. Tap **Squeeze** to fill the bottle. When someone turns, tap **Hide** once. Wait for the all clear, then squeeze again.

Returning players can select **Quick play** to try the two short rounds with their existing save.

![The first stop in WebGL with Jian and both rings](design/preview/first-light.png)

## Your first two wins

1. **Fill 80 ml.** Tap Squeeze until the bottle fills. You can’t get caught or spill. Your first win unlocks Ray. Choose **Play with Ray** to try his stronger squeeze on the next stop.
2. **Fill 160 ml.** When you see **Hide now for +25%**, tap Hide to get a bonus on the amount at risk. Miss the cue and you get one automatic save. Win to unlock Boost for regular play.

Both bottles save automatically when full. Retries keep the same goal. After the second win, continue to a full bottle for stars or choose **Quick play** to try to beat your time. Quick times are tracked separately for each location and bottle size.

Every win ends with a dance. Choose **See results** to skip ahead or **Replay dance** to watch it again.

## Controls

**On a trackpad, glide left or right to turn.** You don’t have to press down. Scroll vertically to move, or click open ground to run there.

| Action | Trackpad, mouse or touchscreen | Keyboard |
|---|---|---|
| Move | Click or tap open ground, or scroll vertically | WASD |
| Turn | Glide, scroll horizontally or drag on a touchscreen | Q / E or left / right arrows |
| Squeeze | Choose Squeeze to alternate, or press a ring to pick a side | C |
| Hide until the next squeeze | Choose Hide once | Shift |
| Boost once unlocked | Hold Boost | Hold F |
| Jump | Choose Jump | Space |
| Pause and release the pointer | Choose Pause | Esc |
| Retry or mute | Use the pause menu | R or M |

On desktop, continuous turning lets you look past the edge of the window. You can still click buttons with the in-game arrow. For a regular pointer, choose **Pause → Use free cursor**. The game remembers your preference and switches to a free cursor if capture is unavailable.

## How to finish a full bottle

- **Alternate sides** to build a combo. Lose sight of your partner? Choose **Find partner**.
- **Pause between bursts** for a second to save what you’re holding. Too much noise spills half the amount at risk.
- **Watch for a turn.** A last-second Hide during slow motion gives you a 25% bonus. At 100% suspicion, you’re caught.

![The second bottle’s Hide cue on the bus](design/preview/turn.png)

## One day, six stops

| Time | Location | Goal | Speed star | Watch for |
|---|---|---|---|---|
| 07:40 | Bus Stop | 400 ml | 50 s | The jogger on your left |
| 08:05 | On the Bus | 500 ml | 60 s | Riders turning in their seats |
| 10:30 | Library | 550 ml | 60 s | Low noise tolerance |
| 15:20 | Mall | 600 ml | 60 s | The moving camera |
| 18:45 | Gym | 700 ml | 65 s | Glances between sets |
| 22:10 | Subway | 550 ml | 70 s | Quiet stations and boarding passengers |

All six stops are open from the start. Choose a location on the menu with a click, a tap or keys 1–6. To switch mid-run, use **Pause → Menu**. The table lists full bottles. Earn extra stars for staying below 50% suspicion and finishing within the speed target. You can take as long as you like to finish. Stars unlock partners, wardrobe options and Boost. The daily challenge has its own record and requires player level 3 for Boost.

## Visual directions

The [14-second movement preview](design/motion/character-movement.mp4) opens with a [staged waterfront walk](design/preview/waterfront.png) featuring Jian and Ray, then shows Ray checking his watch on the bus and Jian celebrating a win.

Open [the comparison page](design/index.html) locally with its `art` and `motion` folders. Choose a time, then switch between the menu still and a short, silent clip from the game. The captures use staged camera positions and timing to show specific animations. **Play this stop** opens the corresponding location in the game menu.

| Direction | What to watch | In-game clips |
|---|---|---|
| First Light | Low sun on the waterfront, Jian’s sidestep after a win, Ray glancing left and checking his watch | [Bus Stop](design/motion/first-light.mp4) · [On the Bus](design/motion/on-the-bus.mp4) |
| Quiet Hours | A reader lowers a book and a shopper walks past a row of windows | [Library](design/motion/quiet-hours.mp4) · [Mall](design/motion/mall.mp4) |
| Last Train | A lifter turns between sets and a passenger looks up from a phone in the dark glass | [Gym](design/motion/gym.mp4) · [Subway](design/motion/last-train.mp4) |

## Saves

Progress stays in the browser. The English release retains the original V2 level keys for stars and best times. The last three goals have changed, so earlier records reflect different target amounts.

<details>
<summary>Developer notes and playtest checklist</summary>

### Local testing

Append `?dev` to the page URL for tuning and run logs. Up to 300 recent attempts stay in local storage. The exported log includes time to first squeeze, deposit and unassisted hide, plus the next action when recorded. Interrupted attempts are excluded from the win-rate table. Times are in game seconds.

### Repository layout

| Path | What it is |
|---|---|
| `index.html` | The offline game, including all six menu stills and the character textures |
| `v1/` | Archived first version, showcase and screenshots |
| `design/` | Visual directions, [image prompts](design/PROMPTS.md), source JPEGs, [painted faces](design/cast/faces.jpg), [figure studies](design/cast/figures.jpg) and [bystander portraits](design/cast/portraits.jpg), gameplay captures and current screenshots |
| `shots/` | Screenshots and previews from earlier versions |

### Inside `index.html`

- **Rendering.** The WebGL scene shares a camera and depth buffer across the city, furniture and articulated cast. Lighting changes by location, with low sunlight outdoors and reflections in the subway windows. The sky and first-person gloves, targets and HUD use separate 2D canvases. Browsers without WebGL use a Canvas raycaster with illustrated characters.
- **Maps.** Each level is a character grid in `LEVELS`. Props smaller than a cell have their own collision footprint (`FOOT`), and anything in `LOWH` does not block sight. Players can jump over props under 0.6 units high.
- **People.** The game builds indexed meshes for the partners (`partnerRig`) and seeded bystanders (`crowdRig`). The hips and shoulders turn in opposite directions as the feet roll from heel to toe. When you hide, your partner checks his watch. The painted face and body textures follow the geometry, with a separate portrait atlas for bystanders. The two rings and the hand controls follow points on the moving chest. The illustrated design sheets and walk cycles are available for the Canvas fallback.
- **Sound.** The `Amb` module synthesizes one ambience per level, footsteps by floor material and positional one-shots with Web Audio.

### Debug hooks

The game exposes `window.__game` in the browser console.

```js
__game.debug.paused = true          // freeze the simulation
__game.debug.flat = true            // use the fallback raycaster
__game.debug.sheet = 'builds'       // design sheets: builds, faces, looks, looks2, cast, crowd, crowd2, walk, seats, pwalk
__game.debug.sheet = null           // back to the game
__game.save.unlockAll = true        // unlock partners, wardrobe and boost for testing
__game.setLevel(2); __game.start(false)
__game.startEvent('phone')          // trigger a level event
```

### Playtest checklist

1. In a fresh browser profile, finish 80 ml with just Squeeze. Replay the dance, skip to results and check that the reward only counts once.
2. Choose Play with Ray. Hide on the bus when prompted, then fill 160 ml. Check that Boost is available in the full game and that quick wins earned no stars. Replay the second bottle and ignore the first warning to test the automatic save.
3. Run during a warning. Try both rings, then glide the cursor sideways without pressing to look away and use Find partner.
4. Turn more than a full circle, reverse direction and check the camera still responds. Press Esc to release the pointer. Test free cursor mode, then switch back and check that progress persists after reloading.

</details>

## License

All rights reserved. No open-source license has been granted.

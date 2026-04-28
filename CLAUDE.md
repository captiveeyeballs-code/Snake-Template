# Snake Game Template — Project Handoff

## What this is
A personalised two-player HTML5 Canvas snake game template.
Based on Margit Mushroom Adventures. All personalisation lives in one config block.
No build tools, no dependencies — single file per version.

## How to personalise a new game

### 1. Duplicate this folder
Copy the entire `Snake-Template` folder and rename it (e.g. `Bob-and-Sarah-Snake`).

### 2. Add photos to the `img/` folder
- `player1.jpg` — cropped face portrait of Player 1 (square works best)
- `player2.jpg` — cropped face portrait of Player 2
- `background.jpg` — a photo to use as the game map background

### 3. Edit the CFG block
Open `mobile.html` and `desktop.html`. Near the top of the `<script>` section you'll find:

```
// ╔══════════════════════════════════════════════════════╗
// ║           PERSONALISATION — edit this section        ║
// ╚══════════════════════════════════════════════════════╝
const CFG = { ... }
```

Fill in:
- `gameTitle` — name of this version of the game
- `gameEmoji` — emoji shown next to the title
- `player1Name` / `player2Name` — the two players' names
- `player1Image` / `player2Image` — filenames of the portrait photos
- `backgroundImage` — filename of the background photo
- `player1ColorBody` / `player1ColorGlow` — snake colour for player 1
- `player2ColorBody` / `player2ColorGlow` — snake colour for player 2
- `introText` — the welcome paragraph on the menu screen
- `ritaAlertText` — text shown when Rita appears
- `chipyAlertText` — text shown when Chipy appears

### 4. Deploy
Push to GitHub and deploy via Netlify CLI:
```bash
netlify deploy --dir=. --prod
```
(Token is stored in `~/.zshrc` — no pasting needed)

## Files
| File | Notes |
|---|---|
| `index.html` | Routes mobile vs desktop automatically — don't touch |
| `mobile.html` | Mobile version — edit CFG block at top of script |
| `desktop.html` | Desktop version — edit CFG block at top of script |
| `img/` | Drop player photos and background here |

## Characters (built in — not configurable without code changes)
| Character | Role |
|---|---|
| Rita | Hazard — crosses screen, drops 💩 poops |
| Chipy | Helper — crosses screen, drops 🎂 cakes |
| Mushrooms 🍄 | Eat to score and grow |

## Game rules
- Eating a mushroom: +1 score, +1 body segment
- Hitting a 💩 poop: -1 score (min 0) + shrink by 1 segment (if length 1, die)
- Eating a 🎂 cake: halves body length, keeps score
- Hitting Rita directly: die
- Hitting a wall, yourself, or the other snake: die
- Winner = last snake standing

## Source project
Original game: `github.com/captiveeyeballs-code/Margit-Mushrooms`
All engine improvements should be ported from there.

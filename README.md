# Arrow Tap Puzzle

A **tap-away arrow extraction puzzle** (like *Arrows – Puzzle Escape*, *Arrows GO!*, *Arrow Puzzle*).  
**Not** a maze, path-following, or corridor game.

## Gameplay

- The board is a grid of arrows (↑ ↓ ← →).
- Tap an arrow to try to remove it.
- It exits only if **nothing blocks its path** to the board edge in its pointing direction.
- Remove all arrows to complete the level (`remainingArrows === 0`).

## Tech stack

- React 19 · Vite · Phaser 3 · Zustand · Tailwind CSS · Capacitor

## Project structure

```
src/
  game/
    scenes/GameScene.js
    systems/     BoardManager, ExitPathValidator, CollisionChecker, AnimationSystem
    entities/    Arrow.js
    levels/      levelsData.js (50 levels), levelLoader.js, levelGenerator.js
  store/         gameStore.js
  components/    GameCanvas, HUD, MainMenu, LevelComplete
  utils/
```

## Commands

```bash
npm install
npm run dev      # http://localhost:5173
npm run build
npx cap sync     # after build, for mobile
```

## Level format

```json
{
  "id": 1,
  "rows": 5,
  "cols": 5,
  "arrows": [{ "x": 0, "y": 0, "direction": "right" }],
  "ice": [],
  "teleports": [{ "x": 2, "y": 2, "targetX": 4, "targetY": 2 }],
  "movingBlockers": [{ "x": 3, "y": 2, "path": [{ "x": 3, "y": 2 }] }]
}
```

## Mechanics by level range

| Levels   | Feature          |
|----------|------------------|
| 1–20     | Basic arrows     |
| 21–30    | Locked + keys    |
| 31–40    | Ice (frozen)     |
| 41–45    | Teleport tiles   |
| 46–50    | Moving blockers  |

## Generate more levels

```js
import { generateLevel, generateLevelPack } from './src/game/levels/levelGenerator.js'

const level = generateLevel({ rows: 6, cols: 6, arrowCount: 5 })
const pack = generateLevelPack(51, 10, {})
```

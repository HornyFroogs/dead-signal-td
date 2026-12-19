# DEAD SIGNAL — Zombie Tower Defense

**The last line of defense begins at nightfall.**

An original retro-inspired zombie tower defense game built entirely with HTML, CSS, and vanilla JavaScript. Defend your base against ten escalating waves of undead enemies using strategically placed towers, upgrades, and careful resource management.

## 🎮 [Play the game](https://hornyfroogs.github.io/dead-signal-td/)

Playable directly in a web browser — no installation, build tools, or external dependencies required.

## Features

- **Retro pixel art:** Procedurally drawn Canvas sprites, dark grasslands, and a winding dirt road.
- **12 × 8 battlefield:** Build towers on empty grass tiles while zombies follow a fixed path.
- **Three tower types:** Pistol Gunner, Sniper, and Fire Trap.
- **Ten waves:** Increasing enemy counts and health, plus a powerful boss in the final wave.
- **Resource management:** Earn coins from defeated zombies and wave bonuses; upgrade or sell towers.
- **Audio and visual effects:** Animated zombies, visible projectiles, pixel particles, fire bursts, and optional retro sound effects.
- **Responsive controls:** Mouse, keyboard, and touch support.
- **Language switcher:** Indonesian and English, with a saved preference and instant switching during gameplay.

## How to play

1. Start with **150 coins** and **20 base lives**.
2. Select a tower from the bottom panel.
3. Click or tap an empty grass tile to build it. Towers cannot be placed on the zombie path.
4. Press **Start Wave** (Mulai Wave in Indonesian) to begin the next attack.
5. Defeat zombies to earn more coins. Select an existing tower to upgrade or sell it.
6. Survive all ten waves to win. Every zombie that reaches the base costs one life.

### Towers

| Tower | Cost | Role | Base damage | Range |
| --- | ---: | --- | ---: | ---: |
| Pistol Gunner | 50 coins | Fast, single-target attacks | 13 | 2.35 tiles |
| Sniper | 110 coins | Long-range, high-damage shots | 80 | 4 tiles |
| Fire Trap | 80 coins | Short-range area damage | 20 | 1.75 tiles |

Towers can be upgraded to level 3. Selling a tower returns 65% of the coins invested, rounded down.

### Enemies

| Enemy | Characteristics |
| --- | --- |
| Regular | Balanced speed and health |
| Runner | High movement speed, low health |
| Tank | Slow movement, high health |
| Boss | Very high health; appears in wave 10 |

### Controls

| Action | Desktop | Mobile |
| --- | --- | --- |
| Select tower | Click a tower card or press `1`, `2`, or `3` | Tap a tower card |
| Build tower | Click an empty grass tile | Tap an empty grass tile |
| Inspect tower | Click an existing tower | Tap an existing tower |
| Upgrade / sell | Click the relevant button | Tap the relevant button |
| Start / pause | Click the button or press Space | Tap the button |
| Cancel selection | Press Esc | Select another tower |

Use the sound button to enable or disable audio. Use the language selector in the header to switch between Indonesian and English at any time. Your preference is saved in the browser.

## Run locally

Clone the repository:

```bash
git clone https://github.com/HornyFroogs/dead-signal-td.git
cd dead-signal-td
```

Open `index.html` in a modern browser. No server, package manager, or additional download is required.

## Tech stack

- HTML5 and CSS3
- Canvas 2D API for pixel art, rendering, and effects
- Vanilla JavaScript with `requestAnimationFrame` and delta-time updates
- Web Audio API for sound effects
- GitHub Pages for hosting

## Customize

The game lives in a single `index.html` file. Adjust the `TOWERS`, `ZOMBIES`, `WAVES`, and `ROUTE` constants near the top of the script to change statistics, difficulty progression, or the map path.

---

**Survive the night. Protect the base.**

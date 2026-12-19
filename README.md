# DEAD SIGNAL 2.0 — Zombie Tower Defense

**Survive the night. Protect the base.**

A retro pixel-art tower defense game featuring seven upgradeable towers, eight zombie types, an animated main menu, two game modes, three difficulty levels, and procedural zombie vocal effects. Written entirely in a single `index.html` file using HTML, CSS, and vanilla JavaScript.

## 🎮 [Play DEAD SIGNAL 2.0](https://hornyfroogs.github.io/dead-signal-td/)

Play directly in your browser. No installation, game engine, external image assets, or build tools are required.

## What's new in 2.0

- **Original 40×40 pixel-art asset pack** — seven tower sprites with idle/attack frames and nine zombie sprites (including Splitling) with two-frame walking animation. Embedded procedural artwork is used throughout the battlefield, menu and tower/enemy icons. [Explore or download the Asset Lab sprite atlas](https://hornyfroogs.github.io/dead-signal-td/asset-lab.html).

- **Animated main menu** — a live pixel-art battlefield preview and game setup.
- **Campaign and Endless modes** — finish ten waves in Campaign or survive indefinitely in Endless. A boss attacks every five Endless waves.
- **Easy, Normal, and Hard** — difficulty changes the starting resources, base lives, enemy health, movement, spawn frequency, and kill rewards.
- **Seven tower types** — Pistol Gunner, Sniper, Fire Trap, Minigun, Frost Tower, Tesla Tower, and Mortar.
- **Four new special zombies** — Armored, Toxic, Regenerator, and Splitter, in addition to Regular, Runner, Tank, and Boss.
- **1×, 2×, and 3× game speed controls** — change speed without restarting your game.
- **Zombie voices** — distinct growls, moans, death sounds, and deep boss roars, synthesized in the browser. No spoken narration.
- **Responsive mobile interface** — compact tower cards, tap controls, build/inspection feedback, and touch-friendly buttons.
- **Language selector** — English or Indonesian, with a preference saved locally.
- **Endless records** — best completed wave stored locally per difficulty.

## How to play

1. Choose **Campaign** or **Endless**, then select a difficulty and start the game.
2. Select a tower card and click or tap a grass tile to build it. The dirt road is reserved for zombies.
3. Start a wave and earn coins by defeating enemies and clearing waves.
4. Select a placed tower to inspect, upgrade, or sell it.
5. Keep your base alive. Each zombie that reaches the base removes one life.
6. In Campaign, survive ten waves to win. In Endless, continue until the base falls and try to beat your personal record.

### Difficulty

| Difficulty | Starting coins | Base lives | Challenge |
| --- | ---: | ---: | --- |
| Easy | 220 | 25 | Weaker and slower enemies, more generous rewards |
| Normal | 190 | 20 | Balanced progression |
| Hard | 160 | 15 | Tougher, faster, denser waves and fewer coins per kill |

### Towers

| Tower | Cost | Base damage | Range | Special role |
| --- | ---: | ---: | ---: | --- |
| Pistol Gunner | 50 | 13 | 2.35 tiles | Reliable single-target attacks |
| Sniper | 110 | 80 | 4 tiles | Long-range, high-damage shots |
| Fire Trap | 80 | 20 | 1.75 tiles | Short-range splash damage |
| Minigun | 145 | 10 | 2.55 tiles | Extremely rapid fire |
| Frost Tower | 100 | 12 | 2.5 tiles | Temporarily slows zombies |
| Tesla Tower | 160 | 40 | 2.95 tiles | Chains lightning across up to three enemies |
| Mortar | 150 | 65 | 4.55 tiles | Wide-area explosive damage |

Upgrade any tower to level 3. Selling a tower returns 65% of its total invested coins, rounded down.

### Zombies

| Enemy | Ability |
| --- | --- |
| Regular | Balanced health and speed |
| Runner | Fast movement with low health |
| Tank | High health and slow movement |
| Armored | Resistant to pistol, sniper, and minigun bullets |
| Toxic | Temporarily disables nearby towers; towers gain a short resistance window |
| Regenerator | Recovers health after a short period without taking damage |
| Splitter | Spawns two smaller, faster splitlings when defeated |
| Boss | Very high health; final Campaign wave and every fifth Endless wave |

## Controls

| Action | Desktop | Mobile |
| --- | --- | --- |
| Select tower | Click a tower or press `1`–`7` | Tap a tower card |
| Build tower | Click a grass tile | Tap a grass tile |
| Inspect tower | Click an existing tower | Tap an existing tower |
| Upgrade / sell | Click relevant button | Tap relevant button |
| Start / pause | Click button or press Space | Tap button |
| Change speed | Click 1×, 2×, or 3× | Tap speed button |
| Change language or audio | Header controls | Header controls |
| Cancel tower selection | Esc | Select another tower |

The audio controls separately toggle retro sound effects and zombie vocal effects. Zombie sounds are generated locally using the Web Audio API, with no external audio recordings or speech synthesis. Ambient moans and death sounds are rate-limited to avoid overwhelming the player, and boss roars have priority. Some browsers require a tap before playing sound.

## Run locally

```bash
git clone https://github.com/HornyFroogs/dead-signal-td.git
cd dead-signal-td
```

Open `index.html` in a modern browser. Everything needed for gameplay is contained in that file.

## Tech stack & customization

- **Canvas 2D** — cached, original code-drawn 40×40 sprites, effects, terrain, and menu animation; a 2× backing canvas preserves detail while keeping gameplay coordinates unchanged.
- **Vanilla JavaScript** — delta-time simulation, projectile combat, wave progression, and tower abilities.
- **CSS responsive layout** — desktop and touch-friendly mobile controls.
- **Web Audio API** — synthesized sound effects and procedural zombie vocals.
- **Local Storage** — language/audio preferences and endless records.
- **GitHub Pages** — static game hosting.

Tune the `TOWERS`, `ZOMBIES`, `WAVES`, `DIFFICULTY`, and `ROUTE` configuration objects near the top of the script. The `TEXT` dictionaries contain the localized interface and announcements.

## Testing

The game logic has been simulation-tested across all ten Campaign waves on Easy, Normal, and Hard, plus twelve Endless waves. The special enemy and tower effects, language switching, upgrades, selling, and pause/speed settings have also been tested. Real-device audio playback and touchscreen behavior may vary by browser.

---

**DEAD SIGNAL 2.0** — an original standalone browser game.

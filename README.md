# Zombie Arena

A top-down zombie survival shooter written in C++ with **SFML 3**. Fight off waves of zombies in
an enclosed arena, collect health and ammo pickups, and upgrade your character between waves.

> **Status: work in progress.** The game window, the game-state machine and the `Player` class are
> implemented. The zombies, shooting, pickups, HUD and rendering are next. See [Roadmap](#roadmap).

The project is based on the *Zombie Arena* project from John Horton's
*Beginning C++ Game Programming* (Packt) and **ported to SFML 3**. SFML 3 is a breaking release
(`std::optional` events, `sf::Angle`, vector-based `sf::Rect`, no default-constructible
`sf::Sprite`), so the book's SFML 2 code had to be reworked throughout.

## Features

**Implemented**
- Fullscreen window at the desktop's native resolution
- Game-state machine with four states: `PLAYING`, `PAUSED`, `LEVELING_UP` and `GAME_OVER`
- SFML 3 event handling (`window.pollEvent()` returning `std::optional<sf::Event>`)
- `Player` class:
  - frame-rate-independent movement in eight directions, using delta time
  - movement clamped to the arena walls
  - the player sprite rotates to face the mouse cursor (`std::atan2` → `sf::radians`)
  - a damage cooldown, so contact with a zombie costs at most 10 HP per 200 ms
  - speed and max-health upgrades (+20% each), with health capped at the maximum

**Planned** (the assets are already in the repo)
- Three zombie types: Bloater (slow and tough), Chaser (fast) and Crawler (weak)
- Shooting with a crosshair, a limited clip and reloading
- Health and ammo pickups
- A tiled arena background built from a sprite sheet
- A HUD with health bar, ammo, score, high score and wave number
- A level-up screen with upgrade choices between waves
- Sound effects for shooting, hits, reloads, pickups and power-ups

## Controls

| Input | Action | Status |
|---|---|---|
| `Enter` | Start a new game, or pause and resume | ✅ |
| `W` `A` `S` `D` | Move | 🚧 logic is in `Player`, not yet wired to input |
| Mouse | Aim | 🚧 |
| Left click | Shoot | 🚧 |
| `R` | Reload | 🚧 |

## Requirements

- A C++17 compiler (SFML 3 requires C++17)
- [SFML 3](https://www.sfml-dev.org/download/)

On macOS:
```bash
brew install sfml pkg-config
```

## Build and run

From the repository root:

```bash
g++ -std=c++17 -Iheader_files source_files/*.cpp \
    $(pkg-config --cflags --libs sfml-graphics sfml-window sfml-system) \
    -o zombie_arena

./zombie_arena
```

**Run it from the repository root.** Assets are loaded with relative paths such as
`graphics/player.png`, so launching from another folder means textures won't load. The game opens
fullscreen. Close it with `Cmd + Q` on macOS or `Alt + F4` on Windows.

## Project structure

```
zombie_arena/
├── source_files/
│   ├── ZombieArena.cpp   # main(): window, game-state machine, game loop
│   └── Player.cpp        # player movement, aiming, health and upgrades
├── header_files/
│   └── Player.h          # Player class declaration
├── graphics/             # sprites: player, zombies, pickups, crosshair, background sheet
├── sounds/               # WAV effects: shoot, hit, reload, pickup, powerup, splat
└── fonts/                # zombiecontrol.ttf for the HUD
```

## How it works

**Game loop.** `main()` runs a standard input → update → draw loop. The current state decides
what each phase does. For example, `Enter` moves `GAME_OVER → LEVELING_UP` and toggles
`PLAYING ↔ PAUSED`. When the game resumes from a pause, the clock restarts so the next frame
doesn't get a huge delta time.

**Movement.** `Player::update(elapsedTime, mousePosition)` moves the player by
`speed × elapsedTime` for each direction key held, so speed is the same at any frame rate. The
position is then clamped to the arena with `std::clamp`, keeping one tile of wall between the
player and the edge.

**Aiming.** The player's view stays centered, so the facing angle is the angle from the screen
center to the mouse: `atan2(mouse.y − height/2, mouse.x − width/2)`.

**Damage.** `Player::hit(time)` only applies damage if more than 200 ms have passed since the last
hit, so standing in a crowd of zombies drains health at a fair, fixed rate.

## Roadmap

- [x] Window, state machine, event handling (SFML 3)
- [x] `Player` class
- [ ] Wire `W` `A` `S` `D`, mouse aim and `Esc` to quit into the game loop
- [ ] Update and draw phases, with a camera that follows the player
- [ ] Arena background from `background_sheet.png` (vertex array)
- [ ] `Zombie` class and a horde spawner
- [ ] `Bullet` class, shooting and reloading
- [ ] `Pickup` class for health and ammo
- [ ] Collision detection
- [ ] HUD and level-up screen
- [ ] Sound effects
- [ ] High score saved to a file
- [ ] CMake build

## Credits

- Game design, assets and original SFML 2 code: John Horton, *Beginning C++ Game Programming*
  (Packt Publishing)
- SFML 3 port and implementation: Malik Redwood
- Built with [SFML](https://www.sfml-dev.org/)

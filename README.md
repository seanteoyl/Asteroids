# Asteroids

A 2D **Asteroids** game built with Python and Pygame, featuring ship thrust and rotation, cooldown-based shooting, circular collision detection, and splitting asteroids.

## Download

Clone the repository or download the source archive and extract it:

```bash
git clone https://github.com/seanteoyl/Asteroids
cd asteroids
```

## Dependencies & Prerequisites

- **Python** (3.11+ recommended)
- **Pygame** (`pygame` — the only runtime game dependency)
- **Package manager (pick one):**
  - **`uv`** (recommended for reproducible environments)
  - **`pip`** (standard Python package installer, if you prefer not to install `uv`)
- **Linux only (SDL2 system libraries, if a Pygame wheel/build complains):**
  - Ubuntu/Debian: `sudo apt-get install libsdl2-dev libsdl2-image-dev libsdl2-mixer-dev libsdl2-ttf-dev`
  - Fedora: `sudo dnf install SDL2-devel SDL2_image-devel SDL2_mixer-devel SDL2_ttf-devel`

## Installation

### Option A: Using `uv` (recommended)

```bash
uv sync
```

Or install `pygame` directly into a `uv`-managed environment:

```bash
uv add pygame
```

### Option B: Using `pip` / `venv`

```bash
python3 -m venv .venv
source .venv/bin/activate      # On Windows: .venv\Scripts\activate
pip install pygame
```

## How to Play

Launch the game:

- With `uv`:
  ```bash
  uv run python main.py
  ```
- With an activated `venv` / global `pip` install:
  ```bash
  python main.py
  ```

### Controls

| Key | Action |
| :--- | :--- |
| `W` / `S` | Thrust forward / backward |
| `A` / `D` | Rotate counter-clockwise / clockwise |
| `SPACE` | Fire shots (rate-limited by `PLAYER_SHOOT_COOLDOWN_SECONDS`) |
| Window close (`X`) | Quit |

## Project Structure

```text
asteroids/
├── main.py          # Game loop, sprite groups, collision checks
├── constants.py     # Screen dimensions, speeds, radii, timers
├── circleshape.py   # Base Sprite + circular collision math
├── player.py        # Ship movement, rotation, cooldown shooting
├── shot.py          # Projectile entity
├── asteroid.py      # Asteroid entity + splitting logic
├── asteroidfield.py # Periodic edge spawning
└── logger.py        # State and event logging helpers
```

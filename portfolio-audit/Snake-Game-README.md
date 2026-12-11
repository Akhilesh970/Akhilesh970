# Snake Game

A single-player desktop Snake game built with Python and Pygame. Move the snake around an 800 × 600 window, collect food to grow, and avoid the walls and your own body. Each piece of food earns five points.

## Run locally

Use Python 3 with Pygame and a graphical desktop.

```sh
git clone https://github.com/Akhilesh970/Snake-game.git
cd Snake-game
python -m venv .venv
```

Activate the environment with `source .venv/bin/activate` on macOS or Linux, or `.venv\Scripts\Activate.ps1` in Windows PowerShell. Then run:

```sh
python -m pip install pygame
python snake.py
```

## Controls

| Action | Control |
| --- | --- |
| Start | Click anywhere in the game window |
| Move | Arrow keys or W, A, S, D |
| Exit | Close the window |

The game shows the final score before returning to the start screen. Scores belong to the current session.

## How it works

`snake.py` contains the menu, gameplay loop, and game-over screen. The loop processes input, moves the snake in 10-pixel steps, spawns food at random positions, and uses Pygame rectangles to detect food and body collisions. The gameplay loop is capped at 15 updates per second.

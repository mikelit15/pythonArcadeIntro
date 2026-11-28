# Top-Down Adventure

Guide a Blue Hen through the maze, collect five coins, and dodge seven Villanova Wildcats. Each Wildcat patrols a fixed stretch of hallway. One collision ends the game, even if you only have one coin left.

![The game board with the Blue Hen in the lower-left corner, five coins in the maze, and Wildcats patrolling the corridors](docs/images/maze.png)

*The opening board. The coins stay in the same places each game.*

## Run the game

This CISC108 course project uses the older Arcade sprite and drawing APIs. The following combination ran on Windows with Python 3.8.10. Use a desktop with a working OpenGL display.

From the repository root in PowerShell:

```powershell
py -3.8 -m venv .venv
.\.venv\Scripts\python -m pip install arcade==2.3.15 pyglet==1.5.27 pytiled-parser==0.9.4a3 Pillow==9.5.0 cisc108==0.4
.\.venv\Scripts\python project_starter.py
```

On macOS or Linux with Python 3.8 installed, create the environment with `python3.8 -m venv .venv` and use `.venv/bin/python` for the two remaining commands. Start from the repository root so the game can find its PNG sprites.

## Play a round

Use the **arrow keys** or **W, A, S, D** to move. Release a key to stop on that axis. The Hen starts in the lower-left corridor. Watch the Wildcat patrolling that row before following it to an opening in the wall.

Touch a coin to remove it from the board and add one point. Collect all five for the “Congratulations” screen. Touch a Wildcat and “Game Over” shows your score. Close the window and run the same command to play again.

## Explore the code

[project_starter.py](project_starter.py) defines the maze, patrol bounds, keyboard controls, and collision rules. [cisc108_game.py](cisc108_game.py) connects those functions to Arcade's window and update loop. To run the course checks for win/loss state and key handling, use the same environment:

```powershell
.\.venv\Scripts\python project_starter_tests.py
```

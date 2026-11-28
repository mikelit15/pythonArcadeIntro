# Top-Down Adventure

A Blue Hen, five coins and seven Villanova Wildcats share one maze in this Python game for CISC108. The coins stay put. The Wildcats patrol short stretches of corridor, so the challenge is timing a crossing or turning into a hallway before its guard comes back. Collecting the fifth coin wins the round. Touching a Wildcat ends it with the score earned so far.

![The game board with the Blue Hen in the lower-left corner, five coins in the maze, and Wildcats patrolling the corridors](docs/images/maze.png)

*The Hen starts in the lower-left corridor. The walls, coins and patrol routes occupy the same positions each round.*

## What happens on each frame

[project_starter.py](project_starter.py) holds the game world in a Python dictionary. It groups walls, enemies and coins into Arcade sprite lists. A key press gives the Hen a horizontal or vertical velocity. Releasing the key stops movement on that axis. Arcade's `PhysicsEngineSimple` moves the player against the walls, while the patrol code reverses each Wildcat at its route limits.

After movement, the game checks the Hen against the enemy and coin lists. A coin collision removes the sprite and adds a point. The world state determines whether the next draw shows the maze, the win screen or the final score after a loss. The local PNGs supply the characters and tiles.

[cisc108_game.py](cisc108_game.py) connects these functions to an Arcade window and its draw, update and keyboard events. The [course tests](project_starter_tests.py) exercise state changes and controls separately from playing through a round.

## Playing locally

Run `python project_starter.py` from the repository root and move with the arrow keys or WASD. The game was run on Windows with Python 3.8.10 and Arcade 2.3.15. The [desktop environment instructions](https://github.com/mikelit15/pythonArcadeIntro/blob/e4c059e44d5b0ccdd86d1cf03db404633c6cbd78/README.md#run-the-game) give the compatible dependency versions.

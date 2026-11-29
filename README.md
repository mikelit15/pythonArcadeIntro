# Top-Down Adventure

A Blue Hen, five coins and seven Villanova Wildcats share one maze in this Python game for CISC108. The coins stay put. The Wildcats patrol short stretches of corridor, so the challenge is timing a crossing or turning into a hallway before its guard comes back. Collecting the fifth coin wins the round. Touching a Wildcat ends it with the score earned so far.

The player controls only the Hen. The camera stays on the maze, so a coin in the next corridor and the enemy guarding the crossing can both be seen before the player commits to a route. The hand-built level begins each new session with the same five destinations and seven patrols.

![The game board with the Blue Hen in the lower-left corner, five coins in the maze, and Wildcats patrolling the corridors](docs/images/maze.png)

*The Hen starts in the lower-left corridor. The walls, coins and patrol routes occupy the same positions each round.*

## A crossing in the maze

The Hen begins at `(35, 45)` near the lower left. One coin sits at `(95, 195)`, farther up that side of the map. A wall blocks movement through its occupied space, so reaching even a nearby coin means finding a passage. Holding a horizontal key also turns the Hen's picture to face that direction. Releasing it stops horizontal movement. A separate key controls vertical movement.

The Wildcats patrol horizontally between fixed limits. One crosses much of the bottom corridor, while another travels a shorter range higher in the maze. A guard reverses when its edge reaches its patrol bound. Watching a guard turn tells you when its section will be clear again. There is no chase decision to anticipate. [Maze layout, patrol bounds, and controls](project_starter.py)

Passing over a coin removes it from the board and adds one to the score. Going back through the same spot cannot earn it again. A collision with a Wildcat before reaching the final coin brings up **Game Over** with the score so far. Reaching five changes the display to the win screen. Launch a new session to start again from the opening positions.

## Two endings from the same maze

A coin disappears the moment the Hen touches it. There is no running score printed over the maze, so the spaces where coins used to be help you track progress. In a collision check using the published level, the first two pickups took the score from zero to two and removed those sprites. Moving the Hen into a Wildcat next ended the round with two. The text replaces the maze, so you can see your score but cannot inspect the route afterward.

![Game Over screen with a score of two after a Wildcat collision](docs/images/loss.png)

*Arcade rendered this screen after the test positioned the Hen on two coins and then on a Wildcat.*

In a fresh world, touching all five coin sprites instead gives the other ending. After the fourth pickup the game still draws the maze. The fifth changes both the score and the result state, and the next draw displays **Congratulations**. The two captures used the actual collision and drawing functions, with positions supplied directly so the outcomes can be compared independently of keyboard timing. [Collision checks and result screens](project_starter.py)

![Congratulations end screen showing a score of five](docs/images/win.png)

## What happens on each frame

[project_starter.py](project_starter.py) holds the game world in a Python dictionary. It groups walls, enemies and coins into Arcade sprite lists. A key press gives the Hen a horizontal or vertical velocity. Releasing the key stops movement on that axis. Arcade's `PhysicsEngineSimple` moves the player against the walls, while the patrol code reverses each Wildcat at its route limits.

After movement, the game checks the Hen against the enemy and coin lists. A coin collision removes the sprite and adds a point. The world state determines whether the next draw shows the maze, the win screen or the final score after a loss. The local PNGs supply the characters and tiles.

[cisc108_game.py](cisc108_game.py) connects these functions to an Arcade window and its draw, update and keyboard events. The [course tests](project_starter_tests.py) exercise state changes and controls separately from playing through a round.

The course wrapper calls the game's functions for keyboard input, updates, and drawing. Wall collision and coin collection happen in the update function. Patrol movement happens when the maze is drawn, before the enemies themselves are drawn. Changing the enemy speed affects how far a Wildcat moves per level draw, while changing `PLAYER_SPEED` affects the velocity given to the Hen when a key is pressed. [Arcade event wrapper](cisc108_game.py)

## Playing locally

Run `python project_starter.py` from the repository root and move with the arrow keys or WASD. The game was run on Windows with Python 3.8.10 and Arcade 2.3.15. The [desktop environment instructions](https://github.com/mikelit15/pythonArcadeIntro/blob/e4c059e44d5b0ccdd86d1cf03db404633c6cbd78/README.md#run-the-game) give the compatible dependency versions.

# The `BoardDrawer` Class
## Overview
`BoardDrawer` manages a JavaFX `Canvas` and can draw a visual representation of the game state to it.

## Public Methods
### `draw()`
This method takes one argument, a `Board` object, and draws a visual representation of it to the canvas.

### `drawGhostStone()`
This method takes three arguments, a `GameHandler`, `DrawCoords` and a `StoneColour`, and draws a transparent stone
at the given location if the move is legal... which is clearly too much work in this method, it should be refactored.
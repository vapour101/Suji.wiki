# The `GameHandler` class
## Overview
The `GameHandler` class is the primary abstraction used to communicate with the `logic` classes.

## Public Methods
`GameHandler` defines three abstract methods and one concrete method.

### `abstract isLegalMove()`
This method takes two arguments of type `Coords` and `StoneColour`, it returns true if a move by the player given by the StoneColour at the given point is a legal move and returns false otherwise.

### `abstract playStone()`
Once again, this method takes our favourite two arguments - `Coords` and `StoneColour` - and plays a move at that point by that player. The method is not guaranteed to implement error checking, so an illegal move may throw an exception at
an unspecified point in the future.

### `abstract getBoard()`
This method takes no arguments and returns a `Board` object representing the current state of the game.

### `final getStones()`
This method takes one argument - `StoneColour` - and returns a `Collection` of all the stones of that colour on
the Board.

## Architecture
The `GameHandler` class is an abstract class, meant to be a common interface for managing games with various different
implementation details.

## Related Classes
- `LocalGameHandler` implementation of `GameHandler`
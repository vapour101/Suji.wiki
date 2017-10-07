# The `GameHandler` interface
## Overview
The GameHandler interface is the primary abstraction used to communicate with the `logic` classes.

## Extended Interfaces
`GameHandler` extends the following interfaces:
- [[BoardProvider]]
- EventPublisher
- GameTreeProvider
- ScoreProvider
- SGFProvider

## Methods
GameHandler defines four new methods in addition to those it inherits.

### `pass()`
This method takes no arguments. It should be called when the current player passes his turn.

### `undo()`
This method takes no arguments. It should be called to undo the last played move.

### `getTurnPlayer()`
This method takes no arguments and returns StoneColour representing which player has the next move.

### `setKomi()`
This method takes one argument a double representing the komi for the game.

## Architecture
The GameHandler class is an interface common to all classes that manage a complete game of Go from start to finish.

## Related Classes
- LocalGame implements GameHandler

## Class Diagram
![](diagrams/class/GameHandler.png)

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

## Class Diagram
![](http://www.plantuml.com/plantuml/svg/TL9DQmCX4BtxApmQIaBF8HJQGDFI5089zEpgD9Mupg9ke1_vxtNTPEEkcpciuvltt9cdxg1CnIqlgT3SkKVlhIfg3wy2pLRz0BqdH1aFzfCBeDlLyyRYKKcmz9VG47lm0VomAb3OP4wx3JcbmYVaLkRI23Uoc4HKkJNikNx78x3c4ue5eWPkOhdI_3kj7L79hX6F1XoBon8rrZOGGg91U8LciKIqqZtqEziAj30oL0Et4yMiBrhn4dOMHdINIgEyvBdsXHkfEraLZ6VfBBMHo0R3xMfhDc7uSrFN6IF1WN_3KZ69TQ4xNqPx9YIznKii_cQpPasw8trhRlCoDsxm-e_WUbv69Ab7mmxNABWU-prDOehjcf59VEOPVhw9wLVOAi6hEGt6jT0X-3gdhR4HkHkAMU1EoEaV)
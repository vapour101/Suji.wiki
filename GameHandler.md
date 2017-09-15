# The `GameHandler` interface
## Overview
The `GameHandler` interface is the primary abstraction used to communicate with the `logic` classes.

## Extended Interfaces
`GameHandler` extends the following interfaces:
- `SGFProvider`
- `GameTreeProvider`
- `BoardProvider`
- `ScoreProvider` 

## Methods
`GameHandler` defines four new methods in addition to those it inherits.

### `pass()`
This method takes no arguments. It should be called when the current player passes his turn.

### `undo()`
This method takes no arguments. It should be called to undo the last played move.

### `getTurnPlayer()`
This method takes no arguments and returns `StoneColour` representing which player has the next move.

### `setKomi()`
This method takes one argument a `double` representing the komi for the game.

## Architecture
The `GameHandler` class is an interface common to all classes that manage a complete game of Go from start to finish.

## Related Classes
- `LocalGameHandler` implementation of `GameHandler`

## Class Diagram
![](http://www.plantuml.com/plantuml/svg/TL9DQmCX4BtxApmQIaBF8HJQGDFI5089zEpgD9Mupg9ke1_vxtNTPEEkcpciuvltt9cdxg1CnIqlgT3SkKVlhIfg3wy2pLRz0BqdH1aFzfCBeDlLyyRYKKcmz9VG47lm0VomAb3OP4wx3JcbmYVaLkRI23Uoc4HKkJNikNx78x3c4ue5eWPkOhdI_3kj7L79hX6F1XoBon8rrZOGGg91U8LciKIqqZtqEziAj30oL0Et4yMiBrhn4dOMHdINIgEyvBdsXHkfEraLZ6VfBBMHo0R3xMfhDc7uSrFN6IF1WN_3KZ69TQ4xNqPx9YIznKii_cQpPasw8trhRlCoDsxm-e_WUbv69Ab7mmxNABWU-prDOehjcf59VEOPVhw9wLVOAi6hEGt6jT0X-3gdhR4HkHkAMU1EoEaV)
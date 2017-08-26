# The `ChainSet` Class
## Overview
The `ChainSet` class provides an abstraction to access a set of related `Chain` objects (specifically, `Chain`s of
the same colour and provides the bulk of the game logic regarding capturing.

## Interface
As `ChainSet` is intended to be used mostly by others within the `logic` package, its interface is mostly
package-private. The more important methods are listed below.
### `getStones()` and `contains()`
Both of these methods are fairly straight-forward, `getStones()` returns a `Collection` containing all stones in
all the `Chain`s in the `ChainSet` and `contains()` returns true if the given `Coords` matches a stone in the
`ChainSet`

### `chainIsCaptured()`
This method deserves mentioning for being the worst named method in the entire application as I have not yet been able
to think of a name that accurately describes its function.

The method takes two arguments, a `Coords` representing a hypothetical move played by the stones of the other colour
a `ChainSet` representing the other stones at the point in time just before that move is played. The method returns
true if the given move would capture one or more chains in the current `ChainSet` and false otherwise.

### `captureStones()`
This method is closely related to the above, but rather than representing a hypothetical move, it represents an actual
move. The method removes any `Chain`s captured by the given move and returns the number of stones that were captured.

## Architecture
`ChainSet` mainly acts as a wrapper around a `HashSet` of `Chain`s, with a number of methods implementing the
game logic.
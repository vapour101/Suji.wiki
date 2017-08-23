# Overview
The `Board` class is the keystone of the of all the classes in the `logic` package and provides the primary
method of tracking a game.

## Public Methods
The `board` class tracks both black and white stones and has 4 methods for interacting with each colour, giving
a total of 8 public methods, these are outlined below in order of importance:

### `getBlackStones()` and `getWhiteStones()`
The most important methods in the `board` class when it comes to drawing the board to a display, both of these
methods take no arguments and return a `Set` of `Coords` representing every stone of that colour on the board.

### `playBlackStone()` and `playWhiteStone()`
The other pair of methods necessary to make the `board` class functional. These methods accept a single argument
of type `Coords` and play a stone at that point on the board, capturing any other stones as necessary.
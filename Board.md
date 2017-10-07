# The `Board` Class
## Overview
The `Board` class is the keystone of the of all the classes in the `logic` package and provides the primary
method of tracking a game.

## Public Methods
The `board` class tracks both black and white stones and has 4 methods for interacting with each colour, giving
a total of 8 public methods, these are outlined below in order of importance:

### `getStones()`
The most important method in the `board` class when it comes to drawing the board to a display, this method takes
one argument of type `StoneColour` and returns a `Collection` of `Coords` representing every stone of that colour
on the board.

### `playStone()`
The other method necessary to make the `board` class functional. This method accepts a two arguments of type `Coords`
and `StoneColour` and plays a stone of that colour at that point on the board, capturing any other stones as
necessary. Caution should be taken as this method will throw `IllegalArgumentException` if the given move is illegal,
so one should always call the method first.

### `isLegalMove()`
As its name suggests, this method accepts two arguments of type `Coords` and `StoneColour` and returns true if the
given move is legal and false otherwise.

### `getCaptures()`
This method takes one argument of type `StoneColour` and returns the number of stones captured _by that colours'
player_. i.e. if `getCaptures(StoneColour.BLACK)` returns 3 then that means that **black** has captured 3 white
stones. It does **not** mean that three black stones have been captured.

## Architecture
The board class doesn't contain much implementation itself, it essential acts as a thin wrapper around a pair of
`ChainSet` objects and delegates most of its method calls to them. The only other addition is an array of `int`s to
keep track of the number of captured stones.

## Class Diagram

![](diagrams/class/Board.png)

## Related Classes
- [`Coords`](Coords) - the other fundamental game logic class.
- [`ChainSet`](ChainSet) - much of `Board`'s work is delegated to this class.
- `BoardController` - the primary source of input for the `Board` class.
- `BoardDrawer` - the primary output for the `Board` class.
- `BoardScorer` - wraps around a `Board` object and calculates its score,

# The `Board` Class
## Overview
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
of type `Coords` and play a stone at that point on the board, capturing any other stones as necessary. Caution
should be taken as these methods will throw `IllegalArgumentException` if the given move is illegal, so one should
always call the follow pair of methods first.

### `isLegalBlackMove()` and `isLegalWhiteMove()`
As their names' suggest, these methods accept one argument of type `Coords` and return true if the given move is
legal and false otherwise.

### `getBlackCaptures()` and `getWhiteCaptures()`
Both of these methods take no arguments and return the number of stones captured _by their respectively player_. i.e.
if `getBlackCaptures()` returns 3 then that means that **black** has captured 3 white stones. It does **not** mean
that three black stones have been captured.

## Architecture
The board class doesn't contain much implementation itself, it essential acts as a thin wrapper around a pair of
`ChainSet` objects and delegates most of its method calls to them. The only other addition is a pair of `int`s to
keep track of the number of captured stones.

## Related Classes
- [`Coords`](Coords) - the other fundamental game logic class.
- [`ChainSet`](ChainSet) - much of `Board`'s work is delegated to this class.
- `BoardController` - the primary consumer of the `Board` class.
- `BoardScorer` - wraps around a `Board` object and calculates its score,
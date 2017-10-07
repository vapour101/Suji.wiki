# The `Coords` Class
## Overview
If the `Board` class is the keystone of the game logic, then `Coords` is the building block. Easily the most used
utility class in the application, `Coords` provides a simple interface for dealing with a pair of coordinates on a Go
board, this can be used to represent locations, empty spaces or stones as required.

## Public Methods
The `Coords` class provides a uniform way to interact with an integer coordinate pair and provides a number
of general-purpose methods to manipulate them.

### `getCoords()`
These two `static` factory methods provide the only way to instantiate a `Coords` object. There are two forms
available:
1. the first accepts two `int`s in the range `1-19`
2. the second accepts a `String` of the form `[a-hj-tA-HJ-T](1?[1-9]|10)` where `C` is a case-insensitive letter from `A-T` **excluding**
`I` and `xx` is any number in the range `1-19` without any leading zeroes.

Both forms build the corresponding `Coords` object and return it, also both forms will throw an
`IllegalArgumentException` if giving an invalid input.

### `getX()` and `getY()`
These are simple getter methods and do exactly what it says on the box. Note that there are no associated setters,
the Coords class is very lightweight and it is assumed that you can just create a new `Coords` object as necessary.

### `getNeighbours()`
This method accepts no arguments and returns a `Collection` of `Coords` containing all the adjacent `Coords` object
to the current one, provided they are within bounds.

### `hashCode()` and `equals()`
Arguably one the more important aspects of the `Coords` class is the implementation of these two standard methods
that allow `Coords` to be contained within a `HashSet`.

### `toString()`
A standard utility method, return a `String` of the form `(x, y)`

## Architecture
Coords is just a thin wrapper around a `javafx.util.Pair<Integer, Integer>` object with bounds checking.

## Related Classes
All of them? The `Coords` class is the most used in the application and shows up almost everywhere.

# The `Coords` Class

1. <a href="#overview">Overview</a>
1. <a href="#methods">Methods</a>
1. <a href="#class-architecture">Class Architecture</a>
1. <a href="#related-classes">Related Classes</a>

## Overview
If the [[Board]] class is the keystone of the game logic, then Coords is the building block. Easily the most used
utility class in the application, Coords provides a simple interface for dealing with a pair of coordinates on a Go
board, this can be used to represent locations, empty spaces or stones as required.

## Methods
The Coords class provides a uniform way to interact with an integer coordinate pair and provides a number
of general-purpose methods to manipulate them.

### `getCoords()`
These two static factory methods provide the only way to instantiate a Coords object. There are two forms
available:
1. the first accepts two ints in the range `1-19`
2. the second accepts a String of the form `[a-hj-tA-HJ-T](1?[1-9]|10)`.

Both forms build the corresponding Coords object and return it, also both forms will throw an
`IllegalArgumentException` if giving an invalid input.

### `getX()` and `getY()`
These are simple getter methods and do exactly what it says on the box. Note that there are no associated setters,
the Coords class is very lightweight and it is assumed that you can just create a new Coords object as necessary.

### `getNeighbours()`
This method accepts no arguments and returns a Collection of Coords containing all the adjacent Coords to
the current one, provided they are within bounds.

### `hashCode()` and `equals()`
Implementation of these two standard methods allows Coords to be contained within a HashSet.

### `toString()`
A standard utility method, return a String of the form `(x, y)`

## Class Architecture
Coords is a FlyWeight class acting as a thin wrapper around a number of `javafx.util.Pair<Integer, Integer>`
objects with bounds checking.

## Related Classes
All of them? The Coords class is the most used in the application and shows up almost everywhere.

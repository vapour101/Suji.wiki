>1. <a href="#overview">Overview</a>
>1. <a href="#methods">Methods</a>
>1. <a href="#architecture">Architecture</a>
>1. <a href="#related-classes">Related Classes</a>

# The `BoardProvider` interface
## Overview
The `BoardProvider` interface is an abstraction usable by any class that holds a reference to a `Board` object.

## Methods
`BoardProvider` defines four methods.

### `getBoard()`
This method takes no arguments and returns a reference to the underlying `Board` object.

### `isLegalMove()`
This method takes one argument of type `Move`. It should return `true` if the given move is legal with the current board.

### `playMove()`
This is a convenience method, it's action should be equivalent to `getBoard().playMove()`, although the implementing class may choose to perform additional checks.

### `getStones()`
This is another convenience method, it's result should be equivalent to `getBoard().getStones()`

<a name="architecture" />
## Architecture
The `BoardProvider` class is an interface common to all classes that manage a `Board` object.

## Related Classes
- [`GameHandler`](GameHandler) extends `BoardProvider`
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
![](http://www.plantuml.com/plantuml/svg/TL5DQyCm3BtdL_ZeNihEenIsmhgn3GefxEpOMZ5rh23RWNtzzzdUaZfDguCbI-_PUf8xQji94YsJHZXtvptf9dXuacXh_GdifggqzK3lGWAhjmyxmbuh8FPLiMW7y37vHZf2-EAMZPVgfoJUeo0rf-PqekKWPxLxWOCmhzW3JqSiDeW6XCtbpeYFijQZLcCZ7Yqudjq63GQAW1WOa5wZNMqGIRdrjBDQ8i45KIdzfoX7Kz9MjB0dkC0RAeavn7Fkex3AZBGk3fwNMe9LoC_4xGFPNHJ_tzH9OmOuyC_OQgumD6QSI_ottDXWg-_bClcYasewXkkucV8hkEd2J--T0ty1)
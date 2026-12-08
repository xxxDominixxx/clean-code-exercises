# The dice example

## What it does
A small python program that simulates rolling 5 six-sided dice. Every time it runs, it randomly generates the values for the dice, prints out those values, as well as their total.

Program contains two classes:
- "Die": Represents a single die. Has a method called Roll() which generates a random number between 1 and number of sides. 
- "Hand": Represents a collection of dice. Has a "roll()" method that rolls all dice and a "total()" which calculates their combined value.

Relative links:
[`dice.py`](src/dice/dice.py)
[`__main__.py`](src/dice/__main__.py)

## The code
The "Die" class allows a random number generator to be given through a "rng" parameter.
This is how that random number generator is initialized:
```python
def __init__(self, sides: int = 6, rng: random.Random | None = None) -> None:
    if sides < 2:
        raise ValueError(f"a die needs at least 2 sides, got {sides}")
    self.sides = sides
    self._rng = rng or random.Random()
    self.value: int | None = None
```
## Measurements
| Method | Cyclomatic complexity | Cognitive complexity |
|:---|---:|---:|
| `Die.__init__` | 3 | 2 |
| `Die.roll` | 1 | 0 |
| `Hand.__init__` | 3 | 1 |
| `Hand.roll` | 2 | 0 |
| `Hand.total` | 3 | 1 |

Code was measured using "uv run poe metrics". Results show that dice example has simple logic and shouldn't be hard to maintain or understand. 

## Test coverage
The result shows that all executable lines in "dice.py" were covered by the tests which gives 100% line coverage.

![HTML coverage report showing the covered lines in dice.py](img/coverage.png)

*Figure 1. Test coverage of the dice example.*

## Diagrams

### Class diagram

```mermaid
classDiagram
    Hand *-- Die

    class Die {
        +int sides
        +int value
        +__init__(sides, rng)
        +roll() int
    }

    class Hand {
        +list dice
        +__init__(count, rng)
        +roll() list
        +total() int
    }
```
### Flowchart
```mermaid
flowchart TD
    A([Start]) --> B[Start main function]
    B --> C[Create Hand with five dice]
    C --> D[Roll the five dice]
    D --> E[Calculate the total]
    E --> F[Print dice values and total]
    F --> G([End])
```
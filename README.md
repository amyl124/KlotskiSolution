# Klotski Solver

A Java program that finds the fewest moves needed to solve a Klotski sliding block puzzle.

**Answer for this starting board: 114 moves**, where one move is sliding one block by one space.

## The puzzle

Klotski is played on a board 4 spaces wide and 5 spaces tall. The goal is to slide the big 2x2 block to the bottom center. Blocks can't be lifted, rotated, or moved through each other.

Starting board:

```
2 1 1 2
2 1 1 2
2 3 3 2
2 4 4 2
0 4 4 0
```

| Number | Meaning |
|---|---|
| 0 | Empty space |
| 1 | Big 2x2 block (the one to move out) |
| 2 | Vertical block, 1 wide and 2 tall |
| 3 | Horizontal block, 2 wide and 1 tall |
| 4 | Small 1x1 block |

## How it works

The solver uses **breadth-first search (BFS)**. It checks every board it can reach in 1 move, then 2 moves, then 3, and so on. Because it goes in that order, the first solution it finds is guaranteed to use the fewest moves.

It also saves every board it has seen in a `HashSet`, so it never checks the same one twice. Boards are compared by block shape, so swapping two identical blocks counts as the same board. This keeps the search small: it checks about 24,000 boards before finding the answer.

## How to run

You need Java 8 or newer. From the folder with the `.java` files:

```
javac Main.java KlotskiState.java
java Main
```

It prints its progress as it searches. The last line is the answer.

To try a different puzzle, change the starting blocks **and** the matching `initialState` grid in `klotskiBfs()` in `Main.java`.

## Files

- `Main.java`: the starting board and the search
- `KlotskiState.java`: stores a board so it can be compared and looked up quickly

## Possible next steps

- Print the actual moves, not just how many there are
- Load different starting boards from a file

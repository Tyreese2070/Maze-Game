# Maze Game

A terminal maze game written in C. It loads a maze from a text file, checks that it is valid, and lets you walk from the start to the exit. Made for the COMP1921 Programming Project module at the University of Leeds.

```text
Maze loaded successfully
Input: m

#####
#X E#
# # #
#   #
#####

Input: d
Input: d

#####
#S X#
# # #
#   #
#####

Congratulations, you win!!
```

## Run it

You need `gcc` and `make`. On Windows, use WSL.

```bash
git clone https://github.com/Tyreese2070/Maze-Game.git
cd Maze-Game/coursework2
make -B
./maze maze.txt
```

`make -B` rebuilds the program for your computer, because the repo already includes a compiled copy.

## Controls

Type a letter and press Enter. Capitals work too.

| Key | Action |
|---|---|
| W / A / S / D | Move up / left / down / right |
| M | Show the map |

The map is only shown when you ask for it. `X` is you, `S` is the start, `E` is the exit and `#` is a wall. To quit early, press Ctrl+C.

## Make your own maze

A maze is a plain text file that:

- uses only `#` (wall), space (path), `S` (start) and `E` (exit)
- has exactly one `S` and one `E`
- is between 5 and 100 characters wide and tall
- has rows that are all the same length
- uses Unix (LF) line endings

If Git on Windows changed the line endings when you cloned, valid mazes are rejected with "Invalid characters". Cloning inside WSL avoids this.

`mazegentest.py` can make a starting point. It writes a random layout to `maze.txt`, replacing the one there, and you then add `S` and `E` yourself:

```bash
python3 mazegentest.py 21 11
```

`mazegen.py` is an earlier version that does not carve paths properly.

## Exit codes

| Code | Meaning |
|---|---|
| 0 | You reached the exit |
| 1 | Wrong number of arguments |
| 2 | The file could not be opened |
| 3 | The maze is not valid |

## Folders

| Folder | Contents |
|---|---|
| `coursework2` | The finished game, maze generators and test mazes |
| `coursework1` | The plan for the game: code skeleton, test plan, test script and test mazes |
| `other` | Unrelated exercises from the same year, including HDL chips and assembly |

## Licence

All rights reserved. The code is public to view, not open source. See [LICENSE](LICENSE).

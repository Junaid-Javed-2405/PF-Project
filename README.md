```markdown
# Maze Game (C++ Console Application)

## Overview
Maze Game is a console-based game developed in C++. The player navigates through a randomly generated maze to reach the end point while avoiding obstacles. The game records player performance, including moves taken and time spent, and stores the results in text files. Players can also view their personal scores and a leaderboard.

---

## Features
- Three difficulty levels:
  - Easy (10×10 maze)
  - Medium (15×15 maze)
  - Hard (20×20 maze)
- Randomly generated maze with obstacles
- Player movement using keyboard arrow keys
- Tracks number of moves and time taken
- Saves player records to text files
- View personal scores
- View leaderboard for each difficulty level
- Input validation for CNIC and player name

---

## Controls

| Key | Action |
|-----|------|
| Arrow Keys | Move the player |
| T | Regenerate maze obstacles |
| Q | Quit the current game |

---

## Maze Symbols

| Symbol | Meaning |
|------|------|
| P | Player |
| S | Start point |
| E | End point |
| # | Wall |
| X | Obstacle |
| @ | Trap |
| . | Empty path |

---

## Score System
The score is based on the number of moves taken to complete the maze.

```

Score = Number of Moves

```

Lower moves and less time result in a better ranking.

---

## Files Used

| File | Description |
|------|-------------|
| main.cpp | Main source code of the game |
| easy.txt | Stores records for Easy mode |
| medium.txt | Stores records for Medium mode |
| hard.txt | Stores records for Hard mode |

---

## Requirements
- C++ Compiler (g++ or Visual Studio)
- Windows OS (required for `windows.h` and `conio.h` libraries)

---

## Compilation

Using g++:

```

g++ main.cpp -o maze
maze.exe

```

---

## Author
Junaid Javed
```

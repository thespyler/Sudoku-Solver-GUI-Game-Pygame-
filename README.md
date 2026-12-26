# Sudoku

A Sudoku game built with Python and Pygame, with a puzzle generator, custom puzzle entry and an animated backtracking solver.

## Features

- **Three difficulty levels:** Easy, Medium and Hard, with roughly 38, 31 and 26 starting clues
- **Unique puzzles:** every generated puzzle has exactly one solution
- **Custom puzzles:** enter your own and let the program solve it
- **Animated solver:** watch each placement and backtrack at adjustable speed
- **Play aids:** pencil notes, hints, mistake checking, conflict highlighting and a timer

## Requirements

- Python 3.6 or later
- Pygame

## Installation

```bash
pip install pygame
```

## Usage

```bash
python sudoku.py
```

## Controls

Click a cell to select it, and use the side panel buttons or these keys.

| Key | Action |
| --- | --- |
| Arrow keys | Move the selection |
| `1`–`9` | Enter a number (or toggle a note) |
| `0`, `Backspace`, `Delete` | Clear the cell or its notes |
| `N` | Toggle notes mode |
| `H` | Hint |
| `C` | Check for mistakes |
| `S` | Solve with animation |
| `R` | Reset the puzzle |
| `+` / `-` | Change solver speed |
| `Esc` | Quit |

## Custom puzzles

1. Click **Custom puzzle**.
2. Enter the clues.
3. Click **Solve (animated)** or press `S`.

The program rejects empty, conflicting or unsolvable grids. It does not check that a custom puzzle has only one solution; if there are several, it shows one of them.

In custom entry mode, **Reset** clears the whole grid.

## Cell colours

| Colour | Meaning |
| --- | --- |
| Dark | Given clue |
| Blue | Your entry |
| Green | Placed by the solver |
| Red | Conflicts with another cell |

## How it works

- **Solver:** backtracking with the Minimum Remaining Values (MRV) heuristic, which always fills the empty cell with the fewest candidates next.
- **Generator:** fills a complete grid at random, then removes clues one at a time, keeping a removal only if the puzzle still has a single solution. It may stop above the target clue count if no more clues can be removed.
- **Animation:** a Python generator yields each placement and backtrack, so the solver runs a set number of steps per frame without freezing the window.

## Project structure

The code is in a single file:

| Part | Purpose |
| --- | --- |
| Sudoku logic functions | Candidates, solving, solution counting, conflicts and generation |
| `Button` | Side panel buttons |
| `Game` | Game state, input handling, drawing and main loop |

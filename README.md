# Tic-Tac-Toe

A dark-themed, single-file browser game built with vanilla HTML, CSS, and JavaScript — no dependencies, no build step.

## Play

Open `tictactoe.html` directly in any modern browser. That's it.

## Features

- Two-player local multiplayer (X vs O)
- Persistent scoreboard across rounds (wins + draws)
- Winning cells pulse-animate to highlight the result
- Responsive dark UI with smooth hover effects

## Project structure

```
tictactoe.html   ← the entire game (CSS + HTML + JS in one file)
```

## How it works

| Piece | Role |
|---|---|
| `WINS` | Hardcoded array of all 8 winning index triplets |
| `board` | Flat `Array(9)` — source of truth for game state |
| `checkWin()` | Iterates `WINS`, returns winning triplet or `null` |
| Cell click handler | Places mark → checks win/draw → switches turn |
| `resetGame()` | Clears board state; score persists |

# Interactive Tic-Tac-Toe Web Game

A lightweight, 2-player browser-based Tic-Tac-Toe game built with vanilla HTML5, CSS3, and JavaScript with zero external dependencies.

## Features

- **2-Player Gameplay:** Alternates turns between Player `O` and Player `X` on a responsive 3×3 (9-cell) grid.
- **Win & Draw Detection:** Evaluates all 8 winning patterns (rows, columns, and diagonals) and 9-turn boundary conditions in constant time.
- **DOM Event Delegation:** Uses a single click event listener on the parent `.board` container instead of attaching 9 separate listeners to individual cells.
- **Instant State Reset:** One-click **Restart Game** button clears the UI, resets the internal board array, restores turn counters, and re-enables board interactions.
- **Clean UI:** Centered card layout built with CSS Grid, Flexbox, and subtle hover transitions.

## Tech Stack

- **HTML5** – Semantic layout and board structure
- **CSS3** – Grid layout, Flexbox centering, gradients, and hover animations
- **JavaScript (ES6)** – Game state management, DOM manipulation, and event delegation

## Project Structure

```text
tic-tac-toe/
├── index.html   # Game markup (board grid, cells, restart button, winner banner)
├── style.css    # Styling, layout, and hover transitions
└── first.js     # Game logic, win/draw evaluation, and reset handler
```

## Getting Started

1. **Clone the repository:**
   ```bash
   git clone [https://github.com/FtsAmar03/tic-tac-toe.git](https://github.com/FtsAmar03/tic-tac-toe.git)
   ```
2. **Open the project folder:**
   ```bash
   cd tic-tac-toe
   ```
3. **Run the game:**
   Open `index.html` directly in your browser (or launch it with the **Live Server** extension in VS Code).

## How It Works

- **Board State:** Represented by a 9-element array initialized to `"E"` (empty), mapping directly to cell IDs `0` through `8`.
- **Event Delegation:** Clicking any cell bubbles up to `.board`, where `event.target.id` identifies the selected cell and prevents overwriting already-occupied squares.
- **Game Completion:** Once a winning combination matches or all 9 moves are played, the result displays in `#winnerMessage` and the board listener is removed until the game is restarted.

## Author

**Amar Kumar Ghosh**
- GitHub: [@FtsAmar03](https://github.com/FtsAmar03)
- LinkedIn: [Amar Ghosh](https://www.linkedin.com/in/amar-ghosh-705a73283)
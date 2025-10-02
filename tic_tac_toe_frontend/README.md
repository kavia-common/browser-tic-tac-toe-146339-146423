# Tic Tac Toe — Slidev Frontend

A modern, browser-based two-player Tic Tac Toe game built with Slidev and Vue 3, styled with the "Ocean Professional" theme (blue and amber accents, minimal UI, subtle shadows, rounded corners).

Getting Started
- Install dependencies: npm install
- Start dev server: npm run dev
- Open the preview URL printed in terminal (default http://localhost:3030)

Build
- Production build: npm run build
- Export to PDF (optional Slidev feature): npm run export

How to Play
- Two local players take turns as X and O.
- Click a cell or use keyboard (Tab to focus a cell, Enter/Space to place).
- Scoreboard tracks X wins, O wins, and ties.
- Use "Reset Round" to clear the board and keep scores.
- Use "Restart Match" to clear board and scores.

Design Notes
- Ocean Professional palette:
  - Primary (blue): #2563EB
  - Secondary (amber): #F59E0B
  - Error (red): #EF4444
  - Text: #111827
- Smooth transitions on moves, wins, and UI feedback.
- Centered board with scoreboard and controls below as per the style guide.

Project Structure
- slides.md — Single-slide app hosting the game UI
- components/TicTacToe.vue — Game board and rules
- theme/custom.css — Theme tokens and shared UI styles
- style.css — Slidev CSS import shim

License
- MIT

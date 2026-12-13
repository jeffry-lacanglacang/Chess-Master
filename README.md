# ♟️ Chess Master

A sleek, responsive, single-file browser-based chess application designed for both desktop and mobile touchscreens. Play against an AI engine, sharpen your tactics in Puzzles mode, challenge friends in real-time online multiplayer, or analyze positions offline.

**Live Demo:** [jeffry-lacanglacang.github.io/Chess-Master](https://jeffry-lacanglacang.github.io/Chess-Master/)

---

## ✨ Features

* **Single-Player vs. AI:** Configurable engine difficulty levels powered by Stockfish WASM / built-in evaluation.
* **Puzzles Mode:** Sharpen your tactical vision with curated checkmate patterns and multi-move combinations, complete with instant move validation, automated opponent responses, and hint/solution support.
* **Online Multiplayer:** Real-time peer-to-peer / room-based matchmaking via Firebase.
* **Local Two-Player (Pass & Play):** Play face-to-face on the same device with optional board auto-flip.
* **Full Chess Ruleset:** Complete validation for castling, *en passant*, pawn promotion, threefold repetition, 50-move rule, check, checkmate, and stalemate.
* **Game Controls & Analysis:**
  * Move history with algebraic notation
  * Undo / Takeback move support
  * Legal move highlighting & last-move indicators
  * Custom board themes and piece styles
  * Edge-to-edge full-screen mode & keyboard navigation
* **Offline Persistence:** Automatically saves active games, puzzle progress, and preferences locally via `localStorage`.

---

## 🚀 Getting Started

### Play Online
Open the live deployment directly in any modern browser:  
👉 **[Launch Chess Master](https://jeffry-lacanglacang.github.io/Chess-Master/)**

### Run Locally
1. Clone the repository:
   ```bash
   git clone [https://github.com/jeffry-lacanglacang/Chess-Master.git](https://github.com/jeffry-lacanglacang/Chess-Master.git)

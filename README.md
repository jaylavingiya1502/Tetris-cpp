# 🧱 Tetris Game in C++

A console-based implementation of the classic **Tetris** game built in **C++** for Windows. The game features all seven standard Tetrimino pieces, real-time keyboard controls, line clearing, scoring, difficulty selection, pause/resume functionality, and colorful emoji-based graphics rendered directly in the console.

---

## 📌 Features

- 🎮 Classic Tetris gameplay
- 🧩 All 7 standard Tetrimino pieces
- 😀 Emoji-based game board rendering
- ⬅️➡️ Real-time movement controls
- 🔄 Piece rotation
- ⚡ Hard drop
- 📈 Score tracking
- 🏆 High score (during current session)
- 🎚️ Three difficulty levels
  - Easy
  - Medium
  - Hard
- ⏸️ Pause and resume
- 🔊 Sound effects using Windows Beep API
- 💀 Game over detection

---

## 🛠️ Technologies Used

- C++
- Windows Console API
- `<conio.h>`
- `<windows.h>`
- Standard C++ Library

---

## 🎮 Controls

| Key | Action |
|------|--------|
| ← | Move Left |
| → | Move Right |
| ↓ | Soft Drop |
| ↑ | Rotate Piece |
| Space | Hard Drop |
| P | Pause / Resume |
| Q | Quit Game |

---

## 🧩 Tetrimino Pieces

The game includes all seven standard Tetris pieces:

- I
- O
- T
- S
- Z
- J
- L

Each piece is displayed using a unique colored emoji.

---

## 🎯 Game Rules

- Pieces spawn from the top of the board.
- Complete an entire horizontal row to clear it.
- Every cleared line awards **10 points**.
- The game ends when a new piece cannot be spawned.
- Players can choose a difficulty level before starting.

---

## 🏗️ Project Structure

```
Tetris/
│
├── main.cpp        # Complete source code
└── README.md
```

---

## ⚙️ How It Works

The project is organized into several core components:

- **Board Initialization**
  - Creates a 10 × 20 playing grid.

- **Piece Generation**
  - Randomly selects one of the seven Tetrimino shapes.

- **Movement System**
  - Handles left, right, downward movement, and hard drop.

- **Collision Detection**
  - Prevents pieces from moving outside the board or through placed blocks.

- **Rotation**
  - Rotates pieces by 90° while validating the resulting position.

- **Line Clearing**
  - Detects and removes completed rows, shifting remaining rows downward.

- **Rendering**
  - Draws the board, active piece, borders, score, and high score in the console.

- **Game Loop**
  - Handles user input, automatic falling, scoring, and game state updates.

---

## 🚀 Getting Started

### Requirements

- Windows Operating System
- C++ Compiler (MinGW g++, MSVC, etc.)

### Compile

Using **g++**:

```bash
g++ main.cpp -o tetris
```

### Run

```bash
./tetris
```

or

```bash
tetris.exe
```

---

## 📚 Concepts Demonstrated

This project demonstrates practical implementation of:

- Arrays
- Structures (`struct`)
- Functions
- Collision detection
- Matrix manipulation
- 2D grid representation
- Game loop architecture
- Keyboard event handling
- Random number generation
- Console cursor manipulation
- Basic game state management

---

## 🔮 Possible Improvements

Future enhancements could include:

- Preview of the next piece
- Hold piece functionality
- Persistent high score using file storage
- Ghost piece
- Increasing speed as score increases
- Wall kick rotation system
- Level progression
- Combo and Tetris scoring
- Better randomization using the 7-bag algorithm
- Cross-platform support

---

## 📸 Gameplay

<img width="500" alt="Gameplay Screenshot" src="images/gameplay.png">

> Replace the image above with an actual screenshot from the game.

---

## 👨‍💻 Author

Developed as a C++ console game project to explore game development fundamentals, collision detection, grid-based rendering, and real-time keyboard input handling.

---

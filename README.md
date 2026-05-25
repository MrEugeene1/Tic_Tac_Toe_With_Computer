**Tic Tac Toe — Human vs Computer**

- **Description:** A simple command-line Tic Tac Toe game where a human player (`O`) plays against the computer (`X`). The computer opens by taking the center square.
- **Files:** [Tic_Tac_Toe.py](Tic_Tac_Toe.py) — main game implementation.

**Features**

- **Turn-based play:** Human plays `O` and the computer plays `X`.
- **Console UI:** Clear ASCII board rendering after each move.
- **Randomized computer moves:** After the opening center move, the computer chooses a random available square.

**Requirements**

- **Python:** Tested on Python 3.8+ (no external packages required).

**How to run**

- Open a terminal in the project folder and run:

```bash
python Tic_Tac_Toe.py
```

**Gameplay**

- When prompted, enter a number from `1` to `9` to place your `O` on the corresponding square.
- Board position mapping (number → square):

```
1 | 2 | 3
--+---+--
4 | 5 | 6
--+---+--
7 | 8 | 9
```

- The computer plays first and places `X` at the center (position `5`) on startup.

**Notes & Known Issues**

- **Single-player only:** The game supports a human vs computer match only.
- **Startup message:** The script currently prints `Player 1 is X and Player 2 is O`; this may be confusing — the human is `O` and the computer is `X`.
- **Indentation mix:** The source uses both tabs and spaces for indentation. This may raise `IndentationError` on some interpreters — normalize to 4 spaces.
- **Computer strategy is simple:** After the initial center move the computer chooses randomly from available squares. This is functional but not optimal.

**Suggested Improvements**

- Normalize indentation and adopt PEP 8 naming (e.g., `my_board` instead of `my_Board`).
- Improve prompts and error messages for user input.
- Optionally add a stronger AI (Minimax) as a `--hard` mode.

**Author & Contribution**

- Maintained by the repository owner. To modify the game, edit [Tic_Tac_Toe.py](Tic_Tac_Toe.py) and run the script again.

**License**

- No license specified. Add a `LICENSE` file if you want to permit reuse.

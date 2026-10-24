# Typing Speed Test

A Python terminal app for timed typing tests and untimed practice. Built with Rich; scores and settings stay in local JSON files.

![Typing test demo](demo/demo.gif)

## Run

Use Python 3.11 or later in an interactive terminal.

```bash
git clone https://github.com/Pranav-Teja-Aluvala/Typing-Speed-Test.git
cd Typing-Speed-Test
python -m pip install -r requirements.txt
python main.py
```

## What it does

- Timed tests of 15, 30, 60 or 120 seconds.
- Easy, medium, hard and quote-based passages.
- Live speed, accuracy and mistake counts, with a result summary.
- Untimed practice that does not save leaderboard scores or history.
- Local leaderboard, test history, themes and saved preferences.

Backspace corrects the current text; the mistake counter still records the original error. Press Escape to end a session early.

## Code map

| File | Responsibility |
| --- | --- |
| `src/typing.py` | Keystrokes, timing and scoring |
| `src/game.py` | Menus and session flow |
| `src/ui.py` | Rich interface |
| `src/paragraphs.py` | Passage selection |
| `src/leaderboard.py`, `src/statistics.py` | Saved results |
| `src/utils.py` | JSON storage and keyboard input |

The app saves to `data/` inside the project folder. The repository includes sample history and leaderboard entries; use Settings to reset them for a fresh start. Windows and POSIX keyboard handlers are included, but terminal behavior can vary.

[MIT license](LICENSE)


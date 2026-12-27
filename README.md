# Arrow-way

**Arrow-way is a small 2D platformer written in Python with Pygame: the player crosses three levels, jumps over obstacles and avoids enemies.**

![Python](https://img.shields.io/badge/python-3-blue)
![Pygame](https://img.shields.io/badge/game-Pygame-green)
![License: MIT](https://img.shields.io/badge/license-MIT-green)

![Arrow-way](assets/social-preview.png)

The game ships in [pythonProject.zip](pythonProject.zip): the archive contains `main.py`, sprites, sounds and the application icon.

## Contents

- [Installation](#installation)
- [Usage](#usage)
- [License](#license)

## Installation

Requires Python 3 and Pygame.

```powershell
git clone https://github.com/NotAFatalist/Arrow-way.git
cd Arrow-way
python -m pip install pygame
Expand-Archive -Path pythonProject.zip -DestinationPath pythonProject
cd pythonProject
python main.py
```

On Linux or macOS, unpack `pythonProject.zip` with any archive tool and run `python main.py` from the extracted `pythonProject` directory. The game needs the `image/` folder next to `main.py`; do not move the script out of the extracted project.

## Usage

Start the game with `python main.py` from the extracted `pythonProject` directory and use the keyboard:

| Key | Action |
|---|---|
| Left arrow | Move left |
| Right arrow | Move right |
| Space | Jump |

The window opens at 1920×1000. If the game window is too large for the screen, change the `pygame.display.set_mode((1920, 1000))` call in `main.py` to a smaller size.

## License

MIT — see [LICENSE](LICENSE).

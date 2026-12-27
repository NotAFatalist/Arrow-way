# AGENTS.md — how to work in this repository

A small 2D platformer written in Python with Pygame: three levels, jumping and enemies.

## Quick start

```bash
git clone https://github.com/NotAFatalist/Arrow-way.git
cd Arrow-way
python -m pip install pygame
python main.py   # from the extracted pythonProject directory
```

Run `python main.py   # from the extracted pythonProject directory` to start the project.

## Checks

python -m compileall -q .

The command must exit `0`. A check that examined nothing is not a pass.

## Rules

1. Keep changes small; one commit, one reason.
2. Do not invent facts, versions or numbers: take them from a command or a file.
3. No secrets, machine paths or personal data: use placeholders.
4. Text files are UTF-8 without BOM and use LF line endings.
5. Update [README.md](README.md) and [CHANGELOG.md](CHANGELOG.md) when behaviour or usage changes.

## Do not

- Commit API keys, tokens or local absolute paths.
- Rewrite unrelated code or delete existing material without a reason.
- Rename the default branch.

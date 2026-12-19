# Setup notes

- Windows and Linux are both supported. On Windows, install the Microsoft C++ Build Tools first if `pip` fails to build a dependency.
- `opensmile` and `silero-vad` are only needed for the `audio` extra. The escalation rules and their tests run with the base install.
- Settings live in `config/`. Every key is optional; defaults are in `src/air/audio/config.py` and `src/air/safety/config.py`.
- Put local test audio in `data/` (git-ignored).

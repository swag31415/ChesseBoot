# ChesseBoot

A pretty decent chess bot that can recognize and play chess games on PC.

The repo holds three independent implementations, each with its own toolchain and history:

| Folder | Language | Status | Run |
| --- | --- | --- | --- |
| [`python/`](python/) | Python | Current (2023–2025) | `cd python && python chess_bot.py` |
| [`java/`](java/) | Java / Gradle | 2019, hotkey-driven | `cd java && ./gradlew run` |
| [`nim/`](nim/) | Nim | 2020, experimental | `cd nim && nimble run chessbot` |

The Java and Nim versions previously lived on the `HiddenVersion` and `NimVersion` branches.

## License
[MIT](https://choosealicense.com/licenses/mit/)

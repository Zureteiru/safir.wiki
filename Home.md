**Safir** is a Japanese pop-up dictionary for visual novels on the Nintendo Switch. It is a Tesla overlay: press **ZL+ZR** in a game, and it reads the Japanese text on screen and lets you look up every word in JMdict. Everything runs on the console itself, with no PC, phone or internet connection.

> [!IMPORTANT]
> **Safir does nothing until you press ZL+ZR inside a game.** Opening it from the overlay menu only loads it. Go back to your game, then press **ZL+ZR** to scan the screen.

## Pages

- [[Installation]]: requirements, overlay memory, and how to put Safir on the SD card.
- [[Controls]]: every button, and the two-finger touch scan.
- [[Settings]]: `config.ini` keys and per-game scan areas.
- [[Known Issues]]: current problems and how to work around them.
- [[How It Works]]: the scan, OCR and lookup pipeline.
- [[Building from Source]]: Docker build and repository layout.
- [[Licences and Credits]]

## Status

v0.3, early and rough. It works well on many visual novels, but it misreads or misses text in some games. Read [[Known Issues]] before you install it.

Nearly all of Safir's code, scripts and documentation were written by **Claude** (Anthropic's AI model, through Claude Code), directed and tested on real hardware by a human. It has been tested on one console and checked with automated tests, but it hasn't had a thorough human code review. Use it at your own risk.

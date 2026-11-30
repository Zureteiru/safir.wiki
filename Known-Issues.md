These are real, current problems. Please report others in [Issues](https://github.com/Zureteiru/safir/issues), and attach `sdmc:/switch/safir/events.log`.

- **"Safir does nothing."** Opening Safir from the overlay menu only loads it. Go back to the game and press **ZL+ZR** to scan.
- **Some text is still missed or misread,** especially small text over busy artwork and unusual message boxes. v0.2's trained line finder (textspot8) fixes the cases tested so far, but it's new on the Switch. If it does worse in a game, `line_finder=classic` brings back the old finder.
- **Reopening with ZL+ZR can show the previous scan's text.** The system's screenshot service sometimes returns an old picture, for example on the first scan after switching games. If it happens, press **Y** to rescan, and please send `events.log`.
- **Horizontal text only.** Vertical (tategaki) text isn't supported.
- **Per-game textboxes need the game's title ID.** Since v0.3 Safir reads it every time it opens. If no game is detected, it scans the full screen, which works for most games.
- **At 4 MB with a wide popup, `auto` may still choose the Small model,** which makes about twice as many mistakes as Normal. `share_popup_memory=1` or a narrower `popup_width` leaves room for Normal.
- **Memory is tight at 4 MB.** Very wide popups combined with the Normal model can run out of memory. Safir reports it instead of crashing, and lowering `popup_width` helps.
- **English meanings only** (JMdict). No pitch accent and no custom dictionaries yet. The Jiten frequency list only sorts the results; ranks aren't shown.
- **Tested on one console and a handful of games.** Expect rough edges on other setups.
- **Furigana is dropped, not read.** Since v0.3, ruby text over kanji is removed; it is not used for readings, and some may still be read as noise.

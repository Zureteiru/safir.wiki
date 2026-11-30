These are real, current problems. Please report others in [Issues](https://github.com/Zureteiru/safir/issues), and attach `sdmc:/switch/safir/events.log`.

- **"Safir does nothing."** Opening Safir from the overlay menu only loads it. Go back to the game and press **ZL+ZR** to scan.
- **Some text is still missed or misread,** especially small text over busy artwork and unusual message boxes. v0.2's trained line finder (textspot8) fixes the cases tested so far, but it's new on the Switch. If it does worse in a game, `line_finder=classic` brings back the old finder.
- **Reopening with ZL+ZR sometimes showed the previous scan's text.** The cause was the system's screenshot service returning an old picture, for example on the first scan after switching games. v0.2 retakes an identical screenshot from another screen layer; whether that always gets a fresh picture is still being checked. If it happens, press **Y** to rescan, and please send `events.log`.
- **Horizontal text only.** Vertical (tategaki) text isn't supported.
- **Per-game regions (`games.ini`) may not apply.** The running game's title ID isn't always detected. The overlay then scans the full screen, which works for most games.
- **At 4 MB with a wide popup, `auto` may still choose the Small model,** which makes about twice as many mistakes as Normal. `share_popup_memory=1` or a narrower `popup_width` leaves room for Normal.
- **Memory is tight at 4 MB.** Very wide popups combined with the Normal model can run out of memory. Safir reports it instead of crashing, and lowering `popup_width` helps.
- **English meanings only** (JMdict). No pitch accent and no custom dictionaries yet. The Jiten frequency list only sorts the results; ranks aren't shown.
- **Tested on one console and a handful of games.** Expect rough edges on other setups.
- **No furigana handling.** Ruby text above a line can be read as noise or skipped.

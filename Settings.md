Press **X** in Safir to open the Settings screen. Every change is written to `sdmc:/config/safir/config.ini` at once, so you don't need to edit the file. Editing it by hand also works, but keys Safir doesn't know are not kept.

## Settings screen rows

| Row | What it does |
|---|---|
| **Game … textbox** | Shows this game's scan area: a saved box, or the full screen. |
| **Find the textbox on this screen** | Scans the full screen and suggests a box around the text. **A** in the editor saves it. |
| **Set the textbox by hand** | Opens the textbox editor (see [[Controls#textbox-editor]]). |
| **Reset this game** | Forgets this game's box; the full screen is scanned again. |
| **Instant scan** | Reads new text in the background while Safir is hidden, so opening it shows the words at once. |
| **OCR model** | Auto, Small or Normal. Takes effect the next time Safir starts. |
| **Two-finger touch scans** | On or off. |
| **Keep screenshots** | Keeps each scan's screenshot for bug reports. |
| **Anki PC** | **A** looks for a PC running AnkiConnect on your network; **←→** picks one if several are found. |
| **Anki deck** | **A** loads Anki's deck list; **←→** picks a deck. |
| **Note type** | **A** loads the list; **←→** picks one. Its first two fields get the card's front and back. |

## config.ini keys

| Key | Values | Default | Meaning |
|---|---|---|---|
| `scan_combo` | button names joined by `+` (`L R ZL ZR LS RS DUP DDOWN DLEFT DRIGHT A B X Y MINUS PLUS`) | `ZL+ZR` | Buttons that open Safir and scan. Only in the file, not on the Settings screen. |
| `popup_width` | `auto` or `480`–`1024` | `auto` | Popup width in pixels. `auto` picks the widest that fits in memory. |
| `ocr_model` | `auto`, `small`, `normal` | `auto` | `auto` uses Normal when memory allows, else Small. `normal` forces it, and the popup gets narrower. |
| `share_popup_memory` | `0`, `1` | `0` | **Experimental.** `1` lets the OCR model use the popup's memory during a scan instead of its own, which saves 0.4–0.7 MB. The popup is hidden while scanning. |
| `line_finder` | `textspot8`, `classic` | `textspot8` | `textspot8` is the trained spotter; `classic` is the older hand-tuned finder. |
| `touch_scan` | `0`, `1` | `1` | `1`: touching the screen with two fingers also opens Safir and scans. |
| `save_scans` | `0`, `1` | `0` | Keeps each scan's screenshot as `scan_1.jpg`…`scan_4.jpg` in `sdmc:/switch/safir/`, useful for bug reports. |
| `instant_scan` | `0`, `1` | `0` | `1`: instant scans (see above). Uses about 110 KB and some battery. |
| `anki_host` | address of the Anki PC | empty | Set by **Anki PC** in Settings. |
| `anki_deck`, `anki_model` | names from Anki | | Deck and note type for new cards. |
| `anki_front`, `anki_back` | field names | | The note type's fields that get the word and its meaning. |
| `anki_key` | text | empty | AnkiConnect's API key, if you set one. |

## Anki

Safir adds cards through the [AnkiConnect](https://ankiweb.net/shared/info/2055492159) add-on in Anki on your PC. The Switch and the PC must be on the same network.

1. In Anki, open AnkiConnect's config and set `"webBindAddress": "0.0.0.0"`, so the Switch can reach it. Restart Anki.
2. In Safir, press **X**, go to **Anki PC** and press **A**. Then pick the deck and the note type.
3. In the popup, press **−** to add the selected word as a card.

## Per-game scan area

The textbox rows above save the area in `sdmc:/config/safir/games.ini`. You can also write it by hand:

```ini
[0100XXXXXXXXXXXX]
x=100
y=500
w=1080
h=200
```

See also the per-game regions entry in [[Known Issues]].

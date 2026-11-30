Safir reads its settings from `sdmc:/config/safir/config.ini`.

| Key | Values | Default | Meaning |
|---|---|---|---|
| `scan_combo` | button names joined by `+` (`L R ZL ZR LS RS DUP DDOWN DLEFT DRIGHT A B X Y MINUS PLUS`) | `ZL+ZR` | Buttons that open Safir and scan |
| `popup_width` | `auto` or `480`–`1024` | `auto` | Popup width in pixels. `auto` picks the widest that fits in memory. |
| `ocr_model` | `auto`, `small`, `normal` | `auto` | `auto` uses Normal when memory allows, else Small. `normal` forces it, and the popup gets narrower. |
| `touch_scan` | `0`, `1` | `1` | `1`: touching the screen with two fingers also opens Safir and scans. |
| `line_finder` | `textspot8`, `classic` | `textspot8` | `textspot8` is the trained spotter; `classic` is the older hand-tuned finder. |
| `share_popup_memory` | `0`, `1` | `0` | **Experimental.** `1` lets the OCR model use the popup's memory during a scan instead of its own, which saves 0.4–0.7 MB. The popup is hidden while scanning. |
| `save_scans` | `0`, `1` | `0` | Keeps each scan's screenshot as `scan_1.jpg`…`scan_4.jpg` in `sdmc:/switch/safir/`, useful for bug reports. |

## Per-game scan area

`sdmc:/config/safir/games.ini` can limit scanning to one part of the screen for a game:

```ini
[0100XXXXXXXXXXXX]
x=100
y=500
w=1080
h=200
```

See also the per-game regions entry in [[Known Issues]].

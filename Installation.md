## Requirements

- A Switch running **Atmosphère** custom firmware. It was tested on firmware 21.0.0.
- **[nx-ovlloader](https://github.com/WerWolv/nx-ovlloader)** with a Tesla menu, or **[Ultrahand Overlay](https://github.com/ppkantorski/Ultrahand-Overlay)**.
- **Overlay memory (nx-ovlloader heap):**
  - **4 MB:** works. Since v0.2 the Normal model needs about 0.7 MB instead of 1.2 MB, so `auto` can pick it at 4 MB when the popup leaves room; otherwise it uses Small.
  - **6 MB (recommended):** Normal and the widest popup always fit. You can set this in Ultrahand.
- About 30 MB free on the SD card, mostly for the 25 MB dictionary.

## Install

1. Download `safir-v0.3-sd.zip` from the [Releases](https://github.com/Zureteiru/safir/releases) page.
2. Unzip it onto the **root of your SD card**, so these files land in place:
   ```
   config/safir/config.ini
   switch/.overlays/safir.ovl
   switch/safir/dict.bin
   switch/safir/VOCR6.2_S_w8.vocr
   switch/safir/VOCR6.2_N_w8g2.vocr
   switch/safir/textspot8_t64n8c16_w8.vtsp
   ```
3. Restart the console, or reload overlays. "Safir" now appears in your overlay menu.
4. Open it once from the menu. This only loads Safir.
5. **Go back to your game and press ZL+ZR.** This is the step most people miss: Safir scans the screen only when you press ZL+ZR inside a game.

If your game uses ZL+ZR itself, change `scan_combo` in [[Settings]], or touch the screen with two fingers in handheld mode (see [[Controls]]).

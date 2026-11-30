You need Docker (it provides the devkitPro Switch toolchain) and Python 3.

```bash
python tools/fetch_assets.py   # OCR models, JMdict and the Jiten frequency list into .cache/
```

On Windows, build the overlay and the SD-card layout with:

```powershell
powershell -ExecutionPolicy Bypass -File .\build_switch.ps1
```

Without PowerShell, run the same two Docker steps by hand:

```bash
docker build -f Dockerfile.switch -t safir .
docker run --rm -v "$(pwd)/dist:/dist" safir
```

The output goes to `dist/` (`safir.ovl`, `dict.bin`, the models) and, with the PowerShell script, to `sd_package/` (ready to copy to the SD card).

## Repository layout

- `core/`: OCR, dictionary and layout code, plain C/C++;
- `switch/`: the overlay itself;
- `libs/`: vendored vita-vn-ocr runtime, libtesla and picojpeg;
- `tools/`: asset download, dictionary packer, memory-budget check, SD packaging.

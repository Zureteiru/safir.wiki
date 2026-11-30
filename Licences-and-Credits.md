- **Safir** is released under the **GNU GPL v3** ([LICENSE](https://github.com/Zureteiru/safir/blob/main/LICENSE)), because it links the GPLv3 vita-vn-ocr runtime.
- **[vita-vn-ocr](https://github.com/bee-san/vita-vn-ocr)** by bee-san provides the recognizer and text-spotter runtime (`libs/vocr`, GPLv3), the **VOCR6.2 OCR models** and the **textspot8 spotter model** (release v0.3.10-textspot8.1). The models are licensed for **non-commercial use only**, because of their training data. See the attribution files in its releases. Safir's copy of `vocr.c` adds one marked change, streaming the output layer from the file; the other runtime files are unmodified.
- **[libtesla](https://github.com/WerWolv/libtesla)** (GPLv2 or later; a modified copy is in `libs/libtesla`).
- **[picojpeg](https://github.com/richgel999/picojpeg)** by Rich Geldreich (public domain; modified copy in `libs/picojpeg`).
- **[JMdict](https://www.edrdg.org/wiki/index.php/JMdict-EDICT_Dictionary_Project)** by the Electronic Dictionary Research and Development Group, **CC BY-SA 4.0**. It's converted from the [jmdict-yomitan](https://github.com/yomidevs/jmdict-yomitan) export. `dict.bin` is a derived work under the same licence.
- **[Jiten](https://jiten.moe)** frequency list (`jiten_freq_global.zip`), **CC BY-SA 4.0**. `dict.bin` uses its ranks to order the results.
- **Deinflection rules** come from [Yomitan](https://github.com/yomidevs/yomitan)'s `japanese-transforms.js` (GPLv3), as [hoshidicts](https://github.com/Manhhao/hoshidicts) (GPLv3) builds them. They're in `core/dict/safir_deinflect_rules.h`.

Safir isn't affiliated with Nintendo or any game publisher.

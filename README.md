# PracPiano

A piano practice app in one page: https://abdel767.github.io/pracpiano/

It talks to a digital piano over USB. On a computer or an Android phone, open it in Chrome or Edge. On an iPad, open it in the free [MIDIWeb](https://apps.apple.com/us/app/midiweb-browser/id6757226617) browser. Practice history stays on the device.

`reader/reader.js` points to the PDF reader in `next/reader`, which both pages share.

## Credits

Piano sound: Salamander Grand Piano V3 by Alexander Holm, [CC BY 3.0](https://creativecommons.org/licenses/by/3.0/), shortened and converted to mono. Notation: VexFlow (MIT) for exercises, and OpenSheetMusicDisplay 3.0 (BSD 3-Clause) for scores, which holds VexFlow 1.2 (MIT), JSZip (MIT) and typescript-collections (MIT). Reading a PDF uses homr (https://github.com/liebharc/homr), licensed under AGPL-3.0, and the homr model weights by the homr contributors, licensed under CC BY-SA 4.0. It runs with PDF.js, OpenCV (Apache 2.0), ONNX Runtime (MIT), Pyodide (MPL 2.0), NumPy (BSD) and Pillow (MIT-CMU). The reader is a separate part under AGPL-3.0, and its code is in `next/reader/source.zip`. No score comes with the app. Typefaces: Atkinson Hyperlegible Next, Libertinus Serif, Noto Music and Noto Sans Symbols (SIL Open Font License).

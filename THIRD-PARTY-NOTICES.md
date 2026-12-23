# Third-party notices

Mixting is built on other people's work. This file lists the libraries, models and fonts that ship with it or load with it, and the license each one comes under.

Mixting itself is covered by [LICENSE.md](LICENSE.md). That license doesn't apply to anything listed here. Each item below stays under its own license.

## Libraries

These are bundled into the site.

| Library | Version | License | Copyright |
| --- | --- | --- | --- |
| [React](https://github.com/facebook/react) (`react`, `react-dom`, `scheduler`) | 18.3.1 | MIT | Copyright (c) Facebook, Inc. and its affiliates. |
| [use-sync-external-store](https://github.com/facebook/react) | 1.2.2 | MIT | Copyright (c) Facebook, Inc. and its affiliates. |
| [dnd kit](https://github.com/clauderic/dnd-kit) (`@dnd-kit/core`, `sortable`, `utilities`, `accessibility`) | 6.1.0 | MIT | Copyright (c) 2021, Claudéric Demers |
| [Zustand](https://github.com/pmndrs/zustand) | 4.5.5 | MIT | Copyright (c) 2019 Paul Henschel |
| [gifenc](https://github.com/mattdesl/gifenc) | 1.0.3 | MIT | Copyright (c) 2017 Matt DesLauriers |
| [Marked](https://github.com/markedjs/marked) | 12.0.2 | MIT | Copyright (c) 2018+, MarkedJS. Copyright (c) 2011-2018, Christopher Jeffrey. |
| [tslib](https://github.com/Microsoft/tslib) | 2.9.1 | 0BSD | Copyright (c) Microsoft Corporation. |
| [MediaPipe Tasks Vision](https://github.com/google-ai-edge/mediapipe) (`@mediapipe/tasks-vision`) | 1.5.0 | Apache 2.0 | The MediaPipe Authors |

## Models

Cut Out and Face Morph run on models published by Google for MediaPipe. The model files are served from the site and run on your device.

| Model | File | Used for | License |
| --- | --- | --- | --- |
| Selfie segmenter | `selfie_segmenter.tflite` | Cut Out | Apache 2.0 |
| DeepLab v3 | `deeplab_v3.tflite` | Cut Out | Apache 2.0 |
| Face landmarker | `face_landmarker.task` | Face Morph | Apache 2.0 |

## Fonts

The fonts load from Google Fonts. They aren't bundled with the site.

| Font | License |
| --- | --- |
| [Anton](https://fonts.google.com/specimen/Anton) | SIL Open Font License 1.1 |
| [Archivo](https://fonts.google.com/specimen/Archivo) | SIL Open Font License 1.1 |
| [DM Sans](https://fonts.google.com/specimen/DM+Sans) | SIL Open Font License 1.1 |
| [Unbounded](https://fonts.google.com/specimen/Unbounded) | SIL Open Font License 1.1 |
| [JetBrains Mono](https://fonts.google.com/specimen/JetBrains+Mono) | SIL Open Font License 1.1 |

## License texts

### MIT License

This text applies to every library marked MIT above, each with its own copyright line from the table.

```
Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```

### 0BSD (tslib)

```
Permission to use, copy, modify, and/or distribute this software for any
purpose with or without fee is hereby granted.

THE SOFTWARE IS PROVIDED "AS IS" AND THE AUTHOR DISCLAIMS ALL WARRANTIES WITH
REGARD TO THIS SOFTWARE INCLUDING ALL IMPLIED WARRANTIES OF MERCHANTABILITY
AND FITNESS. IN NO EVENT SHALL THE AUTHOR BE LIABLE FOR ANY SPECIAL, DIRECT,
INDIRECT, OR CONSEQUENTIAL DAMAGES OR ANY DAMAGES WHATSOEVER RESULTING FROM
LOSS OF USE, DATA OR PROFITS, WHETHER IN AN ACTION OF CONTRACT, NEGLIGENCE OR
OTHER TORTIOUS ACTION, ARISING OUT OF OR IN CONNECTION WITH THE USE OR
PERFORMANCE OF THIS SOFTWARE.
```

### Apache License 2.0 (MediaPipe)

The full text, as shipped with MediaPipe, is in [licenses/MediaPipe-LICENSE.txt](licenses/MediaPipe-LICENSE.txt).

MediaPipe also ships a NOTICE file that lists the open-source code inside it. A copy is in [licenses/MediaPipe-NOTICE.txt](licenses/MediaPipe-NOTICE.txt).

### SIL Open Font License 1.1 (fonts)

The full text is at [openfontlicense.org](https://openfontlicense.org/open-font-license-official-text/).

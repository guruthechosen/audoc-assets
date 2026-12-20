# Audoc assets

Voice model archives that the Audoc app downloads when a listener asks for them.

Each file is an unmodified copy of a release asset published by the [sherpa-onnx](https://github.com/k2-fsa/sherpa-onnx/releases/tag/tts-models) project. They are kept here so the app can still offer them if the original copies move or are removed. The app checks every download against the SHA-256 below and rejects any file that does not match.

## Release `voices-v1`

| File | Bytes | SHA-256 | Model license |
| --- | --- | --- | --- |
| `sherpa-onnx-supertonic-3-tts-int8-2026-05-11.tar.bz2` | 128,774,318 | `82fa96f91c4ef8abaae3a14a3f4153facf88bed821d1f7331cec2700f432c427` | BigScience Open RAIL-M (Supertone Inc.) |
| `vits-piper-zh_CN-chaowen-medium.tar.bz2` | 60,443,846 | `1b69bdcf10bb6331c7f8a7591940febeb175c6bb86caa3802d96531f8e4ad211` | Piper voice; training dataset CC0 |
| `kokoro-en-v0_19.tar.bz2` | 319,625,534 | `912804855a04745fa77a30be545b3f9a5d15c4d66db00b88cbcd4921df605ac7` | Apache 2.0 |

## Licenses

- **Supertonic 3** is licensed by Supertone Inc. under the BigScience Open RAIL-M License, copied in [`licenses/SUPERTONIC-3-OpenRAIL-M.txt`](licenses/SUPERTONIC-3-OpenRAIL-M.txt). The model and its derivatives are subject to the use-based restrictions in paragraph 5 and Attachment A of that license, and anyone who downloads or uses this file must follow them. The int8 ONNX conversion was made by the sherpa-onnx project. The original model is at <https://huggingface.co/Supertone/supertonic-3>.
- **Kokoro** is licensed under Apache 2.0, copied in [`licenses/KOKORO-Apache-2.0.txt`](licenses/KOKORO-Apache-2.0.txt).
- **Chaowen** is a Piper voice. Its model card, copied in [`licenses/CHAOWEN-MODEL_CARD.txt`](licenses/CHAOWEN-MODEL_CARD.txt), lists the training dataset as CC0.
- The sherpa-onnx project packaged these archives and is licensed under Apache 2.0.

Each archive also contains the license or model card it was published with.

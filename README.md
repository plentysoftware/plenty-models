# Plenty models

Model files that Plenty apps download once, on first use, instead of carrying them in every APK. Each app pins every file by size and SHA-256 and deletes anything that doesn't match.

## ocrs-1: reading text from a photo

Used by Plenty Talk's business card and sign scanner (and any app using Plenty Core's `plenty-ocr`).

| File | Bytes | SHA-256 |
|---|---|---|
| text-detection.onnx | 2,499,479 | a917b23dbd9524b465df7e922641b3ff2981623df4ded5a0234004ef2fee7cfe |
| text-recognition.onnx | 9,713,177 | 86c145c2edb96c8caed5b1ebb8f44d706408922211451c309c625157dd6061c5 |

Ocrs models (https://github.com/robertknight/ocrs-models), trained on the HierText dataset by Google Research. Licensed under CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/). The files here are unchanged copies.

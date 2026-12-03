# Takror — model files

Files the Takror app downloads once to check Quran recitation on the phone, offline.

## tarteel/

| File | What it is |
|---|---|
| `ggml-tarteel-base-q8_0.bin` | [tarteel-ai/whisper-base-ar-quran](https://huggingface.co/tarteel-ai/whisper-base-ar-quran) converted to whisper.cpp (ggml) format and quantized to q8_0 |
| `ggml-tarteel-base-encoder.mlmodelc/` | The same model's encoder compiled for Core ML (Apple Neural Engine) |
| `manifest.json` | Version and file list the app reads |

### Changes from the original model

- Converted with whisper.cpp `convert-h5-to-ggml.py` and quantized with `whisper-quantize` (q8_0).
- The header's `n_text_ctx` was set to 448 to match the decoder weights. The original config said 1024, and whisper.cpp refused to load the model.
- The encoder was converted with whisper.cpp `convert-h5-to-coreml.py` and compiled with `xcrun coremlc`.

## License

The original model, tarteel-ai/whisper-base-ar-quran, is released under the Apache License 2.0; see `LICENSE`. These files are derived from it, and the changes are listed above.

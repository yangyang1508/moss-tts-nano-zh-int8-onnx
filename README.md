# MOSS-TTS-Nano 100M — int8 ONNX (Mandarin voices for PaperHear)

A modified copy of [OpenMOSS-Team/MOSS-TTS-Nano-100M-ONNX](https://huggingface.co/OpenMOSS-Team/MOSS-TTS-Nano-100M-ONNX)
at revision `f52645cb467506d8e18e746ddd59482685b74e58`, by MOSI.AI and the OpenMOSS team, licensed under
**Apache-2.0** (see [`LICENSE`](LICENSE)). The model files are attached to the
[`v1` release](../../releases/tag/v1).

## What was changed

- `moss_tts_prefill.onnx`, `moss_tts_decode_step.onnx` and `moss_tts_local_fixed_sampled_frame.onnx` were
  quantised to int8 with ONNX Runtime `quantize_dynamic` (QInt8, per-channel, `MatMul` and `Gather`).
- The weights `prefill` and `decode_step` share are stored once in `moss_tts_global.data`; the local
  decoder's weights are in `moss_tts_local.data`. Graphs, inputs and outputs are otherwise unchanged.
- 642 MB became 197.8 MB.

Use with the upstream codec [MOSS-Audio-Tokenizer-Nano-ONNX](https://huggingface.co/OpenMOSS-Team/MOSS-Audio-Tokenizer-Nano-ONNX)
and the upstream `tokenizer.model`.

| File | Bytes | SHA-256 |
|---|---:|---|
| moss_tts_prefill.onnx | 499,611 | 6cc7911a519562140ed62f89fbba036d80f28bc0542b31b465735ea40889fb32 |
| moss_tts_decode_step.onnx | 511,282 | 2eefc22eddcceee3be1d1ed34427950cf438f1625de7e3fcc5a65c11799c8958 |
| moss_tts_local_fixed_sampled_frame.onnx | 747,234 | 72994353d194b08e24ecf30eec210345fbf533616c8f9e4396fb7779bd5e8fdb |
| moss_tts_global.data | 110,849,280 | fb3a6ce82a1130798a725309c71e0097487d35d78a9609bf443387f657f2a764 |
| moss_tts_local.data | 85,156,096 | e17d88630a470271524003d5addeac53e1ece37ec990afbb2cefb00c1797e598 |

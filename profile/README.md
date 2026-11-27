# DRM HSE

Open-source Rust systems, compact local speech synthesis, and hardware-measured engineering by **Mike Chumba** ([drmhse.com](https://www.drmhse.com)).

Field notes, benchmarks, postmortems, and narrated audio editions live at **[drmhse.com](https://www.drmhse.com)**. Released model weights and papers live on **[Hugging Face](https://huggingface.co/drmhse)**.

---

### Released Models & Weights (Hugging Face)

| Model | Focus | Summary |
|---|---|---|
| [`drmhse/nano-edge-tts`](https://huggingface.co/drmhse/nano-edge-tts) | Speech / DSP | 1.75M-parameter harmonic-plus-noise decoder for Kokoro-82M running 33x faster on one CPU thread using frame-rate networks and inverse STFTs (weights and paper released). |
| [`drmhse/qwen3-tts-swahili`](https://huggingface.co/drmhse/qwen3-tts-swahili) | Swahili TTS | Local Swahili speech synthesis fine-tune built on Qwen3-TTS. |
| [`drmhse/compressed-kokoro`](https://huggingface.co/drmhse/compressed-kokoro) | Distillation | Pruning and distillation experiments on Kokoro-82M's 53.3M-parameter decoder. |

### Open-Source Systems

- **[`AuthOS`](https://github.com/drmhse/AuthOS)** — Self-hosted multi-tenant SSO in Rust and SQLite with TypeScript SDKs and framework adapters.
- **[`cargo-turbo`](https://github.com/drmhse/cargo-turbo)** & **[`rust-performance`](https://github.com/drmhse/rust-performance)** — Measurement harnesses and tooling cutting cold `cargo check` latency on `rust-analyzer` from 23.77s to 0.47s.
- **[`paddle-paddle-v6-ocr-rust`](https://github.com/drmhse/paddle-paddle-v6-ocr-rust)** — Cross-platform PP-OCRv6 text detection and recognition server powered by pure-Rust `tract` ONNX inference.
- **[`dream-tts`](https://github.com/drmhse/dream-tts)** & **[`tts-funaudio-cozyvoice3`](https://github.com/drmhse/tts-funaudio-cozyvoice3)** — Local text-to-speech engines and Apple Silicon MLX/PyTorch services.
- **[`ai-code-terminal`](https://github.com/drmhse/ai-code-terminal)** — Mobile-first AI code terminal (ACT) for running development workflows and reviewing diffs from phones, tablets, or desktops.
- **[`dream-fit`](https://github.com/drmhse/dream-fit)** — Wear OS to iOS bridge connecting a Pixel Watch to an iPhone over an encrypted BLE GATT link with HealthKit sync.

---

**Links:** [drmhse.com](https://www.drmhse.com) · [Hugging Face](https://huggingface.co/drmhse) · [X (@drmhse)](https://x.com/drmhse) · [Email](mailto:info@drmhse.com)

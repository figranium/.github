<div align="center">
  <a href="https://figranium.dev">
    <img src="https://cdn-uploads.huggingface.co/production/uploads/6a39ee0cab29916be1ab61d3/j4RrMeDAsO_CmT5sVAMxp.png" alt="Figranium" width="600">
  </a>

  **Accurate, hyperlight autonomous browser and UI automation.**

  <p>
    <a href="https://figranium.dev"><strong>Website</strong></a>
    &nbsp;&nbsp;·&nbsp;&nbsp;
    <a href="https://huggingface.co/figranium"><strong>Hugging Face</strong></a>
    &nbsp;&nbsp;·&nbsp;&nbsp;
    <a href="https://community.figranium.dev"><strong>Community</strong></a>
  </p>
</div>

Figranium builds open-source browser automation infrastructure, standalone CLI agent tooling, and compact open-weight UI grounding models designed for fast, deterministic, self-hosted execution without heavy multimodal VLM overhead.

## Projects

* **[Figranium](https://github.com/figranium/figranium)** — Open-source, GPL-licensed, self-hosted browser automation platform built on Playwright and Docker for accurate, hyperlight autonomous web execution.
* **[Folate](https://github.com/figranium/folate)** (`Apache-2.0`) — Lightweight, CPU-efficient neural DOM element ranker (`110M` ELECTRA-base cross-encoder, ~107 MB INT8 ONNX) for zero-hallucination single-step web UI grounding (`click`, `type`, `select`, `hover`) via `onnxruntime`. Includes a browser-native WebGPU/WASM demo on [Hugging Face Spaces](https://huggingface.co/spaces/figranium/folate-demo).
* **[Frowse](https://github.com/figranium/frowse)** — Standalone CLI browser automation tool powered by Folate that serves as a drop-in replacement for `agent-browser` and reduces agent context token usage by 54%–91%.
* **[Fiptcha](https://github.com/figranium/fiptcha)** (`Apache-2.0`) — Local, CPU-efficient vision-language CAPTCHA solver (`Florence-2-base-ft`, ~431 MB INT8 ONNX) supporting `<OCR>` and `<CAPTION_TO_PHRASE_GROUNDING>` across distorted text, slider puzzles, drag-end targets, image rotations, icon/text clicks, and visual reasoning challenges.
* **[AndroidFolate](https://github.com/figranium/androidfolate)** *(Development deferred; no fixed release timeframe, `Apache-2.0`)* — On-device neural UI element ranker (`335M` ELECTRA-large, ~335 MB INT8 LiteRT) for multi-framework Android accessibility trees (Native Views / Jetpack Compose, React Native, Flutter, WebView) with mobile NPU acceleration and first-class desktop emulator host offloading.

## License

Each repository is distributed under its respective open-source license—see individual `LICENSE` files for details.

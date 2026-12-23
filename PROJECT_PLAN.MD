# CI Vocoder Player Build Spec

Scaffold a static web app for GitHub Pages with no server backend:

- `index.html`: Video player (`crossorigin="anonymous"`), URL bar, local file picker fallback (`<input type="file">`), prominent `Filter: ON / OFF` toggle, voiceprint lock-on dot, and preset list loaded from `./remarks.json`.
- `ci-vocoder-processor.js`: 8-channel Greenwood-spaced (150–7500 Hz) causal noise-band `AudioWorkletProcessor` with 160 Hz low-pass envelope extraction, smoothed RMS gain matching, warm bypassed filter state, and 16 kHz decimation posting 3200-sample `Float32Array` chunks.
- `matcher-worker.js`: Module Web Worker loading `onnxruntime-web` (`ort.env.wasm.numThreads = 1`) with `./models/speaker_model.onnx` and `./models/centroid.json`, a 24000-sample (1.5 s) rolling ring buffer, and hysteresis (`0.55` engage / `0.45` release).
- `scripts/build_centroid.py`: Offline Python helper using `onnxruntime` to average embeddings from `ref_clips/` into `./models/centroid.json` (L2-normalized).
- `remarks.json`: Initialized to `[]`.
- `.github/workflows/pages.yml`: GitHub Actions workflow deploying the repository root to GitHub Pages on push to `main`.

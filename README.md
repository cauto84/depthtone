# Depthtone

Colour your photos by depth, on your phone. Take or pick a photo; depth is estimated on-device and a gradient map colours each pixel by distance. People get their own gradient. Hue cycle animates the colours. Nothing is uploaded.

**Use it:** open the GitHub Pages site on your phone, then Share → Add to Home Screen (iPhone) or ⋮ → Install app (Android). After the first photo (about 39 MB of models) it works offline.

## Files

- `index.html`: the whole app (HTML, CSS, JS module)
- `sw.js`, `manifest.webmanifest`, `icons/`: home-screen app and offline cache
- `lib/`: gifenc 1.0.3 (MIT) for GIF, mp4-muxer 5.2.2 (MIT) for MP4
- `ort/`: onnxruntime-web 1.31.1 (WASM)
- `model/depth.onnx`: Depth Anything V2 Small, int8 dynamic quantised (Apache-2.0)
- `model/people.onnx`: YOLO11n-seg exported to ONNX with NMS (AGPL-3.0, Ultralytics)
- `sample.jpg`, `sample-depth.png`: scikit-image `chelsea` test image and its precomputed depth

When you change any cached file, bump `V` in `sw.js` so phones pick up the update.

## Licence notes

YOLO11 weights are AGPL-3.0, so this repository is public. Depth Anything V2 Small is Apache-2.0.

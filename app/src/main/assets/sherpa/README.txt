Place your Sherpa-ONNX Streaming Zipformer int8 model files in this folder:
- encoder-epoch-*.int8.onnx
- decoder-epoch-*.int8.onnx
- joiner-epoch-*.int8.onnx
- tokens.txt

And drop the sherpa-onnx Android AAR (sherpa-onnx-*.aar) into app/libs/.
SherpaEngine.kt automatically detects and loads them on app startup for ~15-25 ms local inference.

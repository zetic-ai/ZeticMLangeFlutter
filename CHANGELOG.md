# Changelog

## 1.15.1

Flutter v1.15.1. Uses the ZeticMLange Android and iOS SDK 1.15.1.

- Added `LLMInitOption.enableThinking` (default `false`) and `ZeticMLangeLLMModel.lastReasoning`.
- `respondStream()` with text and `run()` with `waitForNextToken()` now work on every LLM package. Media and speech still depend on `capabilities()`, and `runWithTools()` is still not available on session packages.
- When there is not enough free storage to open an LLM, creating the model fails with an `MlangeException` whose message says so. The download is kept.
- LLM sampling is greedy by default, so answers can differ from 1.13.1.

For the versions between 1.9.0 and 1.15.1, see the [pub.dev changelog](https://pub.dev/packages/zetic_mlange/changelog).

## 1.9.0

Flutter v1.9.0.

- Added LFM-VL image+text runtime APIs for supported local vision-language models.
- Added function calling APIs for LLM tool-use workflows.
- Added on-device RAG APIs for retrieval and context-grounded generation.
- Added KV state persistence APIs for saving, loading, and resetting LLM state.
- Improved model lifecycle cleanup, native handle ownership, and Flutter image-copy performance.

## 1.0.0

Flutter v1.0.

- Initial pub.dev release of the ZeticMLange Flutter SDK.
- Added Dart APIs for ZeticMLange general, Hugging Face, and LLM models.
- Added tensor-based inference APIs for Android and iOS.
- Added LLM prompt execution and token streaming APIs.
- Added model mode, quantization, target, accelerator, and cache policy options.

# Offline speech recognition models

[PromptSiM](https://prompt.stabilityinmotion.ro/) uses these models to follow a spoken script on the device. For the Android installer, visit [PromptSiM releases](https://github.com/stabilityinmotion/prompt/releases).

## Finding a model

Browse [model releases](https://github.com/stabilityinmotion/speech-models/releases) by language. Each language has its own version numbers. For example, `model-ro-1` identifies Romanian version 1. The most recent release overall may be for a different language.

| Language | Tag prefix | Model and preparation |
| --- | --- | --- |
| Romanian | model-ro- | [VorbaVine Romanian Parakeet](https://huggingface.co/VorbaVine/parakeet-ctc-110m-vv-ro), converted to ONNX and quantized to INT8 by Stability in Motion |
| English | model-en- | CTC component of [NVIDIA Parakeet](https://huggingface.co/nvidia/parakeet-tdt_ctc-110m), converted and quantized by [sherpa-onnx](https://github.com/k2-fsa/sherpa-onnx/releases/tag/asr-models) |

## Credits and licensing

Both models derive from NVIDIA Parakeet TDT-CTC 110M, developed with Suno.ai. VorbaVine adapted the tokenizer and fine-tuned the Romanian model. The model weights are licensed under [Creative Commons Attribution 4.0](https://creativecommons.org/licenses/by/4.0/). See each package’s NOTICE.txt for sources and changes. The model license applies independently of the PromptSiM application terms.

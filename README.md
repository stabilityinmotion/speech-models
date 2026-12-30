# Speech models

[PromptSiM](https://prompt.stabilityinmotion.ro/) is an Android teleprompter that follows your voice as you read. It uses ONNX Runtime to recognise speech directly on your device, even when you’re offline.

## Finding a model

Choose the language you speak when reading your script. Browse [speech model releases](https://github.com/stabilityinmotion/speech-models/releases) for model files or [PromptSiM releases](https://github.com/stabilityinmotion/prompt/releases) for the Android installer.

Release tags follow the pattern `model-<language>-<version>`. For example, `model-ro-1` means Romanian version 1. Each language has its own version numbers, so check the language code before downloading. Each model package will include a `NOTICE.txt` file with credits, licence details and a summary of changes.

## Model credits and changes

Thank you to VorbaVine, NVIDIA, Suno.ai and the sherpa-onnx contributors for making on-device speech recognition possible in PromptSiM.

| | Romanian (`ro`) | English (`en`) |
| --- | --- | --- |
| Original model | [parakeet-ctc-110m-vv-ro](https://huggingface.co/VorbaVine/parakeet-ctc-110m-vv-ro) | [parakeet-tdt_ctc-110m](https://huggingface.co/nvidia/parakeet-tdt_ctc-110m) |
| Authors | VorbaVine, based on NVIDIA’s English Parakeet model | NVIDIA, in collaboration with Suno.ai |
| Licence | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) |
| Earlier changes | VorbaVine adapted the tokeniser and fine-tuned the model for Romanian. | The [sherpa-onnx project](https://github.com/k2-fsa/sherpa-onnx/releases/tag/asr-models) converted the CTC component to ONNX and quantised it to 8 bits (INT8). |
| Changes by Stability in Motion | We converted the CTC model to ONNX, quantised it to INT8 and generated `tokens.txt`. | We repackaged the model and `tokens.txt` without changing either file. |

## Using and sharing the models

[Creative Commons Attribution 4.0](https://creativecommons.org/licenses/by/4.0/) allows you to use, share and adapt the models, including commercially. When sharing them, credit the creators, link to the licence, retain existing notices and describe any changes. These credits do not imply endorsement of PromptSiM. The app has separate [Terms of Use](https://prompt.stabilityinmotion.ro/terms).

Questions? [prompt@stabilityinmotion.ro](mailto:prompt@stabilityinmotion.ro)

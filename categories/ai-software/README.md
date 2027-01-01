[All categories](../../README.md)

# Local AI software

Runtimes, interfaces, document search, fine-tuning and evaluation tools. Some tools download models or datasets on first use.

[Benchmarking and evaluation](#benchmarking-and-evaluation) · [Document conversion](#document-conversion) · [Fine-tuning and quantization](#fine-tuning-and-quantization) · [Inference engines](#inference-engines) · [Local interfaces and agents](#local-interfaces-and-agents) · [Local search infrastructure](#local-search-infrastructure) · [Model acquisition and dependencies](#model-acquisition-and-dependencies) · [Model cards and setup](#model-cards-and-setup) · [Speech and translation tools](#speech-and-translation-tools)

## Benchmarking and evaluation

| Resource | Description | Type |
| --- | --- | --- |
| [Language Model Evaluation Harness](https://github.com/EleutherAI/lm-evaluation-harness) | Compares model answers on benchmark tasks using local models or servers. | Repository |
| [llama-bench reference](https://github.com/ggml-org/llama.cpp/blob/master/tools/llama-bench/README.md) | Measures prompt processing and text generation speed on local hardware. | Reference |

## Document conversion

| Resource | Description | Type |
| --- | --- | --- |
| [Docling](https://github.com/docling-project/docling/releases) | Document conversion, layout detection and table extraction into structured formats for search. | Release |
| [llama.cpp OCR guide](https://huggingface.co/blog/ggml-org/using-ocr-models-with-llama-cpp) | Worked examples of running local specialist OCR models and preparing document images. | Reference |
| [OCRmyPDF](https://github.com/ocrmypdf/OCRmyPDF/releases) | Adds a searchable text layer to scanned PDFs while preserving page images. | Release |
| [Tesseract high-accuracy language data](https://github.com/tesseract-ocr/tessdata_best) | LSTM recognition weights for many scripts and languages. | Repository |
| [Tesseract OCR](https://github.com/tesseract-ocr/tesseract/releases) | Offline optical character recognition engine for printed pages. | Release |

## Fine-tuning and quantization

| Resource | Description | Type |
| --- | --- | --- |
| [Hugging Face PEFT](https://github.com/huggingface/peft) | Trains small adapters such as LoRA for an existing model. | Repository |
| [llama.cpp quantization reference](https://github.com/ggml-org/llama.cpp/blob/master/tools/quantize/README.md) | Reference for reducing the size of GGUF weights with llama-quantize. | Reference |
| [Unsloth](https://github.com/unslothai/unsloth) | Desktop and Python tools for running and fine-tuning models locally. | Repository |

## Inference engines

| Resource | Description | Type |
| --- | --- | --- |
| [Basalt](https://github.com/jesdga95/basalt) | Local server for .basalt model packs. Requires a supported NVIDIA Blackwell primary GPU. | Repository |
| [KoboldCpp](https://github.com/LostRuins/koboldcpp/releases) | Local model runtime with a browser interface for Windows and Linux. | Release |
| [llama-swap](https://github.com/mostlygeek/llama-swap) | Switches between local model servers on demand. | Repository |
| [llama.cpp](https://github.com/ggml-org/llama.cpp/releases) | GGUF command-line inference, a local HTTP server and bundled chat UI with CPU and GPU backends. | Release |
| [llama.cpp build instructions](https://github.com/ggml-org/llama.cpp/blob/master/docs/build.md) | How to compile CPU, CUDA and other backends for target hardware. | Reference |
| [llama.cpp multimedia setup](https://github.com/ggml-org/llama.cpp/blob/master/docs/multimodal.md) | Local model and projector loading, supported media models and examples. | Reference |
| [llama.cpp server manual](https://github.com/ggml-org/llama.cpp/blob/master/tools/server/README.md) | HTTP chat, embedding and reranking options, templates and memory controls. | Reference |
| [MLX LM](https://github.com/ml-explore/mlx-lm) | Text generation, model quantization and fine-tuning on Apple silicon. | Repository |
| [Ollama](https://github.com/ollama/ollama/releases) | Local model manager and API with desktop and server packages. | Release |
| [Ollama import guide](https://docs.ollama.com/import) | How to build a local model definition from compatible GGUF or Safetensors files. | Reference |
| [Strata](https://github.com/kossum/strata) | Specialized local inference for Qwen3.8 Flash Next with RAM and storage offload and optional image input. | Repository |
| [vLLM](https://github.com/vllm-project/vllm/releases) | High-throughput serving for multiple LAN clients on supported accelerators. | Release |

## Local interfaces and agents

| Resource | Description | Type |
| --- | --- | --- |
| [Hermes Agent](https://github.com/NousResearch/hermes-agent/releases) | Terminal and gateway assistant that can use local model endpoints and installed tools. | Release |
| [Jan](https://github.com/janhq/jan/releases) | Desktop local chat client with downloadable platform packages. | Release |
| [Open WebUI](https://github.com/open-webui/open-webui/releases) | Self-hosted chat interface with local document retrieval and connections to Ollama or compatible APIs. | Release |
| [Open WebUI offline guide](https://docs.openwebui.com/tutorials/maintenance/offline-mode/) | Official instructions for preloading local resources and disabling network-dependent features. | Reference |
| [PocketPal AI](https://github.com/a-ghorbani/pocketpal-ai) | Runs downloaded language models on Android, iPhone and iPad. | Repository |

## Local search infrastructure

| Resource | Description | Type |
| --- | --- | --- |
| [FAISS](https://github.com/facebookresearch/faiss/releases) | Vector search library for local indexes without a separate search server. | Release |
| [FlagEmbedding](https://github.com/FlagOpen/FlagEmbedding) | BGE retrieval toolkit providing dense, sparse and multi-vector indexing examples. | Repository |
| [Qdrant](https://github.com/qdrant/qdrant/releases) | Local vector database with metadata filters and search API for shared document collections. | Release |
| [QMD](https://github.com/tobi/qmd) | Keyword and semantic search across local Markdown notes and documentation. | Repository |
| [Sentence Transformers](https://github.com/huggingface/sentence-transformers/releases) | Python toolkit for embeddings and cross-encoder reranking. | Release |

## Model acquisition and dependencies

| Resource | Description | Type |
| --- | --- | --- |
| [Docker image export](https://docs.docker.com/reference/cli/docker/image/save/) | Command reference for exporting local container images and their layers to tar archives. | Reference |
| [Hugging Face download guide](https://huggingface.co/docs/huggingface_hub/en/guides/download) | Examples for revisions, local directories, filtered downloads and inspecting a planned download. | Reference |
| [Hugging Face Hub](https://github.com/huggingface/huggingface_hub/releases) | Python package and hf CLI for downloading specific model files and pinned snapshots. | Release |
| [ONNX Runtime](https://github.com/microsoft/onnxruntime/releases) | Portable inference engine for ONNX models, including lightweight embedding and speech pipelines. | Release |
| [pip download](https://pip.pypa.io/en/stable/cli/pip_download/) | Python package caching with platform, implementation, ABI and version selectors. | Reference |
| [PyTorch compatibility archive](https://pytorch.org/get-started/previous-versions/) | Version-specific install sources for CPU and GPU builds of PyTorch, vision and audio components. | Reference |
| [Transformers](https://github.com/huggingface/transformers/releases) | Python inference, model processors and tokenizers for original checkpoints. | Release |
| [Unsloth GGUF index](https://huggingface.co/unsloth/models?search=GGUF) | Collection of GGUF model downloads in different sizes and precisions. | Collection |

## Model cards and setup

| Resource | Description | Type |
| --- | --- | --- |
| [GLM-OCR model card](https://huggingface.co/zai-org/GLM-OCR) | Document recognition tasks and response format examples. | Reference |
| [llama.cpp source](https://github.com/ggml-org/llama.cpp) | Native runtime, GGUF conversion tools and source for building locally. | Repository |
| [Muse Glimmer 1.5 format guide](https://huggingface.co/meta-models/Muse-Glimmer-1.5-30B/blob/main/GETTING_STARTED.md) | Meta’s comparison of model formats, compatible runtimes and optional draft models. | Reference |
| [Ollama source](https://github.com/ollama/ollama) | Local runtime source, API and development resources. | Repository |
| [Qwen resources](https://qwenlm.github.io/resources/) | Developer links to official Qwen models and supporting software. | Collection |
| [Qwen3 embedding guide](https://huggingface.co/Qwen/Qwen3-Embedding-0.6B-GGUF) | Official query formatting, pooling and embedding setup. | Reference |
| [Qwen3.5 4B model card](https://huggingface.co/Qwen/Qwen3.5-4B) | Official model capabilities, formats and multimodal examples. | Reference |
| [Qwen4-35B-A3B model card](https://huggingface.co/Qwen/Qwen4-35B-A3B) | Qwen’s original weights, architecture and runtime notes for Qwen4-35B-A3B. | Reference |
| [Transformers offline setup](https://huggingface.co/docs/transformers/main/installation) | Installation and offline cache behavior for Transformers. | Reference |
| [vLLM source](https://github.com/vllm-project/vllm) | GPU serving software source, example applications and integration resources. | Repository |

## Speech and translation tools

| Resource | Description | Type |
| --- | --- | --- |
| [Argos language pack index](https://github.com/argosopentech/argospm-index/blob/main/index.json) | Machine-readable list of language directions, versions and download URLs for .argosmodel files. | Collection |
| [Argos Translate](https://github.com/argosopentech/argos-translate) | Local machine translation library and tools for installing language pairs. | Repository |
| [Kokoro runtime](https://github.com/hexgrad/kokoro) | Local speech generation library, installation notes and language examples. | Repository |
| [Piper](https://github.com/OHF-Voice/piper1-gpl/releases) | Local speech synthesis for CPUs. | Release |
| [Qwen3 ASR runtime](https://github.com/QwenLM/Qwen3-ASR) | Multilingual speech recognition and optional alignment code and examples. | Repository |
| [Qwen3 TTS runtime](https://github.com/QwenLM/Qwen3-TTS) | Python speech synthesis runtime, sample clients and deployment notes. | Repository |
| [whisper.cpp](https://github.com/ggml-org/whisper.cpp/releases) | Offline speech transcription using Whisper models with CPU or accelerator support. | Release |

[All categories](../../README.md)

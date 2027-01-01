[All categories](../../README.md)

# AI models

Model files for text, images, search, speech and translation. Sizes refer to the examples in [directory.csv](../../directory.csv), not every version in a repository.

[Basalt model packs](#basalt-model-packs) · [Coding assistants](#coding-assistants) · [Document and image models](#document-and-image-models) · [Large multimodal servers](#large-multimodal-servers) · [Multimodal assistants](#multimodal-assistants) · [Reasoning and agents](#reasoning-and-agents) · [Search and reranking](#search-and-reranking) · [Small assistants](#small-assistants) · [Speech recognition](#speech-recognition) · [Speech synthesis](#speech-synthesis) · [Translation](#translation)

## Basalt model packs

These packs require Basalt and a supported NVIDIA Blackwell primary GPU. They are alternatives to the GGUF files.

| Model | Description | Example size |
| --- | --- | --- |
| [Muse Glimmer 1.5 30B (Basalt NVFP4)](https://huggingface.co/jesdga/Muse-Glimmer-1.5-Basalt/tree/main) | Third-party Blackwell pack with tokenizer, vision and DFlash-2 for Basalt 0.10.0 or later. | 19.31 GB |
| [Qwen4-35B-A3B (Basalt NVFP4)](https://huggingface.co/jesdga/Qwen4-35B-A3B-Basalt/tree/main) | Third-party Blackwell pack with tokenizer, vision and draft models for Basalt 0.7.0 or later. | 34.38 GB |

## Coding assistants

| Model | Description | Example size |
| --- | --- | --- |
| [Qwen2.5 Coder 7B Instruct](https://huggingface.co/Qwen/Qwen2.5-Coder-7B-Instruct-GGUF/tree/main) | Compact text-based programming assistant for Python, shell scripts and configuration files. | 4.68 GB |
| [Qwen3 Coder 30B A3B Instruct](https://huggingface.co/unsloth/Qwen3-Coder-30B-A3B-Instruct-GGUF/tree/main) | Sparse programming model for file edits, unit tests and local code assistant tools. | 18.6 GB |
| [Qwen3 Coder Next](https://huggingface.co/unsloth/Qwen3-Coder-Next-GGUF/tree/main) | Large coding model for multi-file debugging and iterative work in local repositories. | 48.5 GB |

## Document and image models

| Model | Description | Example size |
| --- | --- | --- |
| [GLM-OCR](https://huggingface.co/ggml-org/GLM-OCR-GGUF/tree/main) | Specialist in recognizing printed text, tables and formulas from page images. | 950 MB + 484 MB required |
| [SmolVLM2 500M Video Instruct](https://huggingface.co/ggml-org/SmolVLM2-500M-Video-Instruct-GGUF/tree/main) | Small image captioner for cataloging pictures or sampled video frames on low-power hardware. | 437 MB + 109 MB vision |

## Large multimodal servers

| Model | Description | Example size |
| --- | --- | --- |
| [GLM-5.3 Flash](https://huggingface.co/unsloth/GLM-5.3-Flash-GGUF/tree/main) | Large multimodal mixture of experts for complex code, document and agent workloads. | ≈199.7 GB + 1.13 GB vision |
| [Qwen3.8 Flash Next](https://huggingface.co/unsloth/Qwen3.8-Flash-Next-GGUF/tree/main) | Long-context vision and language model for agent workflows and codebase analysis. | ≈111.3 GB + 904 MB vision |

## Multimodal assistants

| Model | Description | Example size |
| --- | --- | --- |
| [Gemma 3 12B IT](https://huggingface.co/unsloth/gemma-3-12b-it-GGUF/tree/main) | Multilingual questions and answers about text and images. Gemma terms apply. | 7.3 GB + 854 MB vision |
| [Gemma 4 26B A4B IT](https://huggingface.co/unsloth/gemma-4-26B-A4B-it-GGUF/tree/main) | Sparse model for local document reasoning, photo interpretation and structured answers. | 16.9 GB + 1.19 GB vision |
| [Gemma 4 31B IT](https://huggingface.co/unsloth/gemma-4-31B-it-GGUF/tree/main) | Dense model for technical writing, code and image analysis. | 18.3 GB + 1.2 GB vision |
| [Ministral 3 8B Instruct 2512](https://huggingface.co/unsloth/Ministral-3-8B-Instruct-2512-GGUF/tree/main) | Multilingual Q&A over local excerpts, photos and document images. | 5.2 GB + 857 MB vision |
| [Mistral Small 3.2 24B Instruct](https://huggingface.co/unsloth/Mistral-Small-3.2-24B-Instruct-2506-GGUF/tree/main) | Follows structured instructions, extracts information from images and supports tool calling. | 14.3 GB + 878 MB vision |
| [Muse Glimmer 1.5 30B (GGUF)](https://huggingface.co/meta-models/Muse-Glimmer-1.5-30B-GGUF/tree/main) | Meta model for text, code, images and video. Vision uses a separate projector. | 15.69 GB + 1.66 GB vision + 1.88 GB optional drafter |
| [Nemotron 3 Nano Omni 30B A3B](https://huggingface.co/ggml-org/NVIDIA-Nemotron-3-Nano-Omni-30B-A3B-GGUF/tree/main) | Multimodal variant for text, screenshots and audio in compatible builds. | 22.4 GB + 1.74 GB media |
| [Qwen3.5 35B A3B](https://huggingface.co/unsloth/Qwen3.5-35B-A3B-GGUF/tree/main) | Sparse model for multilingual document Q&A, code and local agent tasks. | 26.2 GB + 899 MB vision |
| [Qwen3.5 9B](https://huggingface.co/unsloth/Qwen3.5-9B-GGUF/tree/main) | Text and image model for diagrams, tables and technical documents. | 5.68 GB + 918 MB vision |
| [Qwen3.6 27B](https://huggingface.co/unsloth/Qwen3.6-27B-GGUF/tree/main) | Repository-level coding assistance, screenshot analysis and reasoning over local references. | 16.8 GB + 928 MB vision |
| [Qwen4-35B-A3B (GGUF)](https://huggingface.co/unsloth/Qwen4-35B-A3B-GGUF/tree/main) | Unsloth conversion of Qwen’s text and vision model. Both GGUF parts are required. | 35.18 GB (2 parts) + 899 MB vision |

## Reasoning and agents

| Model | Description | Example size |
| --- | --- | --- |
| [DeepSeek R1 Distill Qwen 14B](https://huggingface.co/unsloth/DeepSeek-R1-Distill-Qwen-14B-GGUF/tree/main) | Text reasoning for math exercises, algorithm explanations and checking assumptions. | 8.99 GB |
| [gpt-oss 120B](https://huggingface.co/ggml-org/gpt-oss-120b-GGUF/tree/main) | Large text model for multi-document synthesis, programming and tool-assisted research. | 63.4 GB |
| [gpt-oss 20B](https://huggingface.co/ggml-org/gpt-oss-20b-GGUF/tree/main) | Text reasoning, coding and structured tool calls for a local assistant. | 12.1 GB |
| [Nemotron 3 Nano 30B A3B](https://huggingface.co/ggml-org/NVIDIA-Nemotron-3-Nano-30B-A3B-GGUF/tree/main) | Text reasoning, summarization and agent workflows using a sparse hybrid model. | 22.4 GB |

## Search and reranking

| Model | Description | Example size |
| --- | --- | --- |
| [All MiniLM L6 v2](https://huggingface.co/sentence-transformers/all-MiniLM-L6-v2/tree/main) | Fast English semantic search over short paragraphs and help articles, with 384-dimensional vectors. | 90.9 MB weights |
| [BGE-M3](https://huggingface.co/BAAI/bge-m3/tree/main) | Multilingual dense, sparse and multi-vector retrieval for matching both concepts and exact part numbers. | 2.27 GB main weights |
| [EmbeddingGemma 300M](https://huggingface.co/ggml-org/embeddinggemma-300M-GGUF/tree/main) | Compact multilingual embeddings for offline book, manual and article search. Gemma terms apply. | 334 MB |
| [MS MARCO MiniLM L6 v2](https://huggingface.co/cross-encoder/ms-marco-MiniLM-L6-v2/tree/main) | Small English cross-encoder that reorders a shortlist of search results by relevance. | 90.9 MB weights |
| [Qwen3 Embedding 0.6B](https://huggingface.co/Qwen/Qwen3-Embedding-0.6B-GGUF/tree/main) | Multilingual retrieval for manuals, text passages and code. | 639 MB |
| [Qwen3 Embedding 4B](https://huggingface.co/Qwen/Qwen3-Embedding-4B-GGUF/tree/main) | Higher-capacity passage and code retrieval for a workstation indexing a large collection. | 4.28 GB |
| [Qwen3 Reranker 0.6B](https://huggingface.co/Qwen/Qwen3-Reranker-0.6B/tree/main) | Multilingual second pass for ranking technical or general passages against a question. | 1.19 GB weights |

## Small assistants

| Model | Description | Example size |
| --- | --- | --- |
| [Gemma 3 270M IT (GGUF)](https://huggingface.co/unsloth/gemma-3-270m-it-GGUF/tree/main) | Compact instruction model for short text tasks. Gemma terms apply. | 253 MB |
| [Gemma 4 E2B IT](https://huggingface.co/unsloth/gemma-4-E2B-it-GGUF/tree/main) | Compact instruction model for images, multilingual text and short audio in supported runtimes. | 3.11 GB + 986 MB media |
| [Gemma 4 E4B IT](https://huggingface.co/unsloth/gemma-4-E4B-it-GGUF/tree/main) | Multilingual text, images and short audio recordings. | 4.98 GB + 990 MB media |
| [LFM3-1.7B (GGUF)](https://huggingface.co/LiquidAI/LFM3-1.7B-GGUF/tree/main) | Liquid AI text model for local tool calls and structured responses. | 1.10 GB |
| [Phi-4 Mini Instruct](https://huggingface.co/unsloth/Phi-4-mini-instruct-GGUF/tree/main) | Text assistant for tutoring, math exercises and short scripts. | 2.49 GB |
| [Qwen3.5 0.8B](https://huggingface.co/unsloth/Qwen3.5-0.8B-GGUF/tree/main) | Text classification and field extraction from short notes. | 533 MB + 205 MB vision |
| [Qwen3.5 2B](https://huggingface.co/unsloth/Qwen3.5-2B-GGUF/tree/main) | Text and image model for captions, summaries and short answers. | 1.28 GB + 668 MB vision |
| [Qwen3.5 4B](https://huggingface.co/unsloth/Qwen3.5-4B-GGUF/tree/main) | Text and image model for document summaries, questions and screenshots. | 2.74 GB + 672 MB vision |
| [SmolLM2 1.7B Instruct](https://huggingface.co/bartowski/SmolLM2-1.7B-Instruct-GGUF/tree/main) | Compact English rewriting, extraction and short summaries on older CPUs. | 1.06 GB |
| [SmolLM3 3B (GGUF)](https://huggingface.co/unsloth/SmolLM3-3B-GGUF/tree/main) | Multilingual text model with optional reasoning. | 1.92 GB |

## Speech recognition

| Model | Description | Example size |
| --- | --- | --- |
| [Qwen3 ASR 0.6B](https://huggingface.co/Qwen/Qwen3-ASR-0.6B/tree/main) | Identifies and transcribes speech across 30 languages and 22 Chinese dialects. | 1.88 GB main weights |
| [Whisper Large v3 Turbo](https://huggingface.co/ggerganov/whisper.cpp/blob/main/ggml-large-v3-turbo-q5_0.bin) | Larger multilingual transcription model for a workstation or accelerated laptop. | 574 MB |
| [Whisper Small multilingual](https://huggingface.co/ggerganov/whisper.cpp/tree/main) | Local transcription of interviews, classes and recordings with whisper.cpp. Includes other sizes and English-only builds. | 190 MB |

## Speech synthesis

| Model | Description | Example size |
| --- | --- | --- |
| [Kokoro 82M](https://huggingface.co/hexgrad/Kokoro-82M/tree/main) | Speech synthesis for read-aloud books and accessibility with a choice of voice packs. | 327 MB main weights |
| [Piper Lessac medium, US English](https://huggingface.co/rhasspy/piper-voices/tree/main/en/en_US/lessac/medium) | Compact voice for reading local documents, alerts and menus aloud on a CPU. | 63.2 MB weights |
| [Qwen3 TTS 0.6B CustomVoice](https://huggingface.co/Qwen/Qwen3-TTS-12Hz-0.6B-CustomVoice/tree/main) | Speech synthesis with preset voices in ten languages. | 1.81 GB main weights + 682 MB speech tokenizer |

## Translation

| Model | Description | Example size |
| --- | --- | --- |
| [OPUS-MT English to Spanish](https://huggingface.co/Helsinki-NLP/opus-mt-en-es/tree/main) | Compact single-direction translator for English instructions and community notices. | 312 MB weights |
| [OPUS-MT Spanish to English](https://huggingface.co/Helsinki-NLP/opus-mt-es-en/tree/main) | Converts Spanish messages, technical excerpts and educational text into English. | 312 MB weights |
| [TranslateGemma 4B IT](https://huggingface.co/mradermacher/translategemma-4b-it-GGUF/tree/main) | Translation across 55 languages. Supports image-based translation with a compatible projector and backend. Gemma terms apply. | 2.49 GB + 591 MB vision |

[All categories](../../README.md)

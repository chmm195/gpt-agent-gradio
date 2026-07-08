# GPT-Gradio-Agent

[中文文档](README_zh-cn.md) | **English**

Build a conversational AI assistant with Azure OpenAI or OpenAI, Gradio, and a built-in retrieval pipeline for document-based question answering.

## Features

- 🤖 Chat interface with multi-turn conversation support
- 🔧 Flexible configuration for model, prompts, and retrieval options
- 📚 Knowledge base management with retrieval-augmented generation (RAG)
- 👓 Hybrid retrieval, reranking, and targeted file search
- 🖼 Image generation with DALL·E 3
- 🔍 Web search integration with history support
- 🖥 Local embedding and chat options using Hugging Face and Ollama
- 📦 Portable package support for quick deployment

## Quick Start

### 1. Install dependencies

Clone the repository and install the required Python packages:

```bash
git clone https://github.com/chmm195/gpt-agent-gradio.git
cd gpt-agent-gradio
pip install -r requirements.txt
```

### 2. Configure environment variables

Copy `.env_example` to `.env` and update the values:

- `AZURE_OAI_KEY`: Azure OpenAI API key
- `AZURE_OAI_ENDPOINT`: Azure OpenAI endpoint
- `API_VERSION`: API version for Azure OpenAI
- `API_TYPE`: set to Azure OpenAI
- Optional: `BING_SUBSCRIPTION_KEY` for web search features

> For DALL·E 3, use a deployment name matching the model name, such as `dall-e-3`.

### 3. Run the application

Start the app with:

```bash
python GPT-Gradio-Agent.py
```

Then open the local URL shown in the terminal, usually:

```text
http://127.0.0.1:7860
```

## Portable Release

If Git is not available, download the latest release package, extract it, configure the environment variables as described above, and run `Run.bat`.

> Default login credentials are `admin` / `123456` unless you change them.

## Project Notes

- The knowledge base can be created and managed from the interface.
- Embedding settings should be chosen carefully, especially when a knowledge base already contains vectors.
- The application supports both cloud-based and local deployment paths depending on your environment.


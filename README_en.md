# GPT-Agent

[中文文档](README.md) | **English**

Build an AI assistant with Azure OpenAI or OpenAI, Gradio, and an integrated retrieval pipeline for chat, knowledge-base Q&A, image generation, and web search.

## Preview

> The mockups below illustrate the app's layout and are not live screenshots.

![Chat interface mockup](icon/ui_mockup_chat.svg)

![DALL·E image generation mockup](icon/ui_mockup_dalle.svg)

## Features

- 🤖 Multi-turn chat interface
- 🔧 Flexible configuration for models, prompts, and retrieval settings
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

Copy `.env_example` to `.env` and fill in the following values:

- `AZURE_OAI_KEY`: Azure OpenAI API key
- `AZURE_OAI_ENDPOINT`: Azure OpenAI endpoint
- `API_VERSION`: Azure OpenAI API version
- `API_TYPE`: set to Azure OpenAI
- Optional: `BING_SUBSCRIPTION_KEY` for web search features

> For DALL·E 3, ensure the deployment name matches the model name, such as `dall-e-3`.

### 3. Run the application

Run:

```bash
python gpt-agent.py
```

Then open the local URL shown in the terminal, usually:

```text
http://127.0.0.1:7860
```

## Portable Release

If Git is not available, download the latest release package, extract it, configure the environment variables as described above, and run `Run.bat`.

> The default login credentials are `admin` / `123456` unless you change them.

## Architecture

![GPT-Agent architecture diagram](icon/architecture.svg)

## Notes

- You can create and manage knowledge bases through the interface.
- Be careful when changing embedding models for an existing knowledge base to avoid vector dimension inconsistencies.
- The project supports both cloud-based and local deployment depending on your environment.

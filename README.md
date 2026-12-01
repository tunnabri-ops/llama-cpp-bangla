# 🖥️ llama.cpp Bangla

[![Bangla](https://img.shields.io/badge/UI-Bangla%20%2B%20English-orange)](#)

**Run a Bangla LLM on your own computer — terminal chat and a local OpenAI-compatible API server, no API key, no account.**

> বাংলা সংস্করণ নিচে আছে। / Bangla version below.

## ✨ Features

- `run-bangla.sh` — one command: builds the inference engine, downloads the Qwen2.5-7B-Instruct model (Q4_K_M, ~4.7 GB) and starts a Bangla terminal chat (4096-token context, temperature 0.7, Bangla system prompt).
- `server-bangla.sh` — starts a local API server on port 8080 with a Bangla system prompt: OpenAI-compatible `POST /v1/chat/completions` and `GET /v1/models`.
- `chat-api-test.sh "your question"` — tests the running server with `curl` and prints the Bangla answer (default question: "বাংলাদেশের রাজধানী কোনটি?").

## 🚀 How to use

```bash
# 1. Build + download model + chat in Bangla (one command)
./run-bangla.sh
#    exit the chat with Ctrl+C

# 2. Or run it as a local API server instead (another terminal)
./server-bangla.sh
#    then: curl http://localhost:8080/v1/models

# 3. Test the server
./chat-api-test.sh "বাংলাদেশের রাজধানী কোনটি?"
```

Requirements: `git`, `cmake`, a C++ compiler, ~6 GB free disk. Set `MODEL_FILE` to use a different model file with `server-bangla.sh`.

## ⚠️ Honest limits

- The first run builds the engine and downloads ~4.7 GB of model — it takes a while and needs the disk space.
- Everything runs on your own computer, so answer speed depends on your CPU/GPU.
- The server has no API key set (`--api-key ""`) — it is meant for your own machine only, not for exposing to the internet.

## 🇧🇩 বাংলা

**llama.cpp বাংলা — নিজের কম্পিউটারে বাংলায় চলা LLM।**

- `./run-bangla.sh` — এক কমান্ডে বিল্ড + মডেল ডাউনলোড + বাংলায় টার্মিনাল চ্যাট।
- `./server-bangla.sh` — লোকাল API সার্ভার (`http://localhost:8080`), OpenAI-এর মতো করে ব্যবহার করা যায়।
- `./chat-api-test.sh "প্রশ্ন"` — সার্ভার চলছে কি না পরীক্ষা করে।
- কোনো API key লাগে না — তবে সার্ভারটা শুধু নিজের মেশিনের জন্য, ইন্টারনেটে খুলে দেবেন না।

## 🔗 Related repos

Most repos in this cluster are lightweight wrappers and guides around existing local-LLM tools — they add Bangla prompts, configs and start scripts, not a new model or app. Each one covers a different tool, so pick the one that matches how you want to run a local model.

**Run a model:**

- [jan-bangla](https://github.com/tunnabri-ops/jan-bangla) — Offline Bangla AI chat (Jan) — small-model presets in `models.json` and Bangla prompts
- [textgen-bangla](https://github.com/tunnabri-ops/textgen-bangla) — Bangla assistant character and start scripts for the text-generation-webui chat app
- [ollama-bangla](https://github.com/tunnabri-ops/ollama-bangla) — Bangla model (`Modelfile` from `qwen2.5:7b`) and terminal chat for Ollama
- [vllm-bangla](https://github.com/tunnabri-ops/vllm-bangla) — GPU vLLM server (`serve-bangla.sh`) and a stdlib-only Python client for Bangla Q&A
- [open-webui-bangla](https://github.com/tunnabri-ops/open-webui-bangla) — Bangla web chat (Open WebUI) on Docker with Ollama and 3 starter Bangla prompts
- [libre-webui-bangla](https://github.com/tunnabri-ops/libre-webui-bangla) — Bangla web chat (Libre WebUI) with local Ollama plus Groq, OpenRouter, Gemini, Mistral and DeepSeek
- [lobe-chat-bangla](https://github.com/tunnabri-ops/lobe-chat-bangla) — Self-hosted Bangla chat (LobeChat) with 6 ready Bangla assistants
- [anythingllm-bangla](https://github.com/tunnabri-ops/anythingllm-bangla) — Chat with your own documents in Bangla (AnythingLLM + local Ollama)
- [continue-bangla](https://github.com/tunnabri-ops/continue-bangla) — Bangla-first AI coding assistant config, prompts and rules for VS Code (Continue)
- [aider-bangla](https://github.com/tunnabri-ops/aider-bangla) — Bangla terminal pair-programming config (Aider + local Ollama coder model, auto-commit off)
- [cline-bangla](https://github.com/tunnabri-ops/cline-bangla) — Bangla project rules (`.clinerules`) for the Cline AI coding assistant
- [langchain-bangla](https://github.com/tunnabri-ops/langchain-bangla) — Bangla chat app with conversation memory and a Bangla summariser (LangChain + Ollama)

**The original Bangla LLM work in this org:**

- [llm-bd](https://github.com/tunnabri-ops/llm-bd) — a Bangla language model built from scratch (64M parameters, PyTorch), with its own pretraining and fine-tuning data — the model-building work behind this cluster of guides and wrappers.
## 📄 License

MIT — use it however you like; credit is appreciated.

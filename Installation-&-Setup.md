# ⚙️ Installation & Setup

The Ollama AI Assistant runs locally or on a remote Ollama server and plugs directly into the GitDigital AI Gateway. This page walks you through installing Ollama, pulling models, configuring environment variables, and registering the provider inside the GitDigital ecosystem.

This setup is intentionally simple, predictable, and contributor‑friendly — anyone in the organization can get the provider running in minutes.

---

## 🧰 Prerequisites

Before you begin, ensure you have:

System Requirements
- macOS, Linux, or Windows (WSL recommended)
- At least 8GB RAM (16GB+ recommended for larger models)
- Git + Python environment (for the GitDigital AI Gateway)

Software Requirements
- Ollama installed locally  
- GitDigital AI Gateway cloned and running  
- Access to the GitDigital fork of the Ollama provider  

---

## 📦 Step 1 — Install Ollama

macOS
`
brew install ollama
`

Linux
`
curl -fsSL https://ollama.com/install.sh | sh
`

Windows (WSL)
Install via the Linux instructions inside WSL.

Once installed, start the Ollama server:

`
ollama serve
`

This runs the local API at:

`
http://localhost:11434
`

---

## 🧲 Step 2 — Pull Your Models

Ollama uses a simple command to download models:

`
ollama pull llama3
`

You can pull any model supported by Ollama:

- llama3
- mistral
- phi3
- deepseek-coder
- qwen
- Custom models via Modelfile

Example:

`
ollama pull mistral
`

---

## 🔐 Step 3 — Configure Environment Variables

The GitDigital AI Gateway expects a consistent environment configuration across all providers.

Add the following to your .env file:

`
OLLAMA_HOST=http://localhost:11434
OLLAMA_MODEL=llama3
`

If you’re running a remote server:

`
OLLAMA_HOST=http://your-server-ip:11434
`

No API key is required for Ollama — local execution means full privacy and zero external calls.

---

## 🧩 Step 4 — Register the Provider in the GitDigital AI Gateway

Inside the GitDigital AI Gateway repo, the provider registry automatically detects the Ollama provider when it’s present in:

`
/providers/ollama/
`

If you cloned the GitDigital fork, it’s already included.

If you’re adding it manually:

1. Copy the provider folder into /providers/ollama/
2. Ensure init.py exports the provider class
3. Add the provider to the registry:

`python
from providers.ollama.provider import OllamaProvider

PROVIDERS = {
    "ollama": OllamaProvider(),
    ...
}
`

The gateway will now route requests to Ollama when selected.

---

## 🧪 Step 5 — Test Your Setup

Run a quick test to confirm everything is working:

`
curl http://localhost:11434/api/generate -d '{
  "model": "llama3",
  "prompt": "Hello from GitDigital!"
}'
`

Expected output: a JSON response with generated text.

Then test through the GitDigital AI Gateway:

`
python scripts/test_provider.py --provider ollama --prompt "Test message"
`

If you see a streamed or full response, you’re good to go.

---

## 🖥️ Optional — Run Ollama in Docker

If you prefer containerized execution:

`
docker run -d -p 11434:11434 ollama/ollama
`

Then pull models inside the container:

`
docker exec -it <container-id> ollama pull llama3
`

This is ideal for:
- Servers  
- CI environments  
- Shared dev machines  
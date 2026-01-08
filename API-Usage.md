# 🔌 API Usage

The Ollama AI Assistant exposes a clean, unified interface through the GitDigital AI Gateway. This page shows how to call the provider directly, how streaming works, how errors are handled, and how to integrate it into scripts, tools, or other assistants.

All examples follow GitDigital’s standardized request/response schema, ensuring consistency across all providers.

---

## 🧩 Unified Request Schema

Every provider in the GitDigital ecosystem accepts the same request format:

`json
{
  "model": "llama3",
  "messages": [
    { "role": "system", "content": "..." },
    { "role": "user", "content": "..." }
  ],
  "stream": false
}
`

The Ollama provider converts this into the format expected by the local Ollama server.

---

## ▶️ Basic Usage (Non‑Streaming)

Here’s how to call the Ollama provider through the GitDigital AI Gateway in Python:

`python
from gateway import run_provider

response = run_provider(
    provider="ollama",
    model="llama3",
    messages=[
        {"role": "system", "content": "You are a helpful assistant."},
        {"role": "user", "content": "Explain what a vector database is."}
    ],
    stream=False
)

print(response["content"])
`

What happens under the hood:
- The gateway validates the request  
- The Ollama provider formats it for the local API  
- The model generates a full response  
- The provider normalizes the output  
- The gateway returns a unified response object  

---

## 🌊 Streaming Usage

Streaming is ideal for:
- Interactive assistants  
- Long responses  
- Real‑time reasoning  

Example:

`python
from gateway import runproviderstream

for chunk in runproviderstream(
    provider="ollama",
    model="llama3",
    messages=[
        {"role": "system", "content": "You are a helpful assistant."},
        {"role": "user", "content": "Write a short poem about open source."}
    ]
):
    print(chunk, end="")
`

Streaming behavior:
- Tokens arrive one at a time  
- The provider yields normalized chunks  
- The gateway handles logging and governance  

---

## 📡 Direct HTTP Usage (Advanced)

If you want to bypass the gateway and call Ollama directly:

`
POST http://localhost:11434/api/generate
`

Example:

`bash
curl http://localhost:11434/api/generate -d '{
  "model": "llama3",
  "prompt": "Explain what embeddings are."
}'
`

This is useful for debugging or low‑level testing.

---

## 🧪 Using the Provider in Scripts

Here’s a reusable helper function:

`python
def ask_ollama(prompt, model="llama3"):
    return run_provider(
        provider="ollama",
        model=model,
        messages=[
            {"role": "system", "content": "You are a GitDigital assistant."},
            {"role": "user", "content": prompt}
        ],
        stream=False
    )["content"]
`

Usage:

`python
print(ask_ollama("Summarize the GitDigital architecture."))
`

---

## 🛑 Error Handling

The Ollama provider maps raw errors into GitDigital‑standard error types:

| GitDigital Error | Meaning |
|------------------|---------|
| ProviderConnectionError | Ollama server unreachable |
| ModelNotFoundError | Model not pulled or misspelled |
| ProviderTimeoutError | Model took too long to respond |
| ProviderResponseError | Unexpected or malformed output |

Example:

`python
try:
    response = ask_ollama("Hello!")
except ProviderConnectionError:
    print("Ollama server is not running.")
`

---

## 📊 Response Format

All responses follow the unified schema:

`json
{
  "provider": "ollama",
  "model": "llama3",
  "content": "The generated text...",
  "usage": {
    "prompt_tokens": 0,
    "completion_tokens": 0,
    "total_tokens": 0
  }
}
`

Token counts may be estimated depending on the model.
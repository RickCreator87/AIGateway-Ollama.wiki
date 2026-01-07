# 🏗️ Architecture

The Ollama AI Assistant is a modular provider inside the GitDigital AI Gateway. It follows the same unified provider contract as all other AI backends, ensuring consistent routing, logging, governance, and contributor experience across the entire ecosystem.

This page explains how the provider is structured, how it integrates with the gateway, and how requests flow from the user to the model and back.

---

## 🧩 High‑Level Architecture

`
┌──────────────────────────────────────────────┐
│            GitDigital AI Gateway             │
│  (router, logging, governance, validation)   │
└───────────────────────┬──────────────────────┘
                        │
                Provider Registry
                        │
        ┌───────────────┼────────────────┬────────────────┐
        │               │                │                │
┌───────▼───────┐ ┌────▼───────┐ ┌──────▼──────┐ ┌──────▼──────┐
│  Ollama        │ │  OpenAI    │ │  Claude      │ │   Gemini     │
│  Provider      │ │  Provider  │ │  Provider    │ │   Provider   │
└───────────────┘ └────────────┘ └──────────────┘ └──────────────┘
`

The Ollama provider is a drop‑in module that implements the same interface as every other provider. This ensures:

- Consistent request/response shapes  
- Unified error handling  
- Centralized logging  
- Governance‑aligned behavior  
- Easy swapping between providers  

---

## 🧱 Provider Structure

Inside the GitDigital fork, the provider follows a clean, modular layout:

`
/providers/ollama/
│
├── init.py
├── client.py          # Low-level HTTP client for Ollama
├── provider.py        # Implements the unified provider interface
├── models.py          # Model registry + metadata
├── errors.py          # Provider-specific error mapping
├── utils.py           # Helpers (timeouts, streaming, parsing)
└── tests/             # Provider-level tests
`

Key Components

| Component | Purpose |
|----------|---------|
| client.py | Handles communication with the local/remote Ollama server |
| provider.py | Implements GitDigital’s provider contract |
| models.py | Defines supported models and their capabilities |
| errors.py | Maps Ollama errors to GitDigital-standard errors |
| tests/ | Ensures provider stability and governance compliance |

---

## 🔌 Request Flow

Here’s how a request moves through the system:

`
User → GitDigital AI Router → Ollama Provider → Ollama Server → Model
`

Step‑by‑step:

1. User sends a request  
   The router receives a unified request object.

2. Router selects the provider  
   Based on:
   - User preference  
   - Assistant personality  
   - Governance rules  
   - Model availability  

3. Ollama provider formats the request  
   It converts the unified schema into Ollama’s expected format.

4. Provider sends request to Ollama server  
   Using the local HTTP API (http://localhost:11434/api/generate).

5. Model generates output  
   Streaming or non‑streaming depending on the request.

6. Provider normalizes the response  
   Ensures it matches GitDigital’s unified response schema.

7. Router logs & returns the result  
   Audit‑ready, consistent, and compliant.

---

## 🧠 Supported Capabilities

The Ollama provider supports:

✔️ Text generation
All models that Ollama can run.

✔️ Streaming responses
Real‑time token streaming for interactive assistants.

✔️ Local or remote execution
- Local machine  
- Remote Ollama server  
- Dockerized Ollama instances  

✔️ Model metadata
The provider exposes:
- Model name  
- Model family  
- Context window  
- Capabilities (streaming, embeddings, etc.)

✔️ Governance hooks
The provider integrates with:
- Logging  
- Redaction  
- Safety filters  
- Request validation  

---

## 🛡️ Security & Compliance

Because Ollama runs locally, this provider is ideal for:

- Sensitive data  
- Offline environments  
- Internal‑only workflows  
- Zero‑trust architectures  

The provider enforces GitDigital’s governance rules:

- All requests are logged  
- All responses are normalized  
- Errors are mapped to standard types  
- No raw provider errors leak to the user  
- Model metadata is versioned  

---

## 🧪 Testing Architecture

The provider includes:

- Unit tests for request formatting  
- Mocked tests for streaming  
- Error‑mapping tests  
- Integration tests (optional)  

Tests follow GitDigital’s standard:

- Modular  
- Clear  
- Error‑visible  
- Easy to debug  
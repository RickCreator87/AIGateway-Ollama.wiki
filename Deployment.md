# 🚀 Deployment

The Ollama AI Assistant can run locally for development or on a dedicated server for production workloads. This page explains how to deploy the provider in real environments, manage models, scale performance, and maintain governance alignment across the GitDigital AI Gateway.

Deployment is intentionally simple and modular — the provider behaves the same way regardless of where it runs.

---

## 🧱 Deployment Models

The Ollama provider supports three deployment modes:

1. Local Development
- Ideal for contributors  
- Fast iteration  
- Zero external dependencies  
- Perfect for testing new models or personalities  

2. Remote Server Deployment
- Centralized model hosting  
- Shared access for teams  
- Stable, predictable performance  
- Good for internal tools and assistants  

3. Dockerized Deployment
- Reproducible environments  
- Easy to scale  
- Works well in CI or container‑based infrastructure  

---

## 🖥️ Local Deployment (Development Mode)

This is the simplest setup.

Start the Ollama server
`
ollama serve
`

Pull your models
`
ollama pull llama3
`

Run the GitDigital AI Gateway
`
python main.py
`

The provider will automatically detect the local server at:

`
http://localhost:11434
`

This mode is perfect for:
- Testing  
- Debugging  
- Prompt engineering  
- Contributor onboarding  

---

## 🌐 Remote Server Deployment (Production Mode)

For production, you can run Ollama on a dedicated machine or VM.

1. Install Ollama on the server
Same steps as local installation.

2. Start the server
`
ollama serve
`

3. Open the port
Ensure port 11434 is accessible to your internal network.

4. Configure the gateway
In your .env:

`
OLLAMA_HOST=http://your-server-ip:11434
`

5. Pull models on the server
`
ollama pull llama3
`

6. Restart the gateway
The provider will now route requests to the remote server.

---

## 🐳 Docker Deployment

Docker is ideal for:
- Production  
- CI environments  
- Shared compute nodes  
- Reproducible builds  

Run Ollama in Docker
`
docker run -d -p 11434:11434 ollama/ollama
`

Pull models inside the container
`
docker exec -it <container-id> ollama pull llama3
`

Configure the gateway
`
OLLAMA_HOST=http://localhost:11434
`

---

## 📦 Model Management

List installed models
`
ollama list
`

Pull a new model
`
ollama pull mistral
`

Remove a model
`
ollama rm llama3
`

Update a model
Re‑pull it:

`
ollama pull llama3
`

Custom models
Place your Modelfile in the repo and build:

`
ollama create mymodel -f Modelfile
`

---

## 📈 Scaling Considerations

CPU vs GPU
- CPU works for small/medium models  
- GPU recommended for large models  

Memory
- 8GB minimum  
- 16GB+ recommended  
- 32GB+ for large models  

Concurrency
Ollama handles multiple requests but:
- Heavy models may queue  
- Use multiple servers for high throughput  

Load Balancing
You can run multiple Ollama servers and load‑balance them at the gateway level.

---

## 🛡️ Governance & Logging in Production

The GitDigital AI Gateway enforces:

- Request logging  
- Response logging  
- Error normalization  
- Provider selection rules  
- Safety and compliance filters  

The Ollama provider inherits all of this automatically.

No special configuration is required.
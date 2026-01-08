# 🐛 Troubleshooting

The Ollama AI Assistant is generally stable and predictable, but issues can arise from model setup, server configuration, or provider integration. This page provides a clear, GitDigital‑style troubleshooting workflow to help contributors diagnose and resolve problems quickly.

Every issue is broken down into:
- Symptoms  
- Likely causes  
- How to fix it  
- How to prevent it  

This ensures contributors always know what’s happening and why.

---

## 🧭 Quick Troubleshooting Flow (GitDigital Standard)

Follow this sequence before diving into deeper debugging:

`
1. Is the Ollama server running?
2. Is the model pulled?
3. Does a direct API call work?
4. Does the provider work through the gateway?
5. Do provider tests pass?
6. Check logs for details.
`

This flow isolates issues cleanly and avoids guesswork.

---

## ❌ Issue: “Connection refused” or “Server unreachable”

Symptoms
- Provider errors  
- Curl requests fail  
- Gateway logs show connection failures  

Likely Causes
- Ollama server not running  
- Wrong host/port  
- Firewall or network block  

Fix
Start the server:

`
ollama serve
`

Verify the host:

`
echo $OLLAMA_HOST
`

Default should be:

`
http://localhost:11434
`

Prevention
- Add ollama serve to your dev startup script  
- Use .env templates for consistent configuration  

---

## ❌ Issue: “Model not found”

Symptoms
- Error: ModelNotFoundError  
- Ollama returns: model not found  

Likely Causes
- Model not pulled  
- Typo in model name  
- Wrong model configured in .env  

Fix
List installed models:

`
ollama list
`

Pull the missing model:

`
ollama pull llama3
`

Prevention
- Use model names exactly as listed  
- Keep .env files version‑controlled  

---

## ❌ Issue: Provider returns empty or malformed output

Symptoms
- Blank responses  
- Partial responses  
- JSON parsing errors  

Likely Causes
- Model crashed  
- Streaming interrupted  
- Unexpected provider output  

Fix
Restart the server:

`
pkill ollama
ollama serve
`

Test direct output:

`
curl http://localhost:11434/api/generate -d '{"model":"llama3","prompt":"test"}'
`

Prevention
- Avoid running too many heavy models simultaneously  
- Ensure enough RAM is available  

---

## ❌ Issue: Slow responses or timeouts

Symptoms
- Long delays  
- Timeout errors  
- Gateway logs show slow provider responses  

Likely Causes
- Large model on CPU  
- Insufficient RAM  
- High concurrency  
- Server under load  

Fix
Try a smaller model:

`
ollama pull mistral
`

Or increase timeout settings in the gateway config.

Prevention
- Use GPU servers for large models  
- Load‑balance across multiple Ollama instances  

---

## ❌ Issue: Streaming stops mid‑response

Symptoms
- Stream cuts off  
- Missing tokens  
- Incomplete output  

Likely Causes
- Network hiccup  
- Model crash  
- Provider timeout  

Fix
Check server logs:

`
~/.ollama/logs
`

Restart the server:

`
ollama serve
`

Prevention
- Use stable models for production  
- Avoid running multiple heavy models concurrently  

---

## ❌ Issue: Gateway selects wrong provider

Symptoms
- Request routed to OpenAI, Claude, etc.  
- Ollama not used even when expected  

Likely Causes
- Provider not registered  
- Wrong provider name  
- Routing rules override selection  

Fix
Check provider registry:

`python
PROVIDERS = {
    "ollama": OllamaProvider(),
    ...
}
`

Ensure your request includes:

`
provider="ollama"
`

Prevention
- Keep provider names consistent  
- Document routing rules clearly  

---

## 🧪 When All Else Fails: Full Diagnostic Script

Run the GitDigital diagnostic script:

`
python scripts/test_provider.py --provider ollama --diagnose
`

This checks:
- Server connectivity  
- Model availability  
- Streaming behavior  
- Error mapping  
- Response normalization  
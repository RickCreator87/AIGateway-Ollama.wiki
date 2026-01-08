# 🧪 Testing & Validation

The Ollama AI Assistant includes a full testing and validation workflow to ensure reliability, governance alignment, and predictable behavior across environments. This page explains how to run tests, validate provider behavior, debug issues, and confirm that the provider meets GitDigital’s standards.

Testing is intentionally modular and transparent — contributors should always know what failed, why it failed, and how to fix it.

---

## 🧱 Testing Philosophy (GitDigital Standard)

All GitDigital providers follow the same testing principles:

- Modular — each component is tested independently  
- Error‑visible — failures show clear, actionable messages  
- Governance‑aligned — tests enforce compliance rules  
- Contributor‑friendly — easy to run locally  
- CI‑ready — integrates cleanly with GitDigital’s pipelines  

The Ollama provider is no exception.

---

## 🧪 Test Types

The provider includes several categories of tests:

1. Unit Tests
Validate individual components:
- Request formatting  
- Response parsing  
- Error mapping  
- Model metadata  

2. Streaming Tests
Ensure:
- Tokens stream correctly  
- Chunks are normalized  
- No malformed output is emitted  

3. Error Handling Tests
Simulate:
- Server offline  
- Model not found  
- Timeout conditions  
- Unexpected provider responses  

4. Integration Tests (Optional)
Run against a real Ollama server to validate:
- End‑to‑end behavior  
- Model compatibility  
- Performance characteristics  

---

## ▶️ Running Tests Locally

Inside the GitDigital fork:

`
pytest providers/ollama/tests
`

Or run the entire suite:

`
pytest
`

If you want verbose output:

`
pytest -vv
`

---

## 🧪 Manual Validation (Recommended for Contributors)

Before submitting changes, contributors should manually validate the provider.

1. Confirm the server is running
`
ollama serve
`

2. Test a direct request
`
curl http://localhost:11434/api/generate -d '{
  "model": "llama3",
  "prompt": "Hello from GitDigital!"
}'
`

3. Test through the gateway
`
python scripts/test_provider.py --provider ollama --prompt "Test message"
`

4. Test streaming
`
python scripts/test_provider.py --provider ollama --prompt "Stream test" --stream
`

---

## 🛡️ Governance Validation

The provider must comply with GitDigital’s governance rules:

✔️ Response normalization
All responses must follow the unified schema.

✔️ Error mapping
No raw provider errors should reach the user.

✔️ Logging
Requests and responses must be logged according to GitDigital standards.

✔️ Safety alignment
The provider must not bypass safety or compliance layers.

Tests enforce these rules automatically.

---

## 🐛 Debugging Workflow (GitDigital Style)

If something fails, follow this step‑by‑step debugging flow:

1. Check the Ollama server
`
ps aux | grep ollama
`

2. Confirm the model is pulled
`
ollama list
`

3. Test direct API call
If this fails, the issue is with Ollama, not the provider.

4. Test through the gateway
If this fails, the issue is with the provider.

5. Run provider tests
`
pytest providers/ollama/tests -vv
`

6. Check logs
The gateway logs will show:
- Request payload  
- Provider selection  
- Error details  
- Timing information  

This workflow is consistent across all GitDigital providers.
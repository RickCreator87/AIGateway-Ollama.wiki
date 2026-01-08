

# 📝 Changelog

This page documents all updates to the GitDigital fork of the Ollama AI Assistant.  
Every change — from bug fixes to model updates to governance improvements — is recorded here to ensure transparency, traceability, and contributor clarity.

The format follows GitDigital’s standard release structure:
- Version
- Date
- Type (Added, Changed, Fixed, Removed)
- Description
- Contributor (optional)

---

## 📌 Versioning Policy

The GitDigital fork uses semantic versioning:

`
MAJOR.MINOR.PATCH
`

- MAJOR — Breaking changes  
- MINOR — New features, improvements  
- PATCH — Bug fixes, small adjustments  

All releases must:
- Pass CI  
- Meet governance requirements  
- Include updated tests when needed  
- Be documented here  

---

## 🧾 Changelog Entries

Below is the initial structure. You can expand it as the project evolves.

---

v1.0.0 — Initial GitDigital Fork
Date: YYYY‑MM‑DD  
Type: Added  
Details:
- Forked from upstream Ollama provider  
- Implemented GitDigital provider contract  
- Added unified request/response normalization  
- Added governance‑aligned logging  
- Added error mapping (connection, timeout, model not found, malformed output)  
- Added model metadata registry  
- Added streaming support  
- Added contributor‑friendly setup scripts  
- Added full test suite (unit, streaming, error handling)  
- Added documentation and wiki structure  

---

v1.0.1 — Stability & Developer Experience Improvements
Date: YYYY‑MM‑DD  
Type: Fixed / Improved  
Details:
- Improved error messages for missing models  
- Added clearer timeout handling  
- Updated troubleshooting messages  
- Improved streaming chunk normalization  
- Added diagnostic script for contributors  

---

v1.1.0 — Model & Performance Enhancements
Date: YYYY‑MM‑DD  
Type: Added / Changed  
Details:
- Added support for new Ollama models (Llama 3, Mistral updates, etc.)  
- Improved performance on large prompts  
- Added optional GPU detection  
- Updated model metadata schema  

---

v1.2.0 — Governance & Compliance Update
Date: YYYY‑MM‑DD  
Type: Changed  
Details:
- Updated provider to align with GitDigital’s latest governance rules  
- Improved logging structure for audit trails  
- Added safety‑aligned prompt preprocessing  
- Updated system prompt template  

---

## 🧭 How to Add a New Entry

When submitting a PR that changes provider behavior:

1. Add a new version entry  
2. Include:
   - Version number  
   - Date  
   - Type  
   - Clear description  
3. Ensure CI passes  
4. Ensure documentation is updated  

This keeps the fork transparent, auditable, and contributor‑friendly.
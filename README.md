
# Run Claude Code for FREE (No Anthropic API Key)

I set this up to run Claude Code using free models instead of paying for Anthropic API usage.

---

## What This Does

Claude Code normally requires a paid API.

This setup routes its requests to:

- OpenRouter (free + paid models)
- Local models (LM Studio / llama.cpp)

So you can use Claude Code without paying for Claude.

---

## Why This Matters

- No API cost while learning or building  
- Experiment freely with AI workflows  
- Build automation systems without financial pressure  
- Understand how AI systems actually work under the hood  

---

## How It Works

Claude Code → Local Proxy → Your Model (OpenRouter / Local)

The proxy mimics Anthropic’s API and redirects requests to other providers.

---

## Setup (Simple)

### 1. Clone
```bash

git clone https://github.com/ahmedasif63/claude-code-free-backend.git  
cd claude-code-free-backend
```


### 2. Create .env
```bash
cp .env.example .env
```
### 3. Add your OpenRouter key
```bash
OPENROUTER_API_KEY="your-key"  
MODEL="open_router/stepfun/step-3.5-flash:free"  
MODEL_OPUS="open_router/stepfun/step-3.5-flash:free"  
MODEL_SONNET="open_router/stepfun/step-3.5-flash:free"  
MODEL_HAIKU="open_router/stepfun/step-3.5-flash:free"  
```
### 4. Start the proxy
```bash
uv run uvicorn server:app --host 0.0.0.0 --port 8082
```
### 5. Run Claude Code
```bash
ANTHROPIC_BASE_URL="http://localhost:8082" ANTHROPIC_AUTH_TOKEN="freecc" claude
```
---

## Example Use Cases

- Build scripts faster  
- Automate workflows  
- Prototype AI tools  
- Create coding agents without API costs  

---

## Important Notes

- This does NOT use real Claude models  
- Performance depends on the model you configure  
- Some advanced features may be less reliable depending on the model  

---

## Why I Built This

I’m learning AI automation and agent systems.

This setup helps:
- remove cost as a barrier  
- experiment faster  
- build real-world automation systems  

---

## Disclaimer

This project is based on existing open-source work and adapted for easier setup and practical usage.

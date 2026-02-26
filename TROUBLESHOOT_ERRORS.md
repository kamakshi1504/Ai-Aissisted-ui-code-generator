# Error Troubleshooting Guide

## Current Errors

### 1. "Error assembling prompt" (generateCode.ts:68)
### 2. "Connection closed 4332" (generateCode.ts:74) 
### 3. "/api/screenshot: 500 Internal Server Error"
### 4. "Error: Failed to capture screenshot" (UrlInputSection.tsx:51)

---

## How to Fix

### Step 1: Check Backend Logs

Restart the backend and look at the terminal output:

```bash
cd backend
poetry run uvicorn main:app --reload --port 7001
```

**Look for:**
- The actual error message after "DEBUG: Error assembling prompt:"
- Any Python exception stack traces
- Check for missing imports or configuration issues

---

## Common Issues & Solutions

### Issue 1: Missing or Invalid API Keys

**Symptoms:**
- "No OpenAI or Anthropic API key found"
- "Error assembling prompt"

**Solution:**
```bash
# In backend/.env, ensure you have:
OPENAI_API_KEY=sk-your-actual-key
ANTHROPIC_API_KEY=sk-ant-your-actual-key
```

Then restart the backend:
```bash
# Kill current process (Ctrl+C)
# Restart:
poetry run uvicorn main:app --reload --port 7001
```

---

### Issue 2: Screenshot API Error (/api/screenshot returns 500)

**Symptoms:**
- "Error: Failed to capture screenshot"
- "/api/screenshot:1 Failed to load resource: 500"

**Causes:**
1. Missing screenshot API key (screenshotone.com)
2. Invalid URL format
3. Invalid screenshot API credentials

**Solutions:**

**Option A: Get Screenshot API Key**
```
1. Go to https://screenshotone.com
2. Sign up for free account
3. Get your API key
4. In frontend, click Settings (gear icon)
5. Enter your screenshot API key
6. Try again
```

**Option B: Use Without Screenshot Feature**
- Upload images directly instead of using URL input
- Use "Image Upload" tab instead of "URL Input"

---

### Issue 3: Token Limit Changes

**Current Token Limits (Recently Changed):**
- All models: `max_tokens = 1000`
- This reduced from 4096-20000 per model

**If You're Getting Token Errors:**
- This is EXPECTED with the 1000 token limit
- Code generation will be more concise
- If outputs seem truncated, increase token limit in:
  - `backend/models/openai_client.py`
  - `backend/models/claude.py`
  - `backend/models/gemini.py`

To temporarily test with higher limits:
```python
# In openai_client.py, line 38:
params["max_tokens"] = 2000  # Change from 1000
```

---

## Debug Steps

### Step 1: Verify Backend is Running
```bash
cd backend
poetry run uvicorn main:app --reload --port 7001
```

You should see:
```
INFO:     Uvicorn running on http://127.0.0.1:7001
```

### Step 2: Check Environment Variables
```bash
# In backend directory
cat .env  # Check all keys are present
echo $OPENAI_API_KEY  # Should print your key (first 5 chars)
```

### Step 3: Test API Directly
```bash
# Test the health endpoint
curl -X GET http://localhost:7001/

# Should return some response (not 404)
```

### Step 4: Check Frontend Configuration
```bash
# In frontend
cat .env.local

# Should have:
VITE_HTTP_BACKEND_URL=http://localhost:7001
VITE_WS_BACKEND_URL=ws://localhost:7001
```

### Step 5: Restart Both Services

**Backend:**
```bash
cd backend
poetry run uvicorn main:app --reload --port 7001
```

**Frontend (new terminal):**
```bash
cd frontend
yarn dev
```

Then visit: `http://localhost:5173`

---

## Improved Error Messages

I've updated the error handling to show actual error messages instead of generic ones.

**What Changed:**
- `generate_code.py` line 430 now prints full error stacktrace
- Look in backend terminal for "DEBUG:" messages with actual errors

**Example:**
```
DEBUG: Error assembling prompt: 'gpt-4.1-2025-04-14' is not a valid OpenAI model
Traceback (most recent call last):
  File "backend/routes/generate_code.py", line 416, ...
```

---

## Model Configuration

### Current Model Setup
- Number of variants: `1` (reduced from 4)
- Max tokens: `1000` (reduced from up to 20000)

### If Models Aren't Initializing
Check `backend/llm.py` for model definitions. The models being used are:
- OpenAI: `gpt-4.1-2025-04-14`
- Claude: `claude-3-7-sonnet-20250219`
- Gemini: `gemini-2.0-flash`

---

## Quick Reset

If everything is broken, try this complete reset:

```bash
# Backend
cd backend
rm -rf __pycache__
poetry install --no-cache
poetry run uvicorn main:app --reload --port 7001

# Frontend (new terminal)
cd frontend
rm -rf node_modules package-lock.json
yarn install
yarn dev
```

---

## Still Not Working?

**Check these files:**
1. `backend/.env` - All API keys present?
2. `backend/config.py` - NUM_VARIANTS = 1 ✓
3. `backend/models/openai_client.py` - max_tokens = 1000 ✓
4. `backend/models/claude.py` - max_tokens = 1000 ✓
5. `backend/models/gemini.py` - max_output_tokens = 1000 ✓
6. `frontend/.env.local` - Correct backend URLs?

**Look at backend terminal for:**
```
DEBUG: Error assembling prompt: [ACTUAL ERROR HERE]
```

This will tell you exactly what's wrong.

---

## FAQ

**Q: Why is `/api/screenshot` returning 500?**  
A: You need a screenshotone.com API key and need to enter it in the frontend settings.

**Q: Why are generations so short now?**  
A: Token limit was reduced to 1000 max. Increase in model files if needed.

**Q: Why is WebSocket closing with code 4332?**  
A: This means an error occurred during generation. Check backend logs.

**Q: How do I see the real error message?**  
A: Look at the backend terminal. Search for "DEBUG:" in the output.

---

**Version:** 1.0  
**Updated:** February 19, 2026  
**Status:** Ready for debugging

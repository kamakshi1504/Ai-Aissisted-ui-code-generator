# Fix "Method Not Allowed" Error for Screenshot API

## 🔴 The Error
```
{"detail":"Method Not Allowed"}
```

This means the `/api/screenshot` endpoint is not accepting POST requests.

---

## ✅ How to Fix

### Step 1: Restart Backend
Kill the backend process (Ctrl+C) and restart:

```bash
cd backend
poetry run uvicorn main:app --reload --port 7001
```

**Look for output:**
```
INFO:     Uvicorn running on http://127.0.0.1:7001
```

### Step 2: Test Endpoint is Working

**Option A: Using curl (in new terminal):**
```bash
curl -X POST http://localhost:7001/api/screenshot \
  -H "Content-Type: application/json" \
  -d '{"url":"google.com","apiKey":"test123"}'
```

**Expected Response:**
- ✅ Either: `{"url":"data:image/png;base64,..."}` (success)
- ✅ Or: `{"detail":"Error taking screenshot"}` (API key invalid but endpoint works)
- ❌ If you get: `{"detail":"Method Not Allowed"}` → Continue below

**Option B: Using Python:**
```bash
python3 << 'EOF'
import requests

response = requests.post(
    'http://localhost:7001/api/screenshot',
    json={"url": "google.com", "apiKey": "test123"}
)
print(response.status_code)
print(response.text)
EOF
```

### Step 3: Check Health Endpoint

Test the health check endpoint:
```bash
curl -X GET http://localhost:7001/api/screenshot/health
```

**Expected Response:**
```json
{"status":"ok","message":"Screenshot service is running"}
```

If this works → `/api/screenshot` POST should also work.

---

## 🔧 Common Causes & Fixes

### Cause 1: Backend Not Restarted
**Fix:** Kill backend (Ctrl+C) and restart
```bash
poetry run uvicorn main:app --reload --port 7001
```

### Cause 2: Router Not Included
Backend might not have the screenshot router registered.

**Check this in backend/main.py:**
```python
from routes import screenshot  # ✅ Must exist

app.include_router(screenshot.router)  # ✅ Must exist
```

If missing, add it:
```python
# Add this after line 8
from routes import screenshot

# Add this after line 24
app.include_router(screenshot.router)
```

### Cause 3: Route Defined Wrong
The route should be:
```python
@router.post("/api/screenshot")  # ✅ Correct
async def app_screenshot(request: ScreenshotRequest):
```

NOT:
```python
@app.post("/api/screenshot")     # ❌ Wrong (uses app instead of router)
```

### Cause 4: Pydantic Model Wrong
Check `backend/routes/screenshot.py` has:
```python
class ScreenshotRequest(BaseModel):
    url: str
    apiKey: str  # ✅ Must match frontend field names
```

### Cause 5: Wrong HTTP_BACKEND_URL
In frontend, check `src/config.ts`:
```typescript
export const HTTP_BACKEND_URL =
  import.meta.env.VITE_HTTP_BACKEND_URL || "http://127.0.0.1:7001";
  // ✅ Must be http://127.0.0.1:7001 or match your backend port
```

---

## 📋 Debug Checklist

After restart, verify all of these:

- [ ] Backend running: `http://localhost:7001` (shows something, not connection refused)
- [ ] Health check works: `http://localhost:7001/api/screenshot/health`
- [ ] POST with curl works: `curl -X POST http://localhost:7001/api/screenshot ...`
- [ ] Frontend config correct: `HTTP_BACKEND_URL = http://localhost:7001`
- [ ] Backend `main.py` includes screenshot router
- [ ] Screenshot route uses `@router.post()` not `@app.post()`

---

## 🎯 If It Still Doesn't Work

Look at **backend terminal output** for:

```
Screenshot request received: url=...
```

If you see this → endpoint is working!

If you don't see this → request not reaching backend → check:
1. Frontend is hitting correct URL
2. CORS not blocking it (should be allowed with `allow_origins=["*"]`)
3. Browser console for network errors

---

## Complete Restart (Nuclear Option)

If nothing works:

```bash
# Backend
cd backend
rm -rf __pycache__ .pytest_cache
poetry install --no-cache
poetry run uvicorn main:app --reload --port 7001

# Frontend (new terminal)
cd frontend
rm -rf node_modules package-lock.json
yarn install
yarn dev
```

Then test again at `http://localhost:5173`

---

**Version:** 1.0  
**Status:** Ready for debugging

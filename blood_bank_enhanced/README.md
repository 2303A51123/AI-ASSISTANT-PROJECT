# 🩸 RaktaSetu — Blood Bank Emergency Connector

## ⚡ Setup in 3 Steps

### Step 1 — Install Flask
```
pip install flask
```

### Step 2 — Add your API Key
Open app.py, go to LINE 10:
```python
ANTHROPIC_API_KEY = "YOUR_API_KEY_HERE"
```
Replace with your real key from: https://console.anthropic.com → API Keys → Create Key

### Step 3 — Run
```
python app.py
```
Open browser → http://localhost:5000

---
## Features
- 🔐 Login / Register
- 🔍 Find Donors with blood type + city search
- 🚨 Emergency Request with hospital & city dropdowns (80+ hospitals, 100+ cities)
- 🤖 AI Chat with live donor database
- 💬 WhatsApp contact links

# Task: Solve error in Placement Strategist project

## Current Status
- [x] Identified root causes: Incomplete venv deps (pydantic-core build fail), missing/invalid GROQ_API_KEY in backend/.env
- [ ] User confirmation on exact error/traceback
- [ ] Recreate clean venv (blocked by Windows cmd permission quirks with rd /s /q)

## Remaining Steps from Plan
1. Manually delete backend/venv folder (permission issue - close VSCode/Python processes if locked)
2. Run: cd placement-strategist/backend && python -m venv venv && venv\\Scripts\\activate && pip install --upgrade pip && pip install -r requirements.txt
3. Get free Groq API key from https://console.groq.com/keys → edit backend/.env to GROQ_API_KEY=your_key_here
4. Test backend: venv\\Scripts\\activate && uvicorn main:app --reload
5. Test frontend (new terminal): cd frontend && npm install && npm run dev
6. Verify: Open http://localhost:3000 (frontend proxies backend)

## Troubleshooting
- Pip fail again? Install Rust: https://rustup.rs/ (for pydantic-core)
- .env key invalid → API routes 500 on /resume etc.
- DB fine (SQLite local).

Run step-by-step in new PowerShell/VSCode terminal.

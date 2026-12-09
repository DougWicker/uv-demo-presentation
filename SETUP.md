# UV Demo – Three Repository Setup

## Your Session Structure

### **Repo 1: Presentation Materials** 
📂 `uv-demo-presentation/`

**What's in it:**
- `README.md` – Full presenter notes with timing and flow
- `COMMANDS.md` – UV command reference guide  
- `FAQ.md` – 12 anticipated team questions
- `INDEX.md` – Session checklist and prep guide

**Your use:** Reference these while presenting. All materials in one place.

---

## **Demo 1: Create Locally (No Repo)**
📝 **Demo 1: Starting a New Project (2–3 min)**

**During session:**
```powershell
# You live-create a new project from scratch
uv init my_etl_project
cd my_etl_project
uv add pandas
uv add --dev pytest

# Show the generated pyproject.toml
cat pyproject.toml

# Run it
uv run python main.py
```

**Takeaway:** "I can bootstrap a complete project in seconds"

---

### **Repo 2: Existing UV Project**
📂 `uv-demo/` (or push to GitHub as `uv-demo-existing`)

**What's in it:**
- `pyproject.toml` – Full UV configuration with comments
- `uv.lock` – Locked dependencies (reproducible)
- `src/etl_demo/main.py` – Working ETL pipeline with pandas
- `tests/test_transform.py` – Pytest tests
- `.python-version` – Specifies Python 3.11
- `data/input.csv` – Sample data for the ETL

**Demo 2: Cloning Existing UV Project (1–2 min)**

```powershell
git clone https://github.com/DougWicker/uv-demo.git
cd uv-demo
uv sync --locked
uv run python -m etl_demo.main
uv run pytest
```

**Takeaway:** "My teammate's setup works perfectly for me (identical versions)"

---

### **Repo 3: Legacy Project with requirements.txt**
📂 `uv-demo-legacy/`

**What's in it:**
- `requirements.txt` – Traditional pip-style dependencies
- `transform.py` – Simple pandas transformation script
- No `pyproject.toml` (yet)
- README explaining both quick and full migration

**Demo 3: Migrating from requirements.txt (1–2 min)**

```powershell
git clone https://github.com/DougWicker/uv-demo-legacy.git
cd uv-demo-legacy

# Quick option: Use UV with existing requirements.txt
uv pip install -r requirements.txt
uv run python transform.py

# (Optional) Then migrate when ready
# uv init
# uv add pandas
# uv sync
```

**Takeaway:** "No forced cutover—we can adopt gradually"

---

## Timing Breakdown

| Activity | Time | Repo |
|----------|------|------|
| **Section 1: Context & What is UV** | 0–2 min | Presentation materials |
| **Section 2: Project Files walkthrough** | 2–5 min | Presentation materials |
| **Demo 1: Create new project** | 5–8 min | Live (no repo) |
| **Demo 2: Clone existing** | 8–10 min | `uv-demo` |
| **Demo 3: Migrate from requirements.txt** | 10–13 min | `uv-demo-legacy` |
| **Section 4: Takeaways** | 14–15 min | Presentation materials |

---

## Before Your Session

### Setup Checklist
- [ ] Clone `uv-demo` locally (Demo 2)
- [ ] Clone `uv-demo-legacy` locally (Demo 3)
- [ ] Have `uv-demo-presentation` open in your editor for notes
- [ ] Test that `uv sync --locked` works in both repos
- [ ] Verify `uv run` commands work in both repos
- [ ] Have Windows PowerShell open (or your shell of choice)
- [ ] Zoom/projector setup tested

### Commands to Test Before Session
```powershell
# Test Demo 2
cd uv-demo
uv sync --locked
uv run python -m etl_demo.main
uv run pytest

# Test Demo 3
cd uv-demo-legacy
uv pip install -r requirements.txt
uv run python transform.py
```

---

## Why This Structure Works

✅ **Clean separation**: Docs, demo scenarios, legacy migration  
✅ **No context confusion**: Each repo is a single scenario  
✅ **Realistic**: Demo 2 and 3 show actual `git clone` workflow  
✅ **Flexible**: Demo 1 is live creation (more authentic than cloning)  
✅ **Team onboarding**: After session, team has three templates to reference  

---

## For GitHub

When ready to push to GitHub:

```powershell
# Repo 1: Presentation (public)
cd uv-demo-presentation
git remote add origin https://github.com/YOUR-ORG/uv-demo-presentation.git
git push -u origin main

# Repo 2: Existing project (public)
cd ../uv-demo
git remote add origin https://github.com/YOUR-ORG/uv-demo.git
git push -u origin main

# Repo 3: Legacy migration (public)
cd ../uv-demo-legacy
git remote add origin https://github.com/YOUR-ORG/uv-demo-legacy.git
git push -u origin main
```

Then update the links in `uv-demo-presentation/README.md` from `YOUR-ORG` to your actual org.

---

## Quick Reference for Presenter

### Demo 1 (Create Locally)
No repo—you type commands from scratch:
```powershell
uv init my_etl_project && cd my_etl_project
uv add pandas && uv add --dev pytest
uv run python main.py
```

### Demo 2 (Clone Existing)
```powershell
git clone https://github.com/DougWicker/uv-demo.git && cd uv-demo
uv sync --locked
uv run python -m etl_demo.main && uv run pytest
```

### Demo 3 (Migrate)
```powershell
git clone https://github.com/DougWicker/uv-demo-legacy.git && cd uv-demo-legacy
uv pip install -r requirements.txt
uv run python transform.py
```

You're all set! 🚀

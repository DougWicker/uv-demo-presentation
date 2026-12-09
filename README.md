# UV ETL Demo – 15-Minute Introduction

**Presentation materials for introducing UV to your Python ETL team.**

This folder contains your presenter notes, command reference, FAQ, and session checklist. The actual demo repos are:

1. **This repo** (`uv-demo-presentation`) – Your presentation docs
2. **Demo 1** – Create locally with `uv init` during the session (no repo needed)
3. **Demo 2** – Clone [`uv-demo`](https://github.com/DougWicker/uv-demo) (complete UV project)
4. **Demo 3** – Clone [`uv-demo-legacy`](https://github.com/DougWicker/uv-demo-legacy) (requirements.txt migration)

---

## 📋 Presentation Outline (15 min)

### Section 1: Context (0–2 min)
**Legacy Python Project Management**
- Manually create a virtual environment (python -m venv .venv)
- Activate the environment manually (.venv\Scripts\activate on Windows, source .venv/bin/activate on macOS/Linux)
- Manually install dependencies (pip install -r requirements.txt)—if you forget to activate first, packages pollute the global Python environment

**What we have today:**
- Developers clone a repo
- Run `setup_venv.bat` to create `.venv` and install from `requirements.txt`
- Each developer must activate `.venv` manually
- `requirements.txt` can go stale; `pip freeze` output is brittle

**What we're moving to:**
- UV: a fast, single-tool Python package manager written in Rust
- Replaces `pip`, `venv`, and `pip-tools` in one workflow
- Deterministic via `uv.lock` (like `package-lock.json` in Node.js)
- Commands are simpler: `uv sync` and `uv run` handle environment + execution

---

## ⚡ What is UV & Why It's Better

**UV in one sentence:** 
One tool that replaces pip, venv, and setup scripts—10–100× faster, with guaranteed reproducibility.

**Key upgrades:**
| Legacy | UV |
|--------|-----|
| Clone → run `setup_venv.bat` → manually activate → run script | Clone → `uv sync --locked` → `uv run script` |
| `requirements.txt` goes stale; `pip freeze` is brittle | `uv.lock` is deterministic (committed to git) |
| Separate tools: pip, venv, pip-tools, poetry | Single unified tool: UV |
| "Works on my machine" (versions differ across team) | Guaranteed identical versions everywhere |
| Slow installs (seconds to minutes) | Fast installs (seconds, cached globally) |

**Bottom line:** UV gives you reproducibility (like Node.js `package-lock.json`) + speed, with zero extra complexity.

---

### Section 2: Project Files (2–5 min)

**Key files in this repo:**

| File | Role |
|------|------|
| `pyproject.toml` | Declares dependencies, Python version, and project metadata |
| `uv.lock` | Locked versions of all dependencies (commit to git) |
| `.python-version` | Specifies Python 3.11 for this project |
| `.venv/` | Virtual environment (do NOT commit) |
| `.gitignore` | Excludes `.venv`, `__pycache__`, etc. |

**What to commit:**
```
✓ pyproject.toml
✓ uv.lock
✓ .python-version
✓ src/, tests/, data/
```

**What NOT to commit:**
```
✗ .venv/
✗ __pycache__/
✗ *.pyc
✗ .pytest_cache/
```

---

### Section 3: Live Demo – Three Scenarios (5–13 min)

Show three real-world workflows using UV.

---

#### Demo 1: Starting a New Project (2–3 min)

**Scenario:** You're creating a brand-new ETL pipeline.

**Step 1: Initialize project structure**
```powershell
uv init my_etl_project
cd my_etl_project
```

**What it creates:**
```
my_etl_project/
├── pyproject.toml        (empty, ready for dependencies)
├── .python-version       (Python 3.11)
├── .gitignore
├── README.md
└── src/
    └── my_etl_project/
        └── __init__.py
```

**Key point:** One command scaffolds the entire project. No manual folder creation.

---

**Step 2: Add dependencies**
```powershell
uv add pandas
uv add --dev pytest
```

**What happens:**
- Edits `pyproject.toml`
- Updates `uv.lock` with exact versions
- Installs packages into `.venv`

**Expected output:**
```
 Resolved 10 packages in 0.42s
 Installed 3 packages in 0.34s
 + pandas==3.1.2
 + numpy==2.4.6
 + python-dateutil==4.0.0
```

**Compare to old workflow:** Previously = manually edit `requirements.txt` + run `pip install`. Now = one `uv add` command does both.

---

**Step 3: Code, test, commit**
```powershell
# Write your code...
# Run it
uv run python main.py

# Test it
uv run pytest

# Commit to git
git add pyproject.toml uv.lock src/
git commit -m "Initial ETL setup"
```

**What teammates will do next:** `git clone` → `uv sync --locked` → they're ready to go.

---

#### Demo 2: Cloning an Existing UV Project (1–2 min)

**Scenario:** A teammate already set up the project with UV. You clone their repo.

**Step 1: Clone and sync**
```powershell
git clone https://github.com/DougWicker/uv-demo.git
cd uv-demo
uv sync --locked
```

**What happens:**
- UV reads `uv.lock` (locked versions)
- Creates `.venv`
- Installs exact versions from `uv.lock`
- Takes ~2 seconds (cached globally)

**Expected output:**
```
Resolved 7 packages in 0.95ms
Installed 7 packages in 1.50s
```

**Key benefit:** Every developer gets identical versions. No "works on my machine" bugs.

---

**Step 2: Run the project**
```powershell
uv run python -m etl_demo.main
```

**Expected output:**
```
[OK] ETL complete: 6 rows processed
[OK] Output written to: output/output.csv

Sample output (first 3 rows):
      date  product  quantity  revenue
2026-12-01 Widget A       100    999.0
2026-12-01 Widget B        50    999.5
2026-12-02 Widget A       120   1198.8
```

---

**Step 3: Run tests**
```powershell
uv run pytest
```

**Expected output:**
```
tests/test_transform.py::test_revenue_calculation PASSED
tests/test_transform.py::test_csv_read PASSED

======================== 2 passed in 0.03s ========================
```

**That's it.** No manual `.venv` activation. No "did you install dependencies?" questions.

---

#### Demo 3: Migrating from requirements.txt (1–2 min)

**Scenario:** Old project uses `requirements.txt` + `setup_venv.bat`. You want to use UV.

**Before:** Clone → run `setup_venv.bat` → manually activate → run script

**With UV (gradual migration):**

**Step 1: Clone the legacy project**
```powershell
git clone https://github.com/DougWicker/uv-demo-legacy.git
cd uv-demo-legacy
```

**Step 2: Use UV immediately (no rewrite needed)**
```powershell
# Init and Create venv
uv init
uv venv

# Your existing requirements.txt still works
uv pip install -r requirements.txt

# Error - notice incompatible python version. Change python version
uv sync

uv pip install -r requirements.txt

uv run python transform.py

# Generate lock file
uv lock

# Remove old requirements.txt (optional)
# Now use: uv sync --locked
```

**Key insight:** No forced migration day. Use UV + `requirements.txt` now. Migrate to `pyproject.toml` + `uv.lock` later.

**Step 3: Show using venv activated as VSC interpreter.
---


---

### Section 4: Key Takeaways (14–15 min)

**Why this matters for ETL teams:**
- ✓ **Faster onboarding:** Fresh clone + `uv sync` in seconds
- ✓ **Reproducibility:** `uv.lock` guarantees identical versions across CI, local, and prod
- ✓ **Less setup friction:** No separate `venv` activation scripts
- ✓ **Single tool:** Replaces pip, venv, pip-tools, and poetry for 80% of teams
- ✓ **Backwards compatible:** Works with existing `requirements.txt` and pip repos
- ✓ **Run command with dependency lock** Imagine deploying to ephemeral server. One command ensures the environment is as per uv.lock ensuring it only runs if environment is correct.

**Next steps:**
- Install UV: https://docs.astral.sh/uv/getting-started/installation/
- Try this demo repo locally
- Docs: https://docs.astral.sh/uv/

---

## 🚀 Quick Reference for Demo Commands

```powershell
# DEMO 1: Starting a New Project
uv init my_etl_project
cd my_etl_project
uv add pandas
uv add --dev pytest
uv run python main.py
uv run pytest

# DEMO 2: Cloning Existing UV Project
git clone https://github.com/DougWicker/uv-demo.git
cd uv-demo
uv sync --locked
uv run python -m etl_demo.main
uv run pytest

# DEMO 3: Migrating from requirements.txt
git clone https://github.com/DougWicker/uv-demo-legacy.git
cd uv-demo-legacy
uv pip install -r requirements.txt    # Use existing file
uv run python transform.py
uv init my_project                     # When ready to migrate
uv add pandas                          # Add deps with uv add
uv lock                                # Generate lock file
```

---

## 📁 Repo Structure

```
uv-etl-demo/
├── README.md                 # This file (speaker notes)
├── pyproject.toml           # Project + dependencies
├── uv.lock                  # Locked versions
├── .python-version          # Python 3.11
├── .gitignore
├── data/
│   └── input.csv           # Sample dataset
├── src/
│   └── etl_demo/
│       ├── __init__.py
│       └── main.py         # ETL pipeline
└── tests/
    └── test_transform.py   # Unit tests
```

---

## 🔧 Troubleshooting

**"uv: command not found"**
- Install UV: `pip install uv` or download from https://astral.sh/uv

**"ModuleNotFoundError: No module named 'pandas'"**
- Run `uv sync` first to install dependencies

**"Python 3.11 not found"**
- UV can download it: `uv python install 3.11`
- Or install manually from python.org

**".venv not activating"**
- Use `uv run` instead of manual `.venv\Scripts\activate`
- UV handles activation automatically

---

## 📚 Additional Resources

- **UV Official Docs:** https://docs.astral.sh/uv/
- **UV vs Pip:** https://docs.astral.sh/uv/comparison/
- **Comparison with Poetry:** https://docs.astral.sh/uv/concepts/projects/

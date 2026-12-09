# UV Commands Reference

Quick reference guide for the most common UV commands used in daily development.

---

## Essential Commands (Use Daily)

### `uv sync --locked`
**What it does:** Creates/updates `.venv` and installs exact versions from `uv.lock`.

```powershell
uv sync --locked
```

**What is the `--locked` flag?**

The `--locked` flag is a safety mechanism that tells UV:
- **Use the existing `uv.lock` file** — Don't create a new one or update it
- **Install EXACTLY what's in `uv.lock`** — No package upgrades, no changes
- **Fail if `uv.lock` doesn't exist** — Prevents accidental installs from `pyproject.toml` without a lock file
- **Guarantee reproducibility** — Every developer, CI pipeline, and production gets identical versions

**Without `--locked`:**
```powershell
uv sync  # (without --locked)
```
- UV might upgrade packages if newer compatible versions exist
- Could lead to "works on my machine" issues (different versions across team)
- Might update `uv.lock` file (not ideal for consistency)

**With `--locked` (recommended for teams):**
```powershell
uv sync --locked
```
- UV uses `uv.lock` exactly as-is
- Same versions everywhere: dev, staging, production
- No surprises or surprise upgrades
- **This is production-safe**

**When to use:**
- After cloning a repo for the first time ✓ (use `--locked`)
- After pulling changes (teammates might have updated `uv.lock`) ✓ (use `--locked`)
- When `.venv` is missing or corrupted ✓ (use `--locked`)
- Adding new dependencies locally (use `uv add` instead, which updates `uv.lock`)
- Local experimentation (can use `uv sync` without `--locked`)

**Example output:**
```
Resolved 7 packages in 0.95ms
Prepared 7 packages in 2.34s
Installed 7 packages in 1.50s
```

**What gets created:**
- `.venv/` folder with Python + all dependencies
- Exact versions from `uv.lock` are installed (reproducible setup)

**Team best practice:** Always commit `uv.lock` to git. Always use `uv sync --locked` when setting up or pulling changes.

---

### `uv run <command>`
**What it does:** Runs a Python script/command inside the locked environment (auto-activates `.venv`).

```powershell
# Run a Python script
uv run python main.py

# Run your package as a module
uv run python -m etl_demo.main

# Run a tool like pytest
uv run pytest

# Run any Python command
uv run python -c "print('hello')"
```

**When to use:**
- Running scripts or tests
- Executing Python commands
- In CI/CD pipelines (no manual `.venv` activation needed)

**Benefits:**
- UV checks if `.venv` is in sync with `uv.lock` *before* running
- Automatically updates `.venv` if it's out of sync
- No need to manually activate `.venv\Scripts\activate`

**Example:**
```powershell
$ uv run python -m etl_demo.main
[OK] ETL complete: 6 rows processed
[OK] Output written to: output/output.csv
```

---

### `uv lock`
**What it does:** Regenerates `uv.lock` based on `pyproject.toml`.

```powershell
uv lock
```

**When to use:**
- After editing `pyproject.toml` (adding/removing dependencies)
- To update locked versions to latest compatible versions
- Before committing dependency changes to git

**Example workflow:**
```powershell
# 1. Edit pyproject.toml (add pandas 2.1.0)
# 2. Regenerate lock file
uv lock

# 3. Commit both files
git add pyproject.toml uv.lock
git commit -m "Add pandas 2.1.0"
```

**Output:**
```
Resolved 14 packages in 1.06s
```

---

## Setup Commands (Use When Starting)

### `uv init <project-name>`
**What it does:** Creates a new UV project with structure, `pyproject.toml`, `.gitignore`, and `.python-version`.

```powershell
uv init my_etl_project
cd my_etl_project
```

**What it creates:**
```
my_etl_project/
├── pyproject.toml        # Project metadata
├── .python-version       # Python 3.11 (default)
├── .gitignore
├── README.md
└── src/
    └── my_etl_project/
        └── __init__.py
```

**When to use:**
- Starting a new project
- Don't use this for existing repos (we already have `pyproject.toml`)

## Dependency Management

### `uv add <package>`
**What it does:** Adds a package to `pyproject.toml` and updates `uv.lock`.

```powershell
# Add pandas (latest version)
uv add pandas

# Add specific version
uv add pandas==2.1.0

# Add dev dependency (testing, linting)
uv add --dev pytest
uv add --dev ruff
```

**What happens:**
1. Edits `pyproject.toml`
2. Updates `uv.lock` with exact versions
3. Installs package into `.venv`

**Example:**
```powershell
$ uv add pandas
 Resolved 10 packages in 0.42s
 Prepared 3 packages in 0.89s
 Installed 3 packages in 0.34s
 + pandas==3.1.2
 + numpy==2.4.6
 + python-dateutil==4.0.0
```

---

### `uv pip install -r requirements.txt`
**What it does:** Installs packages from an existing `requirements.txt` file (compatibility mode).

```powershell
uv pip install -r requirements.txt
```

**When to use:**
- Migrating from old `requirements.txt` workflow
- Not ready to adopt `pyproject.toml` yet
- Quick "just works" compatibility

**Comparison:**
| Command | Creates `.venv`? | Updates `uv.lock`? | Speed |
|---------|---|---|---|
| `uv pip install -r req.txt` | No | No | Fast (mimics pip) |
| `uv sync --locked` | Yes | No (uses existing) | Very fast |
| `uv add pandas` | Yes | Yes | Fast |

---

## Utilities & Maintenance

### `uv cache clean`
**What it does:** Clears the global package cache.

```powershell
uv cache clean
```

**When to use:**
- Corrupted cache (rare)
- Freeing up disk space
- Troubleshooting installation issues

**Note:** Safe to run; packages will be re-downloaded on next install.

---

### `uv python install <version>`
**What it does:** Downloads and installs a specific Python version.

```powershell
# Install Python 3.12
uv python install 3.12

# Install multiple versions
uv python install 3.11 3.12
```

**When to use:**
- Python version not installed on your machine
- Testing code with different Python versions
- Setting up CI/CD environment

---

### `uv python list`
**What it does:** Lists all Python versions available on your system.

```powershell
uv python list
```

**Example output:**
```
cpython-3.11.9     .venv/Scripts/python.exe (active)
cpython-3.12.1     C:\Python312\python.exe
```

---

## Advanced (Less Common)

### `uv sync --all-groups`
**What it does:** Syncs all dependency groups, including dev dependencies.

```powershell
uv sync --all-groups
```

**When to use:**
- Running tests or linting (need dev tools like pytest, ruff)
- Local development (want all tools available)

**vs. `uv sync --locked`:**
- `--locked` = production only (no pytest, ruff, etc.)
- `--all-groups` = everything (dev tools included)

---

### `uv remove <package>`
**What it does:** Removes a package from `pyproject.toml` and updates `uv.lock`.

```powershell
uv remove old_package
uv remove --dev pytest  # Remove dev dependency
```

---

## Quick Reference Cheat Sheet

| Task | Command |
|------|---------|
| Clone repo & set up | `uv sync --locked` |
| Run script/test | `uv run python main.py` or `uv run pytest` |
| Add dependency | `uv add pandas` |
| Add dev tool | `uv add --dev pytest` |
| Update lock file | `uv lock` |
| Install from old `requirements.txt` | `uv pip install -r requirements.txt` |
| Start new project | `uv init myproject` |
| Clear cache | `uv cache clean` |
| Install specific Python version | `uv python install 3.12` |
| Run with all dev tools | `uv sync --all-groups && uv run pytest` |

---

## Typical Daily Workflow

```powershell
# 1. Morning: Pull latest changes
git pull

# 2. Sync dependencies (if anything changed)
uv sync --locked

# 3. Run your ETL pipeline
uv run python -m etl_demo.main

# 4. Run tests
uv run pytest

# 5. Add a new dependency (if needed)
uv add new_package

# 6. Commit your work
git add pyproject.toml uv.lock src/
git commit -m "Add new_package and update ETL logic"
```

---

## Common Mistakes & Fixes

### "uv: command not found"
```powershell
# Fix: Install UV
pip install uv
```

### "ModuleNotFoundError: No module named 'pandas'"
```powershell
# Fix: Run uv sync first
uv sync --locked
```

### ".venv is huge / taking up disk space"
```powershell
# Safe to delete and re-create
rm -r .venv
uv sync --locked  # Recreates it
```

### "I edited pyproject.toml but changes don't appear"
```powershell
# Fix: Regenerate lock file and sync
uv lock
uv sync --locked
```

### "My teammate added a dependency but my code doesn't work"
```powershell
# Fix: Sync locked versions
uv sync --locked
```

---

## Tips & Tricks

**Faster installs on first run:**
- UV caches packages globally, so second installations are faster
- Clearing cache with `uv cache clean` is not needed unless corrupted

**Multiple Python versions:**
- Use different `.python-version` per project
- UV automatically uses the right version

**CI/CD without activation:**
```bash
# Traditional way (need to activate)
source .venv/bin/activate && python main.py

# UV way (simple, clean)
uv run python main.py
```

**Running in VS Code:**
- Terminal: `uv run pytest` ← recommended (auto-checks deps)
- Run button (F5): Works but doesn't check if `.venv` is in sync
- Best practice: Use `uv run` to avoid dependency drift

---

## Still need help?

- **Official docs:** https://docs.astral.sh/uv/
- **Quick start:** https://docs.astral.sh/uv/getting-started/
- **Command reference:** https://docs.astral.sh/uv/reference/

---

Happy packaging! 🚀

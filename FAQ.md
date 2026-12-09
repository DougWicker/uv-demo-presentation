# UV ETL Demo – FAQ & Anticipated Questions

This doc addresses common questions likely to come up during or after the 15-minute demo.

---

## General Questions

### Q: Why UV instead of the current venv + setup_venv.bat approach?
**A:** 
- **Current workflow**: Clone repo → run `setup_venv.bat` → manually activate `.venv` → run commands
- **UV workflow**: Clone repo → run `uv sync --locked` → run commands (activation automatic)

UV is 10–100× faster, simpler (single tool, no batch scripts), and uses `uv.lock` for reproducibility—just like `package-lock.json` in Node.js. Everyone on the team gets identical package versions, every time.

---

### Q: Why use uv.lock? What's the benefit of a lock file?
**A:** 
- `uv.lock` locks exact versions of all dependencies (direct and transitive).
- **Benefit**: Every team member, every CI pipeline, and production runs the *exact same code* with the same package versions.
- **Without a lock file**: Two developers might get different versions of pandas or its dependencies, leading to "works on my machine" bugs.
- **With uv.lock**: Commit it to git; team clones the repo and runs `uv sync --locked` to get identical setup every time.

---

### Q: Can we use UV with our existing `requirements.txt` files?
**A:** 
Yes! This is core to our migration strategy. UV works seamlessly with `requirements.txt`:
```powershell
uv pip install -r requirements.txt
```
No need to rewrite `requirements.txt` or use `pyproject.toml` right away. You get UV's speed and benefits immediately, then migrate to `pyproject.toml` + `uv.lock` gradually when ready.

---

### Q: How does UV integrate with VS Code (Python run & debug)?
**A:**
Two workflows available:

**Option 1: Use `uv run` (recommended)**
```powershell
uv run python main.py
```
- UV checks if `.venv` is in sync with `uv.lock` *before* running
- If dependencies are out of sync, UV automatically updates them
- Guarantees the script runs with the right versions
- Best for team safety (prevents "dependency drift")

**Option 2: Traditional VS Code run button (F5)**
- Activate `.venv` manually or select it in VS Code's interpreter picker
- Press F5 to run
- Fast, but **does NOT check if dependencies match `uv.lock`**
- If a teammate added a dependency and committed `uv.lock` but you forgot to run `uv sync`, your code might fail or behave differently

**Recommendation:** Use `uv run` from the terminal for consistency. For quick debugging, F5 with `.venv` activated is fine, but always run `uv sync --locked` after pulling changes.

---

## Technical Questions


### Q: Why have `.python-version` as a separate file instead of in `pyproject.toml`?
**A:**
- `.python-version` is simpler and lighter weight for small projects: just one line (`3.11`).
- It's widely recognized by tools like UV, `pyenv`, and others—language-agnostic standard.
- `pyproject.toml` can also specify Python version (`requires-python = ">=3.11"`), but that's a *requirement range*, not a declaration of *which exact version* to use locally.
- For this team: `.python-version` says "use Python 3.11 for development"; `pyproject.toml` says "this code needs Python 3.11+".

Simple projects: use `.python-version`. Complex projects: you might use both.

---

### Q: Where does UV cache packages?
**A:**
- **Windows:** `%APPDATA%\uv\cache` (typically `C:\Users\<user>\AppData\Roaming\uv\cache`)
- **Linux/macOS:** `~/.cache/uv`
- Packages are cached globally *per machine*, so multiple projects benefit from one download.
- Use `uv cache clean` to clear the cache if needed.

---

### Q: Can I use `uv run` with Python scripts that aren't in a package?
**A:**
Yes! `uv run` works standalone:
```powershell
# Create my_script.py with imports
uv init my_script.py
uv run python my_script.py
```
Or add a `# /// script` block at the top to declare dependencies inline (PEP 723).

---

### Q: How does `uv sync` differ from `uv pip install -r requirements.txt`?
**A:**
- `uv pip install -r requirements.txt` → mimics old pip behavior, doesn't create/update `.venv`
- `uv sync` → reads `pyproject.toml` + `uv.lock`, creates/updates `.venv`, installs exact versions
- `uv sync` is *the* modern workflow; use it by default for new projects.

---

### Q: What if someone on the team doesn't have UV installed?
**A:**
- UV is a single binary; they install it: `pip install uv` or download from https://astral.sh/uv
- They don't *need* a Python interpreter pre-installed (UV can download one).
- Once installed, they clone the repo and run `uv sync --locked` — it just works.

---

### Q: Can I use both `uv sync` and manual pip in the same project?
**A:**
Not recommended. Pick one:
- Use `uv sync` → `.venv` managed by UV, all updates via `uv add` or `pyproject.toml`
- Use pip + `requirements.txt` → `.venv` created separately, updates via `pip install`

Mixing them can lead to version conflicts. Teams should standardize on one.

---

## Migration & Adoption

### Q: How hard is it to migrate a team from `requirements.txt` + venv?
**A:**
Easy, in stages:
1. **Phase 1:** Install UV on dev machines.
2. **Phase 2 (optional):** Keep using `requirements.txt`, but run `uv pip install -r requirements.txt` instead of bare `pip install`.
3. **Phase 3:** Create a `pyproject.toml`, use `uv add` to manage dependencies, commit `uv.lock`.
4. **Phase 4:** Teams use `uv sync` and `uv run` instead of manual venv activation.

No forced cutover day required.

---


## Performance & Troubleshooting

### Q: Why is my first `uv sync` slow?
**A:**
First run builds and downloads packages, which takes time. Subsequent runs are ~1–2 seconds because UV caches.

If dramatically slow:
- Check your internet connection.
- UV might be compiling wheels for your Python version (wait it out).
- Run `uv cache clean` if the cache is corrupted.

---

### Q: "Could not find a compatible Python version"
**A:**
Solutions:
1. Install Python manually from python.org
2. Let UV download it: `uv python install 3.11`
3. Update `.python-version` to match a version you have installed

---

### Q: ModuleNotFoundError after running `uv run python -m etl_demo.main`
**A:**
- Did you run `uv sync --locked` first?
- If yes, the module might not be in `pyproject.toml` or `src/`.
- Check: `ls src/` or verify imports in your script.

---

### Q: ".venv is huge / taking up disk space"
**A:**
- .venv includes Python interpreter + all site-packages.
- For typical ETL projects: 50–200 MB (pandas adds ~40 MB).
- It's safe to delete; re-run `uv sync` to restore.
- Not a blocker for most teams.

---

### Q: Can I run tests in parallel with UV?
**A:**
Yes! UV doesn't lock the `.venv` during execution. Run:
```powershell
uv run pytest -n auto
```
(requires `pytest-xdist` in `pyproject.toml`)

---

## Team & Process Questions


### Q: How do we handle different environments (dev vs. staging vs. prod)?
**A:**
UV's `uv.lock` guarantees the same versions everywhere:
- Dev: `uv sync --all-groups` (includes dev dependencies)
- Staging/Prod: `uv sync --locked` (excludes dev, uses exact versions)

Optionally, define environment-specific groups in `pyproject.toml`:
```toml
[dependency-groups]
dev = ["pytest"]
prod = ["datadog"]  # Only in production
```

---

### Q: Does UV support requirements-like pinning (e.g., `pandas>=2.0,<3.0`)?
**A:**
Yes. In `pyproject.toml`:
```toml
dependencies = [
    "pandas>=2.0,<3.0",
    "numpy==1.26.0",  # Exact
]
```

UV resolves and locks exact versions in `uv.lock`.

---

### Q: Can multiple teams/projects share a cache?
**A:**
Yes! The global cache (`~/.cache/uv` or `%APPDATA%\uv\cache`) is shared across all projects on a machine. This saves disk space and download time.

If you need an isolated cache: `UV_CACHE_DIR=./cache uv sync`

---

## Demo-Specific Questions


## Links & Resources

- **Official Docs:** https://docs.astral.sh/uv/
- **Comparison Guide:** https://docs.astral.sh/uv/comparison/
- **Installation:** https://docs.astral.sh/uv/getting-started/installation/
- **GitHub:** https://github.com/astral-sh/uv

---

## "I'm still not convinced" – Why UV?

If your team values:
- **Speed**: 10–100× faster installs than pip
- **Simplicity**: One tool replaces pip + venv + pip-tools
- **Reproducibility**: `uv.lock` guarantees identical setups
- **Less friction**: No manual `.venv` activation scripts
- **Future-proof**: The Python community is moving toward lock files (PEP 665, 751)

Then UV is worth a try. Start with one project; if the team likes it, expand.

---

## Still stuck?

- Run the demo repo commands from [README.md](/README.md)
- Check the official docs: https://docs.astral.sh/uv/
- Ask in `#python` on Slack or open an issue on GitHub

Happy packaging! 🚀

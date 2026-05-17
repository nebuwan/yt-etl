# Cheat Sheet — Git & UV

Quick reference for the two tools used to set up and manage this project.

---

## The combined mental model

| Tool | Command | What it's doing |
|---|---|---|
| uv | `uv init` | Create the project blueprint |
| uv | `uv python pin` | Lock the Python version |
| uv | `uv add` | Add an ingredient (package) |
| uv | `uv sync` | Build the environment from the blueprint |
| uv | `uv run` | Execute something inside the environment |
| git | `git add` | Select what to pack |
| git | `git commit` | Pack it with a label |
| git | `git push` | Ship it to GitHub |

---

## UV

`uv` is a fast Python package and project manager. Think of it as the tool that sets up and maintains your Python environment.

**`uv init .`**
Scaffolds a new Python project in the current folder. Generates `pyproject.toml` (your project config), `main.py` (entry point), and `.python-version`. The `.` means "set up here, not in a new subfolder."

**`uv python pin 3.13`**
Writes a `.python-version` file that locks the exact Python version for this project. Anyone who clones the repo — or any CI environment — will use the same version you developed with. Prevents "it works on my machine" version mismatch issues.

**`uv sync`**
Reads `pyproject.toml` and creates (or updates) the `.venv` virtual environment with all the required dependencies. Run this after cloning a repo or after pulling changes that added new packages. It's the uv equivalent of `npm install`.

**`uv add <package>`**
Adds a dependency to your project. Updates `pyproject.toml` and `uv.lock`, then installs the package into `.venv` immediately. Example: `uv add requests`.

**`uv remove <package>`**
Removes a dependency, cleans it from `pyproject.toml` and `uv.lock`, and uninstalls it from `.venv`. The inverse of `uv add`.

**`uv run <script>`**
Runs a script or command inside the project's virtual environment without needing to manually activate it first. Example: `uv run main.py`.

---

## Git

`git` tracks changes to your code over time and lets you sync that history to GitHub.

**`git add .`**
Stages all your files, telling Git "these are the files I want to track." The `.` means "everything in this folder." You can also stage individual files with `git add filename.py`.

**`git commit -m "message"`**
Takes a snapshot of your staged files with a message describing what changed. Think of it as saving a version you can always come back to.

**`git branch -M main`**
Renames the default branch to `main`. The `-M` forces the rename even if a branch called `main` already exists.

**`git remote add origin <url>`**
Tells your local Git where on GitHub to push to. `origin` is just the conventional nickname for your primary remote — you could name it anything, but everyone uses `origin`.

**`git push -u origin main`**
Uploads your commits to GitHub. The `-u` means "remember this location so next time I can just type `git push`" without specifying the remote and branch every time.

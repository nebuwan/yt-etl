# yt-etl

A YouTube ETL pipeline built with Python 3.13 and managed with `uv`.

---

## Project Setup

Here are the exact steps I used to bootstrap this project from scratch, along with the reasoning behind each decision.

### 1. Create or navigate to your project folder

```bash
mkdir yt-etl && cd yt-etl
# or just cd into an existing folder
```

**Why:** Everything starts here. All subsequent commands run relative to this directory.

---

### 2. Initialize the project with `uv`

```bash
uv init .
```

**Why:** `uv` is a modern, extremely fast Python package and project manager (written in Rust). Running `uv init .` scaffolds a `pyproject.toml`, a `main.py`, and a `.python-version` file — everything you need to get started without manual boilerplate. It's the equivalent of `npm init` for Python but much faster than `pip` or `poetry`.

---

### 3. Set the Python version requirement

Edit `pyproject.toml` and change:

```toml
requires-python = ">=3.13"
```

**Why:** Python 3.13 is the latest stable release and includes meaningful performance improvements. Specifying it in `pyproject.toml` documents the minimum version the project supports and lets `uv` enforce it when others install the project.

---

### 4. Pin Python 3.13

```bash
uv python pin 3.13
```

**Why:** This writes a `.python-version` file that locks the exact Python version used in this project. It ensures that anyone cloning the repo — or any CI environment — uses the same Python version you developed with, avoiding subtle version mismatch bugs.

---

### 5. Sync the environment

```bash
uv sync
```

**Why:** This creates the `.venv` virtual environment and installs all dependencies listed in `pyproject.toml`. Even with no dependencies yet, running it upfront sets up the environment so the project is immediately runnable. It's also the command you'd run after pulling new changes to stay in sync.

---

### 6. Create an empty GitHub repo

Go to GitHub and create a new repository with **nothing checked** (no README, no `.gitignore`, no license).

**Why:** If you initialize the repo with any files (like a README), GitHub creates an initial commit on `main` that your local repo doesn't have. This causes a conflict on the first push. Starting completely empty avoids that entirely.

---

### 7. Stage all files

```bash
git add .
```

**Why:** Stages everything in the project folder for the first commit. At this point that includes `main.py`, `pyproject.toml`, `.python-version`, `.gitignore`, and `uv.lock`.

---

### 8. Create the initial commit

```bash
git commit -m "initial commit"
```

**Why:** Captures the baseline state of the project before any real work begins. A clean starting point makes it easy to see exactly what changed in every subsequent commit.

---

### 9. Rename the branch to `main`

```bash
git branch -M main
```

**Why:** Git still defaults to naming the initial branch `master` on some setups. GitHub's default is `main`. Renaming it here ensures they match so the push works cleanly and the branch naming is consistent with modern conventions.

---

### 10. Connect to the remote

```bash
git remote add origin https://github.com/yourusername/your-repo.git
```

**Why:** This tells your local Git repo where the remote lives. Without this, Git has no idea where to push to. `origin` is the conventional name for the primary remote.

---

### 11. Push and set the upstream

```bash
git push -u origin main
```

**Why:** Pushes your local `main` branch to GitHub and sets it as the default upstream. The `-u` flag means future `git push` and `git pull` commands will automatically know to use `origin main` — you won't need to specify it every time.

---

## Reference

- [Git & UV Cheat Sheet](docs/cheatsheet.md) — quick reference for both tools with a combined mental model

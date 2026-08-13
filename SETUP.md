# Kaggriculture — Environment Setup

Everything needed to get a working local environment, run games, and submit agents.

The virtualenv is **not** committed (it self-ignores), so each person creates their own.

---

## 1. Python version

Use **Python 3.13**. This is deliberate, not arbitrary:

| Version | Status | Reason |
| :--- | :--- | :--- |
| 3.11 / 3.12 | Works | Fine, but `jaxlib` dropped cp311 wheels in recent releases |
| **3.13** | **Recommended** | Newest version with full wheel coverage for every dependency |
| 3.14 | **Avoid** | `pygame` 2.6.1 has no cp314 wheel and falls back to an SDL source build |

Check what you have:

```bash
python3 --version
```

### macOS: use a native interpreter

On Apple Silicon (M1/M2/M3), make sure your Python is **arm64**, not x86_64 running
under Rosetta:

```bash
python3 -c "import platform; print(platform.machine())"   # want: arm64
```

If that prints `x86_64` on an Apple Silicon Mac, **do not use that interpreter.**
`cryptography` (a required dependency) publishes no x86_64 macOS wheel, so pip falls
back to compiling it from source and the install fails without a Rust toolchain.
Anaconda's default macOS Python is a common source of this problem.

Install a native one instead:

```bash
brew install python@3.13
```

> This constraint is macOS-only. On **Linux and Windows**, x86_64 is fully supported —
> `cryptography` ships `manylinux_x86_64` and `win_amd64` wheels.

---

## 2. Create and activate the venv

From the repo root:

```bash
# macOS (Homebrew Python)
/opt/homebrew/bin/python3.13 -m venv kaggriculture

# Linux / Windows (or if python3.13 is already on PATH)
python3.13 -m venv kaggriculture
```

Activate it:

```bash
source kaggriculture/bin/activate      # macOS / Linux
kaggriculture\Scripts\activate         # Windows (cmd)
kaggriculture\Scripts\Activate.ps1     # Windows (PowerShell)
```

Your prompt should now be prefixed with `(kaggriculture)`. Deactivate with `deactivate`.

---

## 3. Install dependencies

```bash
python -m pip install -U pip setuptools wheel
python -m pip install -r requirements.txt
```

Upgrading pip **first** matters — older pip versions misresolve some of these wheels.

Roughly 190 packages install (jax, gymnasium, transformers, open_spiel, pandas...).
Every one should come from a wheel. If you see *"Building wheel for ..."* or a Rust/SDL
compile step, stop and re-check your Python version and architecture in step 1.

---

## 4. Register the Jupyter kernel

So the notebooks bind to this venv rather than a random system interpreter:

```bash
python -m ipykernel install --user --name kaggriculture --display-name "Kaggriculture (3.13)"
```

In VS Code, open a notebook and select **Kaggriculture (3.13)** in the kernel picker
(top right). If a notebook ever hangs on its first cell, it is almost always bound to a
stale or wrong kernel — reload the window and re-select.

---

## 5. Kaggle API credentials

Each person needs their own token. Generate one at
<https://www.kaggle.com/settings/api> → **"Create New Token"**.

```bash
mkdir -p ~/.kaggle
# paste the token string into this file
nano ~/.kaggle/access_token
chmod 600 ~/.kaggle/access_token
```

The `600` permissions are required — the CLI refuses a world-readable token.

Alternatives: `kaggle auth login` (browser OAuth), or `export KAGGLE_API_TOKEN=...`.

**Never commit credentials.** `~/.kaggle/` lives outside the repo; keep it that way.

---

## 6. Join the competition

Rules must be accepted on the website before you can submit. Go to
<https://www.kaggle.com/competitions/kaggriculture> and click **"Join Competition"**.

---

## 7. Verify everything

```bash
# CLI authenticated?
kaggle config view                       # should show your username

# Joined? (userHasEntered must be True)
kaggle competitions list -s kaggriculture

# Environment runs a full game?
python -c "
from kaggle_environments import make
env = make('kaggriculture')
env.run(['starter', 'random'])
print([(i, s.reward, s.status) for i, s in enumerate(env.steps[-1])])
"
```

The last command should print two players with numeric rewards and `DONE` status.
A 720-step episode takes a few seconds.

---

## 8. Submitting

Submissions need a `main.py` at the root exporting an `agent` function.

```bash
# single file
kaggle competitions submit kaggriculture -f main.py -m "v1"

# multi-file — main.py must be at the archive root
tar -czf submission.tar.gz main.py helper.py
kaggle competitions submit kaggriculture -f submission.tar.gz -m "v1"
```

Then track it:

```bash
kaggle competitions submissions kaggriculture     # get SUBMISSION_ID
kaggle competitions episodes <SUBMISSION_ID>      # get EPISODE_ID
kaggle competitions replay <EPISODE_ID>           # replay JSON
kaggle competitions logs <EPISODE_ID> 0           # agent stderr/stdout
kaggle competitions leaderboard kaggriculture -s
```

> The tutorial notebook writes `submission.py` via `%%writefile`. Rename it to `main.py`
> before submitting, or pass the correct filename.

---

## Reference files

| File | What it is |
| :--- | :--- |
| `kaggriculture-data/README.md` | Full rules: crop tables, price function, turn order |
| `kaggriculture-data/AGENTS.md` | Agent API, observation/action format, CLI workflow |
| `kaggriculture-data/starter.ipynb` | Minimal environment smoke test |
| `kaggriculture-getting-started.ipynb` | Official tutorial — builds a "Melon Maxxer" agent |

In the tutorial notebook, **skip the first cell** (`!pip install ...`). It targets
Kaggle's cloud runtime; locally it can install into the wrong interpreter. The pinned
version in `requirements.txt` already satisfies it.

---

## Troubleshooting

**`error: metadata-generation-failed` / `Checking for Rust toolchain` on macOS**
Your Python is x86_64 on Apple Silicon. Rebuild the venv with a native arm64 3.13 — see step 1.

**Notebook cell spins forever**
Stale kernel, usually after rebuilding the venv while a kernel was running. Kill it and
re-select the kernel:
```bash
pkill -f ipykernel_launcher
```

**`kaggle: command not found`**
The venv isn't activated, or use the explicit path: `./kaggriculture/bin/kaggle`.

**`403 Forbidden` on submit**
You haven't accepted the competition rules — see step 6.

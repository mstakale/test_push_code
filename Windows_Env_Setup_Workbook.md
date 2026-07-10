# Windows Environment Setup Workbook (Command Prompt + PowerShell)

Follow top to bottom. Where **CMD** and **PowerShell** differ, both are shown — pick the line for the terminal you're in. Tick the boxes as you go.

> Which terminal? Either works. **PowerShell** is more modern; **Command Prompt (cmd)** is simpler. The only real difference below is how you *activate* the virtual environment.

---

## Step 1 — Check Python is installed
- [ ] Run:
```
python --version
```
Expect `Python 3.11` or `3.12`. If you get "not recognized" or the Microsoft Store opens:
- Install from <https://www.python.org/downloads/> and **tick "Add python.exe to PATH"** during install.
- Close and reopen the terminal, then check again.

Also confirm pip:
```
pip --version
```

---

## Step 2 — Create your project folder
**CMD:**
```cmd
cd %USERPROFILE%\Desktop
mkdir genai-app
cd genai-app
```
**PowerShell:**
```powershell
cd $env:USERPROFILE\Desktop
mkdir genai-app
cd genai-app
```
- [ ] You're now inside the `genai-app` folder (your prompt shows the path).

---

## Step 3 — Create the virtual environment
A venv is an isolated Python for this project so its packages don't clash with anything else. Same command in both terminals:
```
python -m venv venv
```
- [ ] A `venv` folder appeared (check with `dir`).

---

## Step 4 — Activate the virtual environment (this differs!)

**Command Prompt (CMD):**
```cmd
venv\Scripts\activate.bat
```

**PowerShell:**
```powershell
venv\Scripts\Activate.ps1
```

✅ **Success looks like:** your prompt now starts with `(venv)`.

### PowerShell gotcha — "running scripts is disabled on this system"
If PowerShell blocks the activation script, run this once, then activate again:
```powershell
Set-ExecutionPolicy -Scope CurrentUser -ExecutionPolicy RemoteSigned
```
Type `Y` to confirm. This only allows local scripts to run — it's safe and standard. Then re-run the `Activate.ps1` line.

> Everything from here on assumes you see `(venv)` at the start of your prompt. If you close the terminal, you must re-activate (Step 4) next time.

---

## Step 5 — Upgrade pip (avoids install warnings)
```
python -m pip install --upgrade pip
```
- [ ] Ran without errors.

---

## Step 6 — Install your packages
```
pip install fastapi "uvicorn[standard]" openai streamlit python-dotenv requests
```
Add these only if your task needs them:
```
pip install chromadb pandas
```
- [ ] Installs finished (this can take a minute or two).

---

## Step 7 — Freeze dependencies to `requirements.txt`
**Azure and Docker install from this file — it's a required deliverable.**
```
pip freeze > requirements.txt
```
- [ ] `requirements.txt` now exists (check with `type requirements.txt` in CMD, or `Get-Content requirements.txt` in PowerShell).

---

## Step 8 — Create your secrets file `.env`
This holds your keys **locally only** — it must never be committed to Git.

**CMD** (creates an empty file to edit):
```cmd
type nul > .env
notepad .env
```
**PowerShell:**
```powershell
New-Item .env -ItemType File
notepad .env
```
Paste your values into Notepad, save, close:
```
AZURE_OPENAI_ENDPOINT=https://<your-resource>.openai.azure.com/
AZURE_OPENAI_API_KEY=<your-key>
AZURE_OPENAI_API_VERSION=2024-06-01
AZURE_OPENAI_DEPLOYMENT=<your-deployment-name>
```
- [ ] `.env` saved with your real values.

---

## Step 9 — Create `.gitignore` (BEFORE any git commit)
Stops secrets and junk from being committed.

**CMD:**
```cmd
notepad .gitignore
```
**PowerShell:**
```powershell
notepad .gitignore
```
Paste, save, close:
```
.env
__pycache__/
venv/
.venv/
.ipynb_checkpoints/
.vscode/
```
- [ ] `.gitignore` saved. (Confirm `.env` is listed inside it.)

---

## Step 10 — Quick smoke test (does the LLM call work?)
Create a file `test_llm.py`:
```python
import os
from dotenv import load_dotenv
from openai import AzureOpenAI

load_dotenv()
client = AzureOpenAI(
    api_key=os.environ["AZURE_OPENAI_API_KEY"],
    api_version=os.getenv("AZURE_OPENAI_API_VERSION", "2024-06-01"),
    azure_endpoint=os.environ["AZURE_OPENAI_ENDPOINT"],
)
r = client.chat.completions.create(
    model=os.environ["AZURE_OPENAI_DEPLOYMENT"],
    messages=[{"role": "user", "content": "Say hello in 5 words."}],
)
print(r.choices[0].message.content)
```
Run it:
```
python test_llm.py
```
- [ ] It printed a reply → **your environment and credentials work.** You're ready to build.

If it errors, check: `.env` values are correct, the deployment name matches Azure, and `load_dotenv()` runs before you read the vars.

---

## Step 11 — Run your app locally (once you've built it)
**FastAPI backend:**
```
uvicorn app.main:app --reload --port 8000
```
Open <http://localhost:8000/docs>

**Streamlit frontend:**
```
streamlit run streamlit_app.py
```
- [ ] App opens in the browser.

---

## Step 12 — Finishing / leaving
Deactivate the venv when done:
```
deactivate
```
Next session: reopen the terminal, `cd` into `genai-app`, and re-run **Step 4** to activate again before working.

---

## Recommended folder layout
```
genai-app\
├─ venv\                 (created by you, git-ignored)
├─ app\
│  └─ main.py            (FastAPI backend)
├─ streamlit_app.py      (frontend)
├─ test_llm.py           (smoke test)
├─ requirements.txt      (Azure reads this)
├─ .env                  (secrets — git-ignored)
├─ .gitignore
└─ README.md
```

---

## Windows troubleshooting
| Problem | Fix |
|---|---|
| `python` opens Microsoft Store / not recognized | Reinstall Python with **"Add to PATH"** ticked; reopen terminal |
| PowerShell: "running scripts is disabled" | `Set-ExecutionPolicy -Scope CurrentUser -ExecutionPolicy RemoteSigned` (Step 4) |
| No `(venv)` prefix after activating | You ran the wrong activate line — CMD uses `.bat`, PowerShell uses `.ps1` |
| `pip` installs but `import` fails | You forgot to activate the venv first — re-run Step 4 |
| `.env` values not loading | `load_dotenv()` must run **before** `os.environ[...]`; check the file is named exactly `.env` |
| Notepad saved as `.env.txt` | In Notepad's Save dialog set "Save as type" to **All Files** and name it `.env` |
| Need to start clean | Delete the `venv` folder and redo from Step 3 |

---

## The whole setup in one block (PowerShell)
```powershell
cd $env:USERPROFILE\Desktop
mkdir genai-app; cd genai-app
python -m venv venv
venv\Scripts\Activate.ps1          # if blocked: Set-ExecutionPolicy -Scope CurrentUser -ExecutionPolicy RemoteSigned
python -m pip install --upgrade pip
pip install fastapi "uvicorn[standard]" openai streamlit python-dotenv requests
pip freeze > requirements.txt
notepad .env         # add your keys
notepad .gitignore   # add .env, venv/, __pycache__/
```

## The whole setup in one block (CMD)
```cmd
cd %USERPROFILE%\Desktop
mkdir genai-app && cd genai-app
python -m venv venv
venv\Scripts\activate.bat
python -m pip install --upgrade pip
pip install fastapi "uvicorn[standard]" openai streamlit python-dotenv requests
pip freeze > requirements.txt
notepad .env
notepad .gitignore
```

# Rabobank Data Scientist — GenAI Technical Assessment Workbook

**Purpose:** A single reference you prepare *before* the test and lean on *during* it. The task will almost certainly be: *build and deploy a working GenAI application on Azure in ~2 hours* — architecture, frontend, backend, deployment. They are scoring **working software + how you work under pressure and prioritize**, not perfection.

> **The one rule that wins this test:** Get a thin, ugly, end-to-end slice *deployed and live* early. A deployed 60% app beats a beautiful 90% app that never left localhost. Deployment is where people run out of time — so do it first, not last.

---

## 0. How to use this workbook

- **Sections 1–3**: read before the test. Internalize the plan and the decision trees.
- **Sections 4–9**: your boilerplate library. Skim now, copy-paste during. Have this file open in a second window.
- **Sections 10–12**: the "make it Data-Science-flavoured", stress, and pitfalls playbook.
- Blanks marked `______` are for you to fill in when you see the actual prompt.
- Checkboxes `[ ]` are your live progress tracker during the test.

---

## 1. What this role's test is really assessing

From the JD, the signals they care about (map every decision you make back to these — say them out loud):

| JD signal | What to demonstrate in the build |
|---|---|
| "clean and reusable code" | Small functions, clear names, one module per concern, a `README` |
| "pragmatic… avoids overengineering" | Ship the simplest thing that works; don't build abstractions you don't need |
| "NLP / LLMs / GenAI applications" | A real LLM call doing something useful, prompt handling, output parsing |
| "deploy, monitor… LLMOps/MLOps in cloud production" | It runs on Azure; there's logging, a health check, config via env vars |
| "Azure, API development, containerization, vector DBs" | FastAPI endpoint, Dockerfile, deployed URL, (optional) retrieval |
| "translate business problems… product thinking" | You restate the problem, state assumptions, pick scope deliberately |
| "framework to test LLMs: latency, cost, performance" | If you have time: an eval/compare hook. This is your differentiator (see §8) |
| "communication… simplify complex ideas" | You narrate trade-offs; your README explains the *why* |
| "works under pressure, copes with stress, prioritizes" | Calm, visible prioritization; a working demo; honest about cut corners |

**They watch but won't answer questions.** So decide out loud, write assumptions in the README, and keep moving. Treating ambiguity as a decision to make (not a blocker) is itself part of the score.

---

## 2. The 2-hour battle plan (time-boxed)

Print this. Glance at it every 15 minutes. Times are targets, not laws.

| Time | Phase | Goal | Done when… |
|---|---|---|---|
| **0:00–0:10** | **Frame** | Read prompt twice. Restate it in one sentence. List assumptions + a *minimal* scope (MVP) and a *stretch* scope. | You can name the ONE thing that must work |
| **0:10–0:20** | **Set up** | Repo, venv, secrets, Azure account (help is available for this — use it fast). Confirm you can reach the LLM. | `hello world` LLM call returns text locally |
| **0:20–0:35** | **Walking skeleton** | Backend endpoint → LLM → response. Frontend that hits it. One real round-trip. | You can type input in the UI and see LLM output |
| **0:35–0:55** | **Deploy the skeleton** | Containerize + push to Azure. Get a **public URL working now**, while it's simple. | The skeleton is live on an Azure URL |
| **0:55–1:35** | **Core feature** | Build the actual use-case logic (RAG / classify / extract / compare — see §7). Redeploy. | The MVP scope works end-to-end, deployed |
| **1:35–1:50** | **Harden** | Error handling, logging, health check, env-var config, a couple of tests, README. | App doesn't crash on bad input; README explains it |
| **1:50–2:00** | **Stretch + narrate** | One stretch item (eval hook / better UI / monitoring). Tidy. Prepare your 2-min walkthrough. | You can demo + explain trade-offs |

**Rule of thumb:** if a phase overruns by >50%, cut scope, don't extend time. Falling behind → drop the stretch scope silently, protect the deploy.

### Pre-flight checklist (first 20 min)
- [ ] Restated the task in one sentence (write it here): `______`
- [ ] MVP scope (must work): `______`
- [ ] Stretch scope (nice to have): `______`
- [ ] Assumptions written down: `______`
- [ ] Git repo initialized, `.gitignore` for secrets/venv
- [ ] Virtual env + `requirements.txt` started
- [ ] LLM credentials in env vars (never hard-coded)
- [ ] One successful LLM call locally

---

## 3. Architecture decision tree (pick fast, don't agonize)

```
                       ┌─────────────────────────────┐
                       │  What UI do they require?    │
                       └─────────────────────────────┘
             "just make it work"            "proper web app"
                     │                              │
              Streamlit  ◄── DEFAULT           React/HTML + FastAPI
          (fastest GenAI UI in Python)      (only if explicitly asked)
                     │
        ┌────────────┴─────────────┐
        │  Do you need a backend    │
        │  API separate from UI?    │
        └────────────┬─────────────┘
        Not required              Required / "build an API"
             │                          │
     Streamlit calls LLM         FastAPI backend  +  thin frontend
     directly (1 process)        (2 services, or 1 container serving both)
```

**Default stack (fastest path to "deployed GenAI app"):**
- **Frontend:** Streamlit (or a minimal FastAPI + one HTML page if they want a "real" API separate from UI).
- **Backend:** FastAPI (Python) — clean, async, auto docs at `/docs`, easy to show.
- **LLM:** Azure OpenAI (they're an Azure shop — use it if provisioned; keep an OpenAI fallback in code).
- **Retrieval (if needed):** in-memory Chroma or FAISS for speed; mention Azure AI Search as the production choice.
- **Package:** Docker.
- **Deploy:** Azure Container Apps *or* Azure App Service (see §9 — pick whichever the account is set up for).

**Deployment target decision:**
- Account already has an **App Service / Web App** → deploy the container there (simplest).
- You can create resources freely → **Azure Container Apps** (modern, scales to zero, one `az` command).
- Totally stuck on Azure auth → deploy skeleton to any container host to prove it works, and say "in production this goes to Azure Container Apps via the same Dockerfile." *Working-but-not-Azure beats not-working.*

---

## 4. Backend boilerplate — FastAPI + Azure OpenAI

`app/main.py`
```python
import os, time, logging
from fastapi import FastAPI, HTTPException
from pydantic import BaseModel
from openai import AzureOpenAI, OpenAI

logging.basicConfig(level=logging.INFO)
log = logging.getLogger("genai-app")

# --- LLM client: Azure first, plain OpenAI as fallback ---
def get_client():
    if os.getenv("AZURE_OPENAI_ENDPOINT"):
        return AzureOpenAI(
            api_key=os.environ["AZURE_OPENAI_API_KEY"],
            api_version=os.getenv("AZURE_OPENAI_API_VERSION", "2024-06-01"),
            azure_endpoint=os.environ["AZURE_OPENAI_ENDPOINT"],
        ), os.environ["AZURE_OPENAI_DEPLOYMENT"]  # deployment name = "model" for Azure
    return OpenAI(api_key=os.environ["OPENAI_API_KEY"]), os.getenv("OPENAI_MODEL", "gpt-4o-mini")

client, MODEL = get_client()
app = FastAPI(title="Rabobank GenAI Demo")

class Query(BaseModel):
    text: str

@app.get("/health")           # health check — deployment platforms probe this
def health():
    return {"status": "ok", "model": MODEL}

@app.post("/generate")
def generate(q: Query):
    if not q.text.strip():
        raise HTTPException(400, "Empty input")
    t0 = time.time()
    try:
        resp = client.chat.completions.create(
            model=MODEL,
            messages=[
                {"role": "system", "content": "You are a concise, helpful assistant."},
                {"role": "user", "content": q.text},
            ],
            temperature=0.2,
        )
    except Exception as e:
        log.exception("LLM call failed")
        raise HTTPException(502, f"LLM error: {e}")
    latency = round(time.time() - t0, 2)
    usage = resp.usage
    log.info("latency=%ss prompt_tok=%s completion_tok=%s", latency,
             usage.prompt_tokens, usage.completion_tokens)
    return {
        "answer": resp.choices[0].message.content,
        "latency_s": latency,
        "tokens": {"prompt": usage.prompt_tokens, "completion": usage.completion_tokens},
    }
```

Run locally: `uvicorn app.main:app --reload --port 8000` → open `http://localhost:8000/docs`.

---

## 5. Frontend boilerplate — Streamlit (fastest) 

`streamlit_app.py`
```python
import os, requests, streamlit as st

API = os.getenv("API_URL", "http://localhost:8000")
st.set_page_config(page_title="Rabobank GenAI Demo", page_icon="🏦")
st.title("GenAI Demo")

with st.form("q"):
    text = st.text_area("Ask something", height=120)
    go = st.form_submit_button("Generate")

if go and text.strip():
    with st.spinner("Thinking…"):
        try:
            r = requests.post(f"{API}/generate", json={"text": text}, timeout=60)
            r.raise_for_status()
            data = r.json()
            st.markdown(data["answer"])
            st.caption(f"⏱ {data['latency_s']}s · tokens {data['tokens']}")
        except Exception as e:
            st.error(f"Request failed: {e}")
```

Run: `streamlit run streamlit_app.py`.
> If time is tight, **skip the separate backend** and put the LLM call directly in Streamlit — one process, one deploy. Only split into FastAPI + frontend if the task explicitly says "build an API".

**Minimal HTML frontend** (if they want plain web, no Streamlit): a single `index.html` with a `fetch()` POST to `/generate`, served by FastAPI via `StaticFiles`. Keep it to one file.

---

## 6. Retrieval / RAG module (only if the use-case needs documents)

Keep it in-memory for speed; name the production upgrade out loud.

`app/rag.py`
```python
import chromadb
from openai import AzureOpenAI  # or reuse your client

def build_index(chunks: list[str], embed_fn):
    client = chromadb.Client()
    col = client.create_collection("docs")
    col.add(ids=[str(i) for i in range(len(chunks))],
            documents=chunks,
            embeddings=[embed_fn(c) for c in chunks])
    return col

def retrieve(col, query, embed_fn, k=4):
    res = col.query(query_embeddings=[embed_fn(query)], n_results=k)
    return res["documents"][0]
```
- **Chunking:** split docs to ~500–800 tokens with overlap. Don't over-engineer.
- **Embeddings:** `text-embedding-3-small` (Azure deployment) — cheap, fast.
- **Prompt:** stuff retrieved chunks into context: *"Answer using ONLY the context below. If not present, say you don't know."* → this shows responsible-AI awareness (grounding, no hallucination).
- **Production note to say:** "In production I'd use **Azure AI Search** as the vector store and add citation of source chunks."

---

## 7. Use-case adapters — plug the core logic in fast

Whatever they hand you, it's likely one of these five. Have the shape ready:

| Prompt smells like… | Core logic | MVP in 30 min |
|---|---|---|
| "chatbot / Q&A over these docs" | RAG (§6) | retrieve top-k → grounded answer |
| "summarize / extract from text" | single structured LLM call | prompt → JSON output (Pydantic-validate) |
| "classify / route / tag" | LLM or embeddings + labels | prompt with label set → parse enum |
| "assistant that uses a tool" (agentic) | 1 function/tool + tool-calling loop | one tool (e.g. calculator/search), cap at 1–2 loops |
| "compare/evaluate models" | eval harness (§8) | run N models on inputs, table of results |

**Structured-output pattern** (impresses — shows engineering discipline):
```python
from pydantic import BaseModel
class Extract(BaseModel):
    category: str
    summary: str
# ask the model to return JSON, then: Extract.model_validate_json(resp_text)
# on failure → one retry with "return valid JSON only". Log both.
```

Fill in when you see the task:
- Detected use-case type: `______`
- The single tool/function or retrieval source I need: `______`
- Output schema (fields): `______`

---

## 8. The Data-Scientist differentiator: LLM eval / cost-latency-quality harness ⭐

This maps **directly** to the JD's stated project ("framework for testing LLMs… latency, cost, performance"). Even a tiny version of this signals you understand the actual job. Add it as your stretch goal.

`app/evaluate.py`
```python
import time

# approx $ per 1K tokens — VERIFY current Azure/OpenAI pricing on the day
PRICE = {  # {model: (prompt_per_1k, completion_per_1k)}
    "gpt-4o-mini": (0.00015, 0.0006),
    "gpt-4o":      (0.005,   0.015),
}

def score(reference: str, answer: str) -> float:
    # cheap proxy metric; swap for real eval if you have a labelled set
    ref, ans = set(reference.lower().split()), set(answer.lower().split())
    return round(len(ref & ans) / max(len(ref), 1), 2)  # token overlap ~ recall

def bench(client, models, prompts, references=None):
    rows = []
    for m in models:
        for i, p in enumerate(prompts):
            t0 = time.time()
            r = client.chat.completions.create(
                model=m, messages=[{"role": "user", "content": p}], temperature=0)
            dt = round(time.time() - t0, 2)
            u = r.usage
            cost = (u.prompt_tokens/1000)*PRICE[m][0] + (u.completion_tokens/1000)*PRICE[m][1]
            out = r.choices[0].message.content
            rows.append({
                "model": m, "prompt_id": i, "latency_s": dt,
                "cost_usd": round(cost, 5),
                "quality": score(references[i], out) if references else None,
            })
    return rows  # → render as a table / pandas DataFrame in the UI
```
Show the result as a small table (model × latency × cost × quality) and say: *"This is the skeleton of a model-selection framework — in production I'd add proper eval sets, LLM-as-judge or task-specific metrics, and per-use-case weighting of the three dimensions."* That sentence alone signals seniority.

---

## 9. Deployment — get a public Azure URL

`Dockerfile`
```dockerfile
FROM python:3.12-slim
WORKDIR /app
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt
COPY . .
EXPOSE 8000
# For FastAPI:
CMD ["uvicorn", "app.main:app", "--host", "0.0.0.0", "--port", "8000"]
# For Streamlit instead:
# CMD ["streamlit", "run", "streamlit_app.py", "--server.port", "8000", "--server.address", "0.0.0.0"]
```

`requirements.txt` (trim to what you use)
```
fastapi
uvicorn[standard]
openai>=1.30
pydantic
streamlit
requests
chromadb        # only if RAG
python-dotenv
```

**Test the container locally first** (don't debug Docker on Azure):
```bash
docker build -t genai-app .
docker run -p 8000:8000 --env-file .env genai-app
```

**Option A — Azure Container Apps (recommended, one flow):**
```bash
az login
az group create -n rg-genai -l westeurope
az containerapp env create -n env-genai -g rg-genai -l westeurope

# Build in the cloud (no local registry hassle) via ACR, or use `az containerapp up`:
az containerapp up \
  -n genai-app -g rg-genai \
  --source . \
  --ingress external --target-port 8000 \
  --env-vars AZURE_OPENAI_ENDPOINT=$AZURE_OPENAI_ENDPOINT \
             AZURE_OPENAI_API_KEY=$AZURE_OPENAI_API_KEY \
             AZURE_OPENAI_DEPLOYMENT=$AZURE_OPENAI_DEPLOYMENT
# → prints a public FQDN. That's your live URL.
```

**Option B — Azure App Service (if the account already has one):**
```bash
az webapp up --name genai-app-<unique> --runtime "PYTHON:3.12" --sku B1
az webapp config appsettings set -g <rg> -n genai-app-<unique> \
  --settings AZURE_OPENAI_ENDPOINT=... AZURE_OPENAI_API_KEY=... AZURE_OPENAI_DEPLOYMENT=...
```

**CI/CD stretch** (`.github/workflows/deploy.yml`) — mention it even if you don't finish it:
```yaml
name: deploy
on: { push: { branches: [main] } }
jobs:
  build-deploy:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: azure/login@v2
        with: { creds: ${{ secrets.AZURE_CREDENTIALS }} }
      - run: az containerapp up -n genai-app -g rg-genai --source .
```

**Deployment checklist:**
- [ ] Secrets via env vars / app settings — never in code or Git
- [ ] `/health` returns 200 on the public URL
- [ ] `--target-port` / `EXPOSE` matches the port the app listens on
- [ ] Test the deployed URL from your browser, not just localhost
- [ ] Public URL written here: `______`

---

## 9B. Secrets & sensitive information handling ⭐

Mishandling API keys is a fast way to lose credibility in an engineering assessment — and doing it right is a cheap, strong signal of production maturity for a bank serving millions of customers.

**The one principle:** secrets live in the **environment**, never in your code and never in Git. Your code always reads them the same way (`os.environ[...]`); only *where the value comes from* changes per environment.

### Locally (while building) — `.env` + `.gitignore`
```python
from dotenv import load_dotenv
load_dotenv()                                # reads .env locally; no-op in prod
import os
key = os.environ["AZURE_OPENAI_API_KEY"]     # crashes loudly if missing — good
```
Create `.gitignore` **before your first commit**:
```
.env
__pycache__/
venv/
*.ipynb_checkpoints
```
Sanity checks before pushing:
- `git status` must never list `.env`
- `git log -p | grep -i key` must return nothing
- If a key ever lands in Git history, it's **compromised — rotate it**. Deleting the file isn't enough; it stays in history.

### On the live Azure app — do NOT ship `.env`
Set the secrets in the Azure platform; your same `os.environ[...]` code picks them up.

**App Service** ("app settings"):
```bash
az webapp config appsettings set --name $APP --resource-group $RG --settings \
  AZURE_OPENAI_API_KEY="..." \
  AZURE_OPENAI_ENDPOINT="https://<resource>.openai.azure.com/" \
  AZURE_OPENAI_DEPLOYMENT="<deployment-name>"
```

**Container Apps** (encrypted secret, referenced as an env var — don't pass the raw value):
```bash
az containerapp secret set --name $APP --resource-group $RG --secrets openai-key="..."
az containerapp update --name $APP --resource-group $RG \
  --set-env-vars AZURE_OPENAI_API_KEY=secretref:openai-key
```
Both store the value encrypted at rest and inject it at runtime — never in your image, repo, or logs.

### The production-grade answer (say this out loud even if you don't build it)
> "In production these secrets go in **Azure Key Vault**, and the app uses a **managed identity** to read them — so no key is ever typed, stored, or passed around; the app's Azure identity *is* its credential."

App Service can even reference Key Vault transparently (`@Microsoft.KeyVault(SecretUri=...)`) so your code still just reads an env var. Naming this signals seniority.

### Never do these
- ❌ Hard-code a key as a string literal, even "temporarily"
- ❌ Print or log the key (watch debug logging and error messages that echo config)
- ❌ Put secrets in the frontend / Streamlit client code (users can view-source it) — secrets belong only in the **backend**
- ❌ Commit `.env`, notebooks with keys in cells, or terminal screenshots showing a key

### Test-day recommendation + one README line
`.env` + `.gitignore` locally → App Service app settings / Container Apps secrets in production. Then add to your README:
> *"Secrets are injected via environment variables; in production these would live in Azure Key Vault accessed via managed identity."*

That covers the pragmatic **and** the ideal — exactly the balance the JD asks for.

**Secrets checklist:**
- [ ] `.gitignore` created before first commit; `.env` never committed
- [ ] Code reads every secret via `os.environ[...]` (no literals)
- [ ] Live app: secrets set as Azure app settings / Container Apps secrets
- [ ] No secret printed, logged, or sent to the frontend
- [ ] README line about Key Vault + managed identity

---

## 10. Hardening & communication layer (the "10% that reads as senior")

- **Logging:** latency + token counts per request (already in §4). Say "this is my monitoring hook."
- **Error handling:** empty input → 400; LLM failure → 502 + friendly UI message; JSON parse fail → one retry.
- **Config:** everything via env vars (model, temperature, endpoint). No magic constants.
- **Tests** (`tests/test_api.py`, 2 is enough):
```python
from fastapi.testclient import TestClient
from app.main import app
c = TestClient(app)
def test_health(): assert c.get("/health").status_code == 200
def test_empty_rejected(): assert c.post("/generate", json={"text": ""}).status_code == 400
```
- **README.md** (write this even if rushed — it's graded):
```
# What it does (1 line)
# Architecture (3 bullets + a diagram if you have 60s)
# Assumptions & scope decisions   ← shows product thinking
# Run locally / Deployed URL
# What I'd do next with more time  ← shows prioritization judgement
```
- **Responsible AI note (one paragraph in README):** grounding to avoid hallucination, no PII logged, cost controls (max tokens, cheap default model), and that outputs should be reviewed for a bank context. This directly hits "responsible and cost-effective GenAI for millions of customers."

---

## 11. Working under pressure — the behavioural half of the score

They explicitly assess stress, prioritization, and how you work. Concrete tactics:

- **Narrate continuously.** "I'm choosing Streamlit to save time; I'll note the API-separation trade-off in the README." Silence looks like being stuck.
- **Timebox ruthlessly.** If something's not working in 10 min, stub it, comment `# TODO`, move on. Momentum > completeness.
- **Protect the deploy.** The demo-able live URL is the single highest-value artifact. Never let polish threaten it.
- **When stuck:** (1) read the actual error, (2) check the docs (you're allowed Google + AI), (3) simplify the failing piece, (4) if still stuck after ~10 min, route around it. Don't rabbit-hole.
- **Use the allowed help.** You can use Google and AI. Use them for boilerplate/errors *fast* — but keep understanding what you paste; be ready to explain any line.
- **State assumptions instead of freezing.** No one will answer questions — that's the test. Decide, write it down, continue.
- **Leave 10 min to breathe.** Tidy, re-read the prompt to confirm you actually built what was asked, prep a crisp 2-minute walkthrough.
- **End strong:** demo the live URL → explain architecture in 3 sentences → name 2 things you deliberately cut and why. That closing shows judgement, which is what a bank hires a *senior* DS for.

---

## 12. Common pitfalls (pre-mortem — avoid these)

- ❌ Building the perfect UI/abstraction before anything is deployed → ✅ walking skeleton + deploy first.
- ❌ Debugging Docker/Azure for the first time at minute 90 → ✅ containerize and deploy the trivial version by minute 55.
- ❌ Hard-coding API keys (and leaking them in Git) → ✅ env vars + `.gitignore` from minute 1.
- ❌ Port mismatch between app, `EXPOSE`, and `--target-port` → ✅ pick 8000 everywhere.
- ❌ Silent work → ✅ narrate decisions.
- ❌ No README → ✅ 6-line README is worth more than a 7th feature.
- ❌ Over-scoping (multi-agent, fine-tuning, fancy vector DB) → ✅ pragmatic MVP; mention the fancy stuff as "next steps".
- ❌ Ignoring the DS angle → ✅ add the latency/cost/quality hook (§8) if there's any time.
- ❌ Trusting model output blindly → ✅ validate/parse, handle failure, ground with retrieval.

---

## 13. Pre-test dry run (do this the day before) ✅

Do a **45-minute timed rehearsal** so the muscle memory is there:
- [ ] From empty folder → FastAPI `/generate` calling an LLM → running locally (target: 15 min)
- [ ] Add a Streamlit UI that hits it (target: 10 min)
- [ ] Dockerize + `docker run` locally successfully (target: 10 min)
- [ ] `az containerapp up` to a real public URL (target: 10 min) — and **delete the resource group after** (`az group delete -n rg-genai`)
- [ ] Confirm your Azure login + a working Azure OpenAI deployment name in advance if you can
- [ ] Have this file, and a scratch repo with the boilerplate above, ready to clone

If you can do that loop once cold, the real test becomes "swap in their use-case logic" — which is the fun, high-scoring part.

---

### Quick-reference: the whole thing in 6 lines
1. Restate task + scope + assumptions (10 min).
2. Walking skeleton: UI → API → LLM (15 min).
3. Deploy the skeleton to Azure **now** (20 min).
4. Build the real use-case logic, redeploy (40 min).
5. Harden: errors, logging, tests, README (15 min).
6. Stretch (eval hook) + narrate the demo (20 min).

**Deployed + explained + honest about trade-offs > perfect + local + silent.**

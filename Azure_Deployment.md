# Azure Deployment Runbook (for someone who's never done it)

Follow this top to bottom during the test. Copy commands, replace the `<...>` bits. You only need **one** of the two paths. Start with Path A.

---

## What deploying means (10-second version)
Your app runs on your laptop at `localhost:8000`. Deploying = putting that same app on a computer in Microsoft's data centre and getting a public URL. Nothing more.

---

## Step 0 — Get to a terminal that has `az` (no install needed)

**Easiest:** open <https://portal.azure.com> → click the `>_` (Cloud Shell) icon in the top bar → choose **Bash**. You now have a Linux terminal where `az` is installed and you're already logged in. The person helping with account setup gets you here.

Confirm you're logged in and see your subscription:
```bash
az account show --output table
```
If that prints a subscription, you're good. (Only if using your *own* laptop instead of Cloud Shell: install Azure CLI, then `az login`.)

Set some variables once so the rest is copy-paste (pick a **globally-unique** app name — add random digits):
```bash
RG=rg-genai
LOC=westeurope
APP=genai-app-$RANDOM        # must be globally unique across all of Azure
echo "App will be: $APP"
```

Create a resource group (a folder that holds your stuff, so you can delete it all at once):
```bash
az group create --name $RG --location $LOC --output table
```

---

## Path A — App Service via `az webapp up`  ✅ (recommended, no Docker)

### A1. Get your code into the shell
If your code is on GitHub:
```bash
git clone <your-repo-url> app && cd app
```
Or upload your folder using the Cloud Shell "Upload/Download files" button, then `cd` into it.

Your folder must contain `requirements.txt` and your app file (`app/main.py` for FastAPI, or `streamlit_app.py` for Streamlit).

### A2. Deploy with one command
Run this **from inside your app folder**:
```bash
az webapp up \
  --name $APP \
  --resource-group $RG \
  --location $LOC \
  --runtime "PYTHON:3.12" \
  --sku B1
```
This zips your code, uploads it, installs `requirements.txt`, and prints a URL like `https://genai-app-1234.azurewebsites.net`. **First build takes 2–5 minutes** — a 503/"application error" during that window is normal; wait, then refresh.

### A3. Tell Azure how to start your app (the startup command)
Azure can't guess how to launch FastAPI or Streamlit — you must tell it. Pick the line that matches your app:

**FastAPI** (needs `gunicorn` and `uvicorn` in `requirements.txt`):
```bash
az webapp config set --name $APP --resource-group $RG \
  --startup-file "gunicorn -w 2 -k uvicorn.workers.UvicornWorker -b 0.0.0.0:8000 app.main:app"
```

**Streamlit:**
```bash
az webapp config set --name $APP --resource-group $RG \
  --startup-file "python -m streamlit run streamlit_app.py --server.port 8000 --server.address 0.0.0.0 --server.enableCORS false --server.enableXsrfProtection false"
```
> `app.main:app` means "file `app/main.py`, the variable named `app`". Adjust if your paths differ. Port **8000** is what App Service expects for Python — keep it 8000 everywhere.

### A4. Add your secrets (API keys) — never put these in code
```bash
az webapp config appsettings set --name $APP --resource-group $RG --settings \
  AZURE_OPENAI_ENDPOINT="https://<your-resource>.openai.azure.com/" \
  AZURE_OPENAI_API_KEY="<your-key>" \
  AZURE_OPENAI_API_VERSION="2024-06-01" \
  AZURE_OPENAI_DEPLOYMENT="<your-deployment-name>"
```
Then restart so they take effect:
```bash
az webapp restart --name $APP --resource-group $RG
```

### A5. Open your live URL
```bash
echo "https://$APP.azurewebsites.net"
```
Open it in the browser. Also check the health endpoint: `https://<url>/health` (FastAPI) or `https://<url>/docs` for the auto API page.

### A6. If it's broken — watch the logs live
```bash
az webapp log tail --name $APP --resource-group $RG
```
This streams the real error. Read it, fix, redeploy by re-running `az webapp up` (step A2). Ctrl+C to stop tailing.

---

## Path B — Azure Container Apps (fallback, uses your Dockerfile)

Use this if you already built a `Dockerfile` (see the main workbook §9) or App Service fights you. It builds your container in the cloud.

```bash
# one-time: enable the extension + provider
az extension add --name containerapp --upgrade
az provider register --namespace Microsoft.App
az provider register --namespace Microsoft.OperationalInsights

# build from your Dockerfile and deploy — run from your app folder
az containerapp up \
  --name $APP \
  --resource-group $RG \
  --location $LOC \
  --ingress external \
  --target-port 8000 \
  --source . \
  --env-vars \
    AZURE_OPENAI_ENDPOINT="https://<your-resource>.openai.azure.com/" \
    AZURE_OPENAI_API_KEY="<your-key>" \
    AZURE_OPENAI_API_VERSION="2024-06-01" \
    AZURE_OPENAI_DEPLOYMENT="<your-deployment-name>"
```
It prints a public FQDN — that's your live URL. To see logs:
```bash
az containerapp logs show --name $APP --resource-group $RG --follow
```

---

## Step 99 — Clean up after practice (avoid charges)
Deletes everything you created in one go:
```bash
az group delete --name $RG --yes --no-wait
```
Do this after your practice run. **Don't** delete during the real test — they want to see it live.

---

## Troubleshooting: the 6 things that actually go wrong

| Symptom | Cause | Fix |
|---|---|---|
| 503 / "Application Error" right after deploy | Still building, OR wrong startup command | Wait 3–5 min first. Then `az webapp log tail` and check the startup command (A3) |
| App builds but URL shows nothing / times out | App isn't listening on port **8000** | Make sure your start command binds `0.0.0.0:8000`; set app setting `WEBSITES_PORT=8000` if needed |
| `ModuleNotFoundError` in logs | Missing from `requirements.txt` | Add the package, re-run `az webapp up` |
| 500 error, "auth" or "key" in logs | Secrets not set or wrong names | Re-check `az webapp config appsettings set` (A4); names must match your code's `os.environ[...]` |
| Streamlit page won't load / blank | CORS/XSRF or port | Ensure the `--server.enableCORS false --server.enableXsrfProtection false --server.address 0.0.0.0` flags are in the startup command |
| `name already taken` | App Service names are global | Change `APP` to something more unique and redeploy |
| `az containerapp` command not found | Extension missing | `az extension add --name containerapp --upgrade` |
| Can't create resource / SKU denied | Corporate test subscription limits | Ask the setup helper which region/SKU/resource group you're allowed to use *before* you start building |

---

## The 60-second cheat sheet
```bash
# 1. variables
RG=rg-genai; LOC=westeurope; APP=genai-app-$RANDOM

# 2. resource group
az group create -n $RG -l $LOC

# 3. deploy code (from app folder)
az webapp up -n $APP -g $RG -l $LOC --runtime "PYTHON:3.12" --sku B1

# 4. startup command (FastAPI example)
az webapp config set -n $APP -g $RG \
  --startup-file "gunicorn -w 2 -k uvicorn.workers.UvicornWorker -b 0.0.0.0:8000 app.main:app"

# 5. secrets
az webapp config appsettings set -n $APP -g $RG --settings AZURE_OPENAI_API_KEY=... AZURE_OPENAI_ENDPOINT=... AZURE_OPENAI_DEPLOYMENT=...

# 6. restart + get URL + logs
az webapp restart -n $APP -g $RG
echo "https://$APP.azurewebsites.net"
az webapp log tail -n $APP -g $RG
```

**Practise this whole loop once before the test day** with a trivial FastAPI/Streamlit app, then delete the resource group. Doing it cold once removes 90% of the test-day panic.

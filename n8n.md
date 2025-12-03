# n8n (local) + Hugging Face + Squarespace — Complete Step‑by‑Step Guide

**Goal:** From zero, install n8n locally (free Community Edition), create a Hugging Face account and token, and connect your Squarespace site (forms or webhooks) to n8n. Every step, exact commands, and troubleshooting notes included. Nothing paid unless explicitly marked.

---

## Quick overview

1. Install Docker & Docker Compose (free).
2. Run n8n locally using Docker Compose (free).
3. Create a Hugging Face account and generate an access token (free).
4. Create a simple n8n workflow that calls Hugging Face (free for open models).
5. Connect Squarespace to n8n using either: (A) Squarespace Webhooks API (recommended for production) or (B) Simple form-to-webhook JavaScript (quick, works on most sites).

---

## What is FREE vs NOT FREE (short)

* ✅ n8n Community Edition (self‑hosted) — **FREE**.
* ✅ Hugging Face account & many open-source models — **FREE** (some hosted/commercial models or high volume usage may require payment).
* ✅ Squarespace website — **NOT FREE** if you already run a Squarespace site (Squarespace is a paid website host). However, the steps below let you connect an existing Squarespace site to n8n at no extra cost beyond your Squarespace subscription.

> I will mark any step that may require payment with **(NOT FREE)** clearly.

---

## Prerequisites (what you need on your machine)

* A computer (Windows, macOS, or Linux). For Windows, WSL2 is recommended.
* Docker & Docker Compose installed.
* A web browser.
* Your Squarespace site login (if you have one) to create webhooks or edit form code.

---

# PART A — Install Docker & Docker Compose

### Linux (Ubuntu example)

```bash
sudo apt update
sudo apt install -y ca-certificates curl gnupg lsb-release

# Add Docker's official GPG key and repository
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo gpg --dearmour -o /usr/share/keyrings/docker-archive-keyring.gpg

echo "deb [arch=$(dpkg --print-architecture) signed-by=/usr/share/keyrings/docker-archive-keyring.gpg] https://download.docker.com/linux/ubuntu $(lsb_release -cs) stable" | sudo tee /etc/apt/sources.list.d/docker.list > /dev/null

sudo apt update
sudo apt install -y docker-ce docker-ce-cli containerd.io docker-compose-plugin

# Allow current user to run docker (log out/in required)
sudo usermod -aG docker $USER
```

### macOS / Windows

* Install Docker Desktop from Docker's website and follow the installer. On Windows, enable WSL2 if prompted.

**Verify installation**

```bash
docker --version
docker compose version
```

Troubleshooting: if `docker` command not found, re-open terminal or restart system after install. On Linux, ensure you logged out and back in to apply `usermod -aG docker`.

---

# PART B — Create project folder & Docker Compose for n8n

```bash
mkdir ~/n8n-local
cd ~/n8n-local
```

Create `docker-compose.yml` with this content:

```yaml
version: '3.8'
services:
  n8n:
    image: n8nio/n8n:latest
    restart: unless-stopped
    ports:
      - "5678:5678"
    environment:
      - N8N_BASIC_AUTH_ACTIVE=true
      - N8N_BASIC_AUTH_USER=admin
      - N8N_BASIC_AUTH_PASSWORD=changeme
      - N8N_HOST=localhost
      - N8N_PORT=5678
      - GENERIC_TIMEZONE=Etc/UTC
      - DB_TYPE=sqlite
    volumes:
      - ./n8n_data:/home/node/.n8n
```

Notes:

* Change `N8N_BASIC_AUTH_PASSWORD` to a strong password before exposing n8n beyond localhost.
* `./n8n_data` stores workflows and credentials persistently.

Start n8n:

```bash
docker compose up -d
```

Open in browser: `http://localhost:5678` — log in with `admin` / `changeme` (change password immediately inside the UI).

Troubleshooting:

* If `docker compose up` fails with image pull errors, ensure your Docker is logged in or network is ok. Run `docker pull n8nio/n8n:latest` to check.
* Permission errors when binding ports on Linux: avoid running other services on port 5678.

---

# PART C — Create Hugging Face account & token (free)

1. Go to [https://huggingface.co](https://huggingface.co) and sign up.
2. In the top-right, open your profile → Settings → Access Tokens.
3. Click **New token**, choose a name and `read` role, click **Create**.
4. Copy the token (starts with `hf_...`) — treat it like a secret.

Quick test from terminal (replace `HF_TOKEN`):

```bash
HF_TOKEN="hf_yourtoken"
curl -X POST \
  -H "Authorization: Bearer $HF_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"inputs":"Write a short motivational quote."}' \
  https://api-inference.huggingface.co/models/gpt2
```

If you get valid JSON, your token works. If you see `401`, re-check token. If `PAYMENT_REQUIRED`, switch to another free model (e.g., `gpt2` or `distilbert`).

---

# PART D — Create your first n8n workflow that calls Hugging Face

### 1) Create new workflow in n8n

* `New workflow` → name it `HF Test`.

### 2) Add `Manual Trigger` node

* Drag `Manual Trigger` onto the canvas (for local testing).

### 3) Add `HTTP Request` node → call HF Inference

* Method: `POST`
* URL: `https://api-inference.huggingface.co/models/gpt2` (replace with desired model)
* Response Format: `JSON`

**Headers:**

* `Authorization` : `Bearer hf_yourtoken`
* `Content-Type` : `application/json`

**Body → Raw Body (JSON)**

```json
{ "inputs": "{{ $json["prompt"] || "Write a short motivational quote." }}" }
```

Connect Manual Trigger → HTTP Request. Click **Execute Workflow**.

### 4) Add a `Set` node to extract result

* Create field `text` with value `{{ $json["body"][0]["generated_text"] || $json["body"] }} ` — adjust based on model response shape.

Execute and inspect nodes. If you see the generated text, success!

Troubleshooting:

* If `401`, token or header format is wrong.
* If response empty or different JSON shape, inspect raw response under HTTP Request node's output and adapt extraction path.
* If `RATE_LIMITED` or `PAYMENT_REQUIRED`, choose a smaller open model or lower request frequency.

---

# PART E — Connect Squarespace to n8n

You have two practical ways to connect Squarespace forms or events to n8n:

## Option 1 — Use Squarespace Webhooks Subscriptions API (recommended for stable integrations)

This method registers a webhook endpoint on Squarespace that will POST JSON to your n8n webhook when events (orders, form submissions, etc.) happen.

High-level steps:

1. In n8n, create a **Webhook** node and set it to `POST` and copy the webhook URL (looks like `http://localhost:5678/webhook/xyz`).
2. If your n8n is running on `localhost` only and your Squarespace site needs to reach it from the public internet, expose n8n temporarily using `ngrok` (free tier allows temporary tunnels). Example: `ngrok http 5678` → will give you a public `https://xxxx.ngrok.io` URL. **(ngrok free tier available; ngrok also has paid plans if needed — NOT FREE for paid features)**
3. Use Squarespace Webhook Subscriptions API to register the webhook pointing to `https://xxxx.ngrok.io/webhook/xyz` and choose the event types you want. Alternatively, use the Squarespace Developer API to create webhooks.
4. When a form is submitted or an order is placed, Squarespace will POST to your n8n webhook.

Notes & troubleshooting:

* Squarespace webhook requests include `Squarespace-Signature` header (HMAC-SHA256). Use the signature to verify requests in n8n if needed.
* If Squarespace cannot reach your endpoint, make sure `ngrok` is running and that you used the correct `https` URL.
* If your site is public and n8n is on a public server with HTTPS, you can register the webhook directly without ngrok.

## Option 2 — Quick: Submit a Squarespace Form to an n8n Webhook (JS snippet)

If you just want to forward form submissions and don't want to use the API, you can add custom code to the Squarespace form (or inject a small JS snippet) to POST form data to your n8n webhook URL. This is faster for testing but less robust.

Steps:

1. Create a Webhook node in n8n; copy its public webhook URL (use ngrok as above if on localhost).
2. Edit your Squarespace site's Code Injection or page-specific Code block and add a small script to send a `fetch()` POST to the webhook when the form is submitted.
3. Test the form and confirm n8n receives the submission.

Caveat: some Squarespace plans or templates limit code injection capabilities. If you cannot add custom JS, use Option 1 or use the Forms storage settings to push to Google Sheets and let n8n poll the sheet (slower but works).

Helpful flows already made: n8n has prebuilt workflow examples for syncing Squarespace newsletter signups to Google Sheets — use those as templates.

---

# PART F — Securely storing credentials in n8n (best practice)

Don't hardcode tokens in nodes. Use n8n **Credentials**:

1. In n8n UI, open **Credentials** → **New Credential** → choose `HTTP Header Auth` or `API Key` type.
2. Store your Hugging Face token there and reference the credential in the HTTP Request node.

If you're self-hosting and want to keep secrets out of the UI, use environment variables and read them in n8n by using expressions that access `process.env` via a simple Function node or set them in the Docker Compose environment.

---

# PART G — Common errors & how to fix them

**1) Docker compose fails with `permission denied`**

* Fix: Ensure your user is in the `docker` group or run with `sudo`. Re-login after adding to the `docker` group.

**2) n8n won't start / container keeps restarting**

* Fix: `docker compose logs -f` to inspect errors. Common causes: port conflict, missing volumes permissions, or incorrect environment variables.

**3) 401 Unauthorized from Hugging Face**

* Fix: Ensure header `Authorization: Bearer hf_yourtoken` spelled correctly and token is current.

**4) No requests from Squarespace (webhook failures)**

* Fix: If using `ngrok`, confirm it is running and that your webhook URL uses `https`. Also check Squarespace webhook subscription status and any error details in n8n webhook node output.

**5) RATE_LIMITED or PAYMENT_REQUIRED from Hugging Face**

* Fix: Switch to an open-source model with no billing, or reduce request frequency. For production, consider HF paid tiers or hosting a model locally.

**6) CORS or form submission blocked**

* Fix: If you're sending from frontend JS, ensure the `fetch` uses `Content-Type: application/json` and that the endpoint accepts `POST`. Use the Webhook node for raw POSTs.

---

# PART H — Helpful commands & quick reference

```bash
# start
docker compose up -d
# view logs
docker compose logs -f
# stop
docker compose down
```

---

# PART I — Next steps and optional improvements

* Add HTTPS & reverse proxy (nginx) if you expose n8n publicly.
* Move from `sqlite` to Postgres for production usage.
* Consider using a persistent public endpoint (a cheap VM) when you move from testing to production.
* Build a production-ready Squarespace → n8n flow that verifies signatures and retries failed deliveries.

---

If you want, I will now:

* (A) Export this guide as a downloadable `.md` file and keep it in the canvas (done).
* (B) Create a ready-to-import n8n workflow JSON that: Manual Trigger → HTTP Request (Hugging Face) → Set node.
* (C) Provide the exact JS snippet to paste into Squarespace Code Injection to forward a form to your n8n webhook (with ngrok example).

Tell me which of A/B/C you want next and I will produce it immediately.

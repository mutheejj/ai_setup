# n8n (local) + Hugging Face — Step‑by‑Step Guide

**Goal:** Install n8n locally (free, self‑hosted) and connect it to the Hugging Face Inference API. This guide starts from 0 and marks anything that is **not free**.

---

## Quick summary (one‑line)

Run n8n locally (Docker recommended), create a Hugging Face account and token, then call HF models from an n8n HTTP Request node.

---

## What is free vs not free

* ✅ **n8n Community Edition (self‑hosted): FREE** — you host it yourself (no charge from n8n project). You may pay for your own server or electricity if you host on a cloud VM.
* ⚠️ **n8n Cloud (hosted by n8n): NOT FREE** — paid plans for hosted convenience.
* ✅ **Hugging Face account & many open‑source models: FREE** — you can use many open-source models without cost.
* ⚠️ **Hugging Face Inference paid models / high‑rate paid tiers:** Some hosted model endpoints or high volume usage may require payment. I will flag where costs might appear.

---

## Prerequisites (local machine)

* Desktop or laptop running **Linux, macOS, or Windows (WSL recommended)**
* Docker and Docker Compose (recommended) OR Node.js + npm (alternative)
* A modern web browser (Chrome/Firefox)
* Basic command line knowledge

---

## Recommended approach

**Use Docker Compose** to run n8n locally. This keeps data persistent and is easy to tear down.

---

## 1) Install Docker & Docker Compose

(If you already have Docker, skip this). Use official docs for your OS.

**Linux (Ubuntu example)**

```bash
# install prerequisites
sudo apt update
sudo apt install -y ca-certificates curl gnupg lsb-release

# add Docker GPG key and repo
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo gpg --dearmour -o /usr/share/keyrings/docker-archive-keyring.gpg

echo \"deb [arch=$(dpkg --print-architecture) signed-by=/usr/share/keyrings/docker-archive-keyring.gpg] https://download.docker.com/linux/ubuntu $(lsb_release -cs) stable\" | sudo tee /etc/apt/sources.list.d/docker.list > /dev/null

sudo apt update
sudo apt install -y docker-ce docker-ce-cli containerd.io docker-compose-plugin

# give your user permission to run docker without sudo (log out/in required)
sudo usermod -aG docker $USER
```

**Windows / macOS**: Install Docker Desktop from Docker's website.

---

## 2) Create a folder for n8n

```bash
mkdir ~/n8n-local
cd ~/n8n-local
```

---

## 3) Create `docker-compose.yml` (recommended)

Create a file named `docker-compose.yml` with this content:

```yaml
version: '3.8'
services:
  n8n:
    image: n8nio/n8n:latest
    restart: unless-stopped
    ports:
      - "5678:5678" # n8n UI
    environment:
      - N8N_BASIC_AUTH_ACTIVE=true
      - N8N_BASIC_AUTH_USER=admin
      - N8N_BASIC_AUTH_PASSWORD=changeme
      - N8N_HOST=localhost
      - N8N_PORT=5678
      - GENERIC_TIMEZONE=Etc/UTC
      # Optional: set persistent DB and user settings
      - DB_TYPE=sqlite
      - DB_SQLITE_VACUUM_ON_STARTUP=true
    volumes:
      - ./n8n_data:/home/node/.n8n
```

**Notes:**

* `N8N_BASIC_AUTH_*` enables a simple username/password for the web UI. Change `changeme` to a strong password.
* The `./n8n_data` folder keeps your workflows and credentials persistent.

---

## 4) Start n8n

From the folder where `docker-compose.yml` is:

```bash
docker compose up -d
```

Open `http://localhost:5678` in your browser. Log in with the user `admin` and your `changeme` password (change it!).

If you prefer to run without Docker, see the *Alternative (npm)* section at the end.

---

## 5) Create a Hugging Face account & token (free)

1. Go to [https://huggingface.co](https://huggingface.co) and sign up (free).
2. Click your profile → Settings → Access Tokens.
3. Create a new token with `Read` or `Read/Write` scope and **copy** it.

> ⚠️ This token is your secret — do not publish it. Treat it like a password.

---

## 6) Test the Hugging Face Inference API (quick test)

From your terminal, replace `HF_TOKEN` with the token you created.

```bash
HF_TOKEN="hf_yourtokenhere"
curl -X POST \
  -H "Authorization: Bearer $HF_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"inputs":"Write a short motivational quote."}' \
  https://api-inference.huggingface.co/models/gpt2
```

Expected: you'll receive JSON with generated text (model dependent). If you get `RATE_LIMITED` or `PAYMENT_REQUIRED`, that model or tier may be limited.

**Notes about cost**: many open-source models are free to call with some rate limits. For higher throughput or some commercial models, HF may require billing. If you see errors mentioning payment, switch to a free model (e.g., `gpt2`, `distilbert`, or other smaller open models) or run locally (advanced).

---

## 7) Configure n8n to call Hugging Face (create a workflow)

Follow these steps inside n8n UI.

### a) Open n8n UI

`http://localhost:5678` → log in.

### b) Create a new workflow

Click **New workflow**.

### c) Add a **Manual Trigger** node

Search for "Manual Trigger" and add it to the canvas. It lets you run the workflow for testing.

### d) Add an **HTTP Request** node

Search for "HTTP Request" and connect the Manual Trigger → HTTP Request.

Configure the HTTP Request node as follows:

* **HTTP Method:** `POST`
* **URL:** `https://api-inference.huggingface.co/models/gpt2` (replace model if you'd like)
* **Authentication:** leave blank (we'll use headers)
* **Response Format:** `JSON`

Under **Headers** (key → value):

* `Authorization` → `Bearer YOUR_HF_TOKEN`
* `Content-Type` → `application/json`

Under **Body Parameters** → switch to **Raw Body** (JSON) and paste:

```json
{
  "inputs": "{{ $json["text"] || "Write a short motivational quote." }}"
}
```

Explanation: this uses n8n expression to read a `text` field from the input if provided; otherwise it uses the default prompt.

If you prefer to hardcode a prompt, use:

```json
{
  "inputs": "Summarize: The quick brown fox jumps over the lazy dog."
}
```

### e) Add a **Set** or **Respond to Webhook** node (optional)

If you want to display the output in the UI, add a **Set** node to parse the HTTP response. For example, create a field `result` and set the value to `{{ $json["body"][0]["generated_text"] }}` (the exact path depends on the model's response shape).

### f) Execute the workflow

Save and click **Execute Workflow**. Inspect the output in the nodes. You should see the model's result.

---

## 8) Example: Simple workflow to use as a template

1. Manual Trigger
2. HTTP Request to HF inference
3. Set node to extract text
4. Respond to Webhook (if exposing as an API)

You can export workflows from the n8n UI (`Workflow → Export`) so you can save them.

---

## 9) Adding Hugging Face token securely into n8n

Don't paste the token into node headers in plaintext if you plan to share workflows. Use n8n **Credentials**:

1. In the top-right menu, go to **Credentials**.
2. Create a new credential type "HTTP Header Auth" (or use a generic *API Key* credential).
3. Save the token there and use credentials inside your HTTP Request node.

(If you self-host and your computer is private, using environment variables is also fine.)

---

## 10) Troubleshooting tips

* **No response / connection errors:** Ensure Docker container is running: `docker ps`. Check logs: `docker compose logs -f`.
* **401 Unauthorized:** Check your HF token and header format: `Authorization: Bearer <token>`.
* **RATE_LIMITED / PAYMENT_REQUIRED:** Try a different / smaller model or check HF account billing.
* **Model returns unexpected JSON:** Different models return different response shapes. Inspect raw response and adjust extraction expressions.

---

## 11) Useful commands (stop/start/remove)

```bash
# stop
docker compose down

# start again
docker compose up -d

# view logs
docker compose logs -f
```

---

## Alternative: Run n8n without Docker (Node.js)

If you cannot use Docker, install Node.js (v18+ recommended) and run n8n locally. This is less isolated but works.

```bash
# install n8n globally (optional)
npm install -g n8n

# run
export N8N_BASIC_AUTH_ACTIVE=true
export N8N_BASIC_AUTH_USER=admin
export N8N_BASIC_AUTH_PASSWORD=changeme
n8n
```

This will start n8n on `http://localhost:5678` by default.

---

## Advanced notes (when you grow)

* If you need high throughput, consider running models closer to compute (self‑hosted inference, or paid HF inference with billing).
* You can run some smaller models locally using `transformers` and a local Flask/FastAPI service, then call that from n8n. But that requires a machine with enough RAM/GPU for larger models.

---

## Security & best practices

* Never commit your HF token into source control. Store tokens in n8n Credentials or environment variables.
* Use HTTPS if you expose n8n to the public.
* Use a reverse proxy (nginx) + basic auth / OAuth if exposing n8n externally.

---

## Example files you can copy

### `docker-compose.yml` (again)

(Already shown above — keep it in your project root.)

### `.env` (optional)

```
# optional environment variables
N8N_BASIC_AUTH_ACTIVE=true
N8N_BASIC_AUTH_USER=admin
N8N_BASIC_AUTH_PASSWORD=changeme
```

---

## Next steps (pick one)

* (A) I can generate an **n8n workflow JSON** you can import that calls Hugging Face (tell me which model and prompt style).
* (B) I can walk you through building a **WhatsApp / Telegram bot** using n8n + HF.
* (C) I can show how to set credentials securely in n8n.

Tell me A, B, or C and I’ll produce the next artifact.

---

*End of guide*


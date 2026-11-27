# AI Job Alert Bot – n8n + Local LLM

A self-hosted automation that checks Germany's largest job board every morning, lets a **local LLM running on my own GPU** rate how well each new posting matches my profile, and sends me the best matches as an HTML email digest.

Built with **n8n**, **Docker** and **Ollama** on an old gaming laptop turned home server – **€0 running costs, no data leaves the server** except the outgoing email.

![Workflow canvas](docs/canvas.png)

---

## How it works

```
Schedule (daily 07:00)
  → Fetch jobs from the Bundesagentur für Arbeit Jobsuche API
  → Split into single jobs → keep relevant fields
  → Remove jobs already seen in previous runs
  → Score each job 1–10 with a local LLM (Ollama, qwen3:8b)
  → Keep matches with score ≥ 6, sorted best first
  → Build HTML digest → send via Gmail SMTP
```

https://github.com/user-attachments/assets/0f5f1280-ff79-494d-93f0-4deb1960647e

| Group | Nodes | Purpose |
|---|---|---|
| 🟦 Fetch | Schedule Trigger, HTTP Request, Split Out, Edit Fields, Remove Duplicates | Get new working-student / internship postings within a 30 km radius |
| 🟩 AI Scoring | HTTP Request (Ollama API), Code | Rate each job against an anonymised candidate profile |
| 🟧 Notify | Filter, Code, Send Email | Build and send a daily HTML email (no email if there are no new matches) |

![Example email](docs/email-example.png)

---

## Design decisions

**Started with a cloud LLM, hit a rate limit, solved it twice.**
The first version used the Google Gemini free tier with one request per job. With ~50 jobs this exceeded the free tier's 15 requests/minute. I first fixed it by **batching all jobs into a single prompt** (1 request per day) and parsing a JSON array back into individual items.

**Moved inference to a local GPU for privacy and cost.**
Free cloud tiers may use prompts for product improvement, and the prompt contains a profile based on my CV. I therefore switched to **Ollama running on the laptop's GTX 1660 Ti (6 GB VRAM)**. Because there is no rate limit locally, the workflow went back to **one job per request**, which is more reliable for a smaller model than one long list.

**Fitting an 8B model into 6 GB VRAM.**
`qwen3:8b` does not fully fit into 6 GB. To keep as much as possible on the GPU:
- Flash attention + 8-bit KV cache (`OLLAMA_FLASH_ATTENTION=1`, `OLLAMA_KV_CACHE_TYPE=q8_0`)
- Small context window (`num_ctx: 2048`) since each request only contains one job
- Only one model loaded / one request at a time

Result: ~84 % of the model runs on the GPU. Ollama unloads the model after 5 minutes, so RAM and VRAM are free for the rest of the day.

**Guaranteed valid JSON.**
The Ollama request uses a **JSON schema in the `format` field**, so the model is forced to return exactly `{"score": int, "reason": string}`. Thinking mode is disabled (`think: false`) to keep responses short and fast. A fallback in the Code node handles unparseable output instead of failing the run.

**Deduplication across runs.**
The *Remove Duplicates* node stores the job reference numbers of previous executions, so each posting is only reported once. The API query looks back 2 days to avoid gaps between runs.

**Security.**
n8n and Open WebUI are bound to the LAN IP only; Ollama has no published port and is only reachable from other containers. Nothing is exposed to the internet (no port forwarding, no tunnel). Docker publishes ports past UFW, so binding to a specific IP is the actual protection here.

---

## Tech stack

- **n8n** (self-hosted, Docker) – workflow automation
- **Ollama** + **qwen3:8b** – local LLM inference on NVIDIA GPU
- **NVIDIA Container Toolkit** – GPU access inside Docker
- **Open WebUI** (optional) – ChatGPT-like interface for the local models
- **Bundesagentur für Arbeit Jobsuche API** – job data
- **Gmail SMTP** (app password) – email delivery
- Ubuntu 24.04 LTS on an old gaming laptop

---

## Setup

### Prerequisites
- Linux server with Docker and Docker Compose
- Optional but recommended: NVIDIA GPU with driver + [NVIDIA Container Toolkit](https://docs.nvidia.com/datacenter/cloud-native/container-toolkit/latest/install-guide.html)
  (without a GPU, remove the `deploy:` section – the model then runs on CPU, slower)

### 1. Start the containers
```bash
git clone https://github.com/hsk2110/n8n-job-alert-bot.git
cd n8n-job-alert-bot
# replace <your-server-ip> in docker-compose.yml with your server's LAN IP
docker compose up -d
```

### 2. Download the model
```bash
docker exec -it ollama ollama pull qwen3:8b
docker exec ollama ollama ps   # PROCESSOR column shows GPU/CPU split
```

### 3. Import the workflow
1. Open `http://<your-server-ip>:5678` and create the owner account.
2. Create a new workflow → **⋯ → Import from file** → `workflow/job-alert-bot.json`.
3. Create an **SMTP credential** (Gmail: `smtp.gmail.com`, port 465, SSL on, [app password](https://myaccount.google.com/apppasswords)).
4. Adjust:
   - **HTTP Request (jobs):** `wo` (city), `umkreis` (radius in km), `angebotsart` (34 = internship / working student)
   - **Ollama node:** the candidate profile in the system prompt
   - **Send Email:** sender and recipient address
   - **Filter:** minimum score (default 6)
   - **Batching:** one request at a time
   - **Retry On Fail:** retries 3 times

### 4. Test and activate
- Deactivate *Remove Duplicates* (`D`) for test runs, then re-enable it.
- Click **Publish** – the workflow now runs daily at 07:00.

---

## Possible improvements
- [ ] Fetch full job descriptions from the job-details endpoint for more accurate scoring
- [ ] Automatic fallback to a cloud LLM if Ollama is unavailable
- [ ] Compare models (`qwen3:8b` vs. `qwen3:4b` vs. others) on the same job set
- [ ] Additional job sources (company career pages, RSS feeds)
- [ ] Track applications in a table and send follow-up reminders

---

## What I learned
- Building and debugging workflows in n8n (items, expressions, Code nodes, credentials)
- Working with an undocumented public API (finding the right version and response structure)
- Handling LLM rate limits through batching, and structured output with JSON schemas
- Running LLMs locally: VRAM limits, quantization, context size and CPU/GPU offloading
- Docker networking and securing a self-hosted setup on a home network

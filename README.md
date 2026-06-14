# OpsPilot 🚀

> **An agentic incident response system built on Splunk AI.**
> Detects anomalies, investigates root causes, and delivers plain-language runbooks — automatically.

---

## What Is OpsPilot?

When something breaks in your system, an engineer usually spends hours digging through dashboards and logs to find the cause.

OpsPilot eliminates that. It connects to Splunk via the MCP Server, detects anomalies using the Cisco Deep Time Series model, and runs an AI agent loop that investigates the issue and produces a structured incident report — in seconds.

**The engineer gets a ready-made runbook, not a wall of logs.**

---

## Architecture

See [`architecture_diagram.md`](./architecture_diagram.md) for the full system diagram.

```
Telemetry → Splunk → Anomaly Detection → Agent Loop → Claude Reasoning → Dashboard
```

---

## Tech Stack

| Component | Technology |
|-----------|------------|
| Observability Platform | Splunk Enterprise (Free Trial) |
| Agent–Splunk Bridge | Splunk MCP Server v1.0 |
| Anomaly Detection | Cisco Deep Time Series Model (Splunk Hosted) |
| Query Generation | Splunk AI Assistant |
| Reasoning Layer | Claude claude-sonnet-4-6 (Anthropic API) |
| Backend | Python 3.11 + FastAPI |
| Telemetry Simulation | Python (OpenTelemetry-style logs) |
| Frontend | Streamlit |

---

## Prerequisites

Before you begin, make sure you have:

- Python 3.11 or higher
- A [Splunk Enterprise Free Trial](https://www.splunk.com/en_us/download/splunk-enterprise.html) installed and running
- A [Splunk Cloud account](https://www.splunk.com/en_us/products/splunk-cloud-platform.html) (optional, works with either)
- An [Anthropic API key](https://console.anthropic.com/)
- A Splunk authentication token (see setup step 3 below)

---

## Setup

### 1. Clone the Repository

```bash
git clone https://github.com/your-username/opspilot.git
cd opspilot
```

### 2. Install Dependencies

```bash
pip install -r requirements.txt
```

### 3. Get Your Splunk Auth Token

1. Open Splunk Web (usually `http://localhost:8000`)
2. Go to **Settings → Tokens**
3. Click **New Token**
4. Set the audience to `OpsPilot` and expiry to 30 days
5. Copy the token — you'll need it in the next step

### 4. Configure Environment Variables

Copy the example config file and fill in your credentials:

```bash
cp .env.example .env
```

Then open `.env` and add your values:

```env
SPLUNK_HOST=localhost
SPLUNK_PORT=8089
SPLUNK_TOKEN=your_splunk_token_here
SPLUNK_INDEX=opspilot_demo

ANTHROPIC_API_KEY=your_anthropic_api_key_here

ANOMALY_THRESHOLD=2.5
CONFIDENCE_THRESHOLD=0.75
```

### 5. Set Up the Splunk MCP Server

Follow the [official Splunk MCP Server docs](https://help.splunk.com/en/splunk-enterprise/mcp-server-for-splunk-platform/about-mcp-server-for-splunk-platform) to install and enable the MCP Server on your Splunk instance.

Once installed, confirm it is running:

```bash
curl http://localhost:8089/services/mcp/health \
  -H "Authorization: Bearer your_splunk_token_here"
```

You should see `{"status": "ok"}`.

---

## Running OpsPilot

### Step 1 — Generate Demo Telemetry

This script creates a Splunk index and streams synthetic microservice logs with a planted failure event:

```bash
python scripts/generate_telemetry.py
```

You will see output like:

```
[INFO] Sending normal traffic... (120s)
[INFO] Injecting failure: database connection pool exhaustion
[INFO] Cascading latency spike on: api-gateway, checkout-service
[INFO] Telemetry streaming to Splunk index: opspilot_demo
```

### Step 2 — Start the Backend

```bash
uvicorn app.main:app --reload --port 8080
```

### Step 3 — Start the Dashboard

```bash
streamlit run dashboard/app.py
```

Open your browser at `http://localhost:8501`

### Step 4 — Trigger an Investigation

Once the dashboard loads, click **"Start Monitoring"**.

When the planted anomaly is detected (roughly 2 minutes into telemetry), the agent will automatically:

1. Fire an anomaly alert
2. Begin the investigation loop
3. Show each SPL query it runs in real time
4. Display the final incident report and runbook

---

## Project Structure

```
opspilot/
│
├── architecture_diagram.md     ← System architecture (required for submission)
├── README.md                   ← This file
├── requirements.txt            ← Python dependencies
├── .env.example                ← Environment variable template
│
├── app/
│   ├── main.py                 ← FastAPI app entry point
│   ├── agent.py                ← Core agent loop logic
│   ├── mcp_client.py           ← Splunk MCP Server connection
│   ├── spl_generator.py        ← SPL query generation via AI Assistant
│   └── reasoning.py            ← Claude reasoning layer
│
├── dashboard/
│   └── app.py                  ← Streamlit UI
│
├── scripts/
│   └── generate_telemetry.py   ← Synthetic log generator
│
└── examples/
    ├── sample_logs.json        ← Example log data
    └── sample_config.env       ← Example configuration
```

---

## Example Configuration

Here is a full working `.env` for local development with Splunk Enterprise free trial:

```env
# Splunk Connection
SPLUNK_HOST=localhost
SPLUNK_PORT=8089
SPLUNK_TOKEN=eyJraWQiOiJzcGx1bmsuc2VjcmV0IiwiYWxnIjoiSFMyNTYifQ...
SPLUNK_INDEX=opspilot_demo
SPLUNK_MCP_ENDPOINT=http://localhost:8089/services/mcp

# Anthropic
ANTHROPIC_API_KEY=sk-ant-...

# Agent Tuning
ANOMALY_THRESHOLD=2.5        # Standard deviations above baseline to trigger alert
CONFIDENCE_THRESHOLD=0.75    # Minimum confidence before declaring root cause
MAX_INVESTIGATION_STEPS=8    # Max SPL queries per investigation
POLLING_INTERVAL_SECONDS=30  # How often to check for new anomalies

# Demo Mode
DEMO_MODE=true               # Set to false for live Splunk data
```

---

## Example Sample Log (examples/sample_logs.json)

```json
[
  {
    "timestamp": "2026-06-15T02:14:33Z",
    "service": "checkout-service",
    "level": "ERROR",
    "message": "Database connection timeout after 30000ms",
    "latency_ms": 30241,
    "status_code": 503,
    "host": "prod-checkout-02"
  },
  {
    "timestamp": "2026-06-15T02:14:35Z",
    "service": "api-gateway",
    "level": "WARN",
    "message": "Upstream timeout from checkout-service",
    "latency_ms": 31100,
    "status_code": 504,
    "host": "prod-gateway-01"
  },
  {
    "timestamp": "2026-06-15T02:14:37Z",
    "service": "db-pool-manager",
    "level": "ERROR",
    "message": "Connection pool exhausted: 0/50 connections available",
    "active_connections": 50,
    "waiting_requests": 143,
    "host": "prod-db-01"
  }
]
```

---

## Dependencies (requirements.txt)

```
fastapi==0.111.0
uvicorn==0.29.0
streamlit==1.35.0
anthropic==0.28.0
httpx==0.27.0
python-dotenv==1.0.1
pydantic==2.7.1
pandas==2.2.2
plotly==5.22.0
splunk-sdk==2.0.2
```

---

## Built With

- [Splunk MCP Server](https://help.splunk.com/en/splunk-enterprise/mcp-server-for-splunk-platform/about-mcp-server-for-splunk-platform)
- [Cisco Deep Time Series Model](https://www.splunk.com/en_us/blog/platform/splunk-platform-building-the-data-foundation-for-agentic-ai.html)
- [Splunk AI Assistant](https://docs.splunk.com/Documentation/SplunkCloud/latest/AIAssistant/AboutAIAssistant)
- [Anthropic Claude API](https://docs.anthropic.com/)
- [Splunk Enterprise Free Trial](https://www.splunk.com/en_us/download/splunk-enterprise.html)

---

## License

MIT License — see `LICENSE` for details.

---

*Submitted to the [Splunk Agentic Ops Hackathon 2026](https://splunk.devpost.com/) — Observability Track*

# OpsPilot — Architecture Diagram

```
┌─────────────────────────────────────────────────────────────────────┐
│                        OPSPILOT SYSTEM                              │
│                                                                     │
│  ┌──────────────────────┐                                           │
│  │  Telemetry Generator │  ← Simulates microservice logs & metrics  │
│  │  (Python Script)     │    (latency, error rates, throughput)     │
│  └──────────┬───────────┘                                           │
│             │ logs + metrics                                         │
│             ▼                                                        │
│  ┌──────────────────────┐                                           │
│  │   Splunk Enterprise  │  ← Indexes all incoming data              │
│  │   (Free Trial)       │                                           │
│  └──────┬───────┬───────┘                                           │
│         │       │                                                    │
│         │       │ anomaly scores                                     │
│         │       ▼                                                    │
│         │  ┌─────────────────────────────┐                          │
│         │  │  Cisco Deep Time Series     │  ← Detects abnormal      │
│         │  │  Model (Splunk Hosted)      │    behavior in metrics   │
│         │  └─────────────┬───────────────┘                          │
│         │                │ anomaly triggered                         │
│         │                ▼                                           │
│         │  ┌─────────────────────────────┐                          │
│         │  │   OpsPilot Agent Loop       │                          │
│         │  │   (Python + FastAPI)        │                          │
│         │  │                             │                          │
│         │  │  1. Observe anomaly         │                          │
│         │  │  2. Form hypothesis         │                          │
│         │  │  3. Generate SPL query ─────┼──► Splunk AI Assistant   │
│         │  │  4. Run query ──────────────┼──► Splunk MCP Server     │
│         │  │  5. Read results ◄──────────┼────────────────────────  │
│         │  │  6. Update evidence         │                          │
│         │  │  7. Repeat until confident  │                          │
│         │  └─────────────┬───────────────┘                          │
│         │                │                                           │
│         │                │ evidence chain                            │
│         │                ▼                                           │
│         │  ┌─────────────────────────────┐                          │
│         │  │  Claude (Anthropic API)     │  ← Reasons over          │
│         │  │  Reasoning Layer            │    evidence, writes      │
│         │  │                             │    plain-English report  │
│         │  └─────────────┬───────────────┘                          │
│         │                │                                           │
│         │                ▼                                           │
│  ┌──────────────────────────────────────┐                           │
│  │         Streamlit Dashboard          │                           │
│  │                                      │                           │
│  │  • Live anomaly feed                 │                           │
│  │  • Agent investigation steps        │                           │
│  │  • Root cause summary               │                           │
│  │  • Remediation runbook              │                           │
│  │  • Engineer approve / override      │                           │
│  └──────────────────────────────────────┘                           │
│                                                                     │
└─────────────────────────────────────────────────────────────────────┘
```

## Data Flow Summary

| Step | From | To | What Happens |
|------|------|----|--------------|
| 1 | Telemetry Generator | Splunk | Logs and metrics are indexed |
| 2 | Splunk | Deep Time Series Model | Anomaly score computed per service |
| 3 | Anomaly Alert | Agent Loop | Investigation triggered |
| 4 | Agent Loop | Splunk AI Assistant | Natural language → SPL query |
| 5 | SPL Query | Splunk MCP Server | Query runs against live Splunk data |
| 6 | MCP Server | Agent Loop | Results returned to agent |
| 7 | Agent Loop | Claude API | Evidence sent for reasoning |
| 8 | Claude API | Dashboard | Incident report + runbook generated |
| 9 | Dashboard | Engineer | Human reviews and approves action |

## Key Design Decisions

- **Human-in-the-loop** — OpsPilot never remediates automatically. Engineers always approve.
- **MCP over REST** — Splunk MCP Server replaces custom API wrappers, letting the agent query Splunk natively.
- **Iterative investigation** — The agent runs multiple SPL queries per incident, building confidence progressively rather than guessing in one shot.
- **Read-only agent** — MCP token is scoped to search-only permissions. The agent can observe but never modify Splunk data.
```
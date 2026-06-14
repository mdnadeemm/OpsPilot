# OpsPilot

## Inspiration

I was working on a cloud monitoring project and noticed a problem.

When something goes wrong in a system — like a server slowing down or a service crashing — engineers have to manually dig through hundreds of logs and dashboards to figure out what happened. This takes a long time, sometimes hours. And it usually happens at night when everyone is tired.

I thought: **why can't the system just investigate itself and tell you what's wrong?**

That idea became OpsPilot.

---

## What It Does

OpsPilot is an AI agent that watches your system through Splunk and responds to problems automatically.

When something unusual happens:

1. It **detects** the anomaly using Splunk's AI model
2. It **investigates** by running queries on your Splunk data
3. It **figures out** the most likely cause
4. It **writes a simple report** explaining what happened and what to do next

Instead of an engineer spending 2 hours debugging, OpsPilot hands them a ready-made incident report in seconds.

---

## How I Built It

I used three main Splunk tools:

- **Splunk MCP Server** — lets my AI agent talk directly to Splunk data
- **Cisco Deep Time Series Model** — detects when something looks abnormal
- **Splunk AI Assistant** — helps generate the right search queries automatically

On top of that, I used the **Anthropic Claude API** to add reasoning — so the agent can think through what the data means and explain it in plain English.

The backend is Python + FastAPI. The UI is a simple Streamlit dashboard.

---

## Challenges

**Getting the agent to ask the right questions** was the hardest part. Early versions just gave vague answers. I had to teach it to look at one thing at a time, build up evidence, and only conclude when it was confident enough.

**Splunk MCP authentication** was tricky — OAuth wasn't fully available yet, so I used token-based auth instead.

**Making the demo feel real** took effort. I wrote a script that generates fake but realistic system logs — with normal traffic patterns and a planted failure — so you can actually see the agent catch something meaningful.

---

## What I Learned

- Splunk MCP Server is incredibly powerful once it's connected — the agent can explore data the same way a human would, just much faster
- Giving the AI step-by-step instructions (instead of one big question) makes it way more accurate
- The best agentic tools still keep a human in control — OpsPilot recommends, the engineer decides

---

## What's Next

- Connect to Slack so runbooks arrive directly in your team channel
- Add a service map so the agent understands which services depend on each other
- Let engineers rate the reports so the agent learns and improves over time

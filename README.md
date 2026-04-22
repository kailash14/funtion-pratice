# CareIQ — AI Nurse Copilot

**Apollo Healthcare — Lead Product Manager (AI) — Round 2 Case Study**
**Author:** Kailash
**Date:** April 2026

CareIQ is an AI-powered Care Intelligence System for Apollo's at-home healthcare operations.
The prototype in this repo implements the **AI Nurse Copilot** pillar — an always-on assistant
that turns every home visit, voice note, WhatsApp message, and IoT vital into a structured,
audited care decision in under 2 seconds.

---

## Repository Map

```
.
├── README.md                           ← You are here
├── docs/
│   ├── 01-product-brief.md             ← Problem, users, business impact
│   ├── 02-system-architecture.md       ← Layers, diagram, data flow
│   ├── 03-api-specification.md         ← EVERY API call with sample I/O end-to-end
│   ├── 04-technical-deep-dive.md       ← AI choices, pipelines, DevOps
│   ├── 05-compliance-security.md       ← PHI, DPDP Act, HIPAA-equivalent
│   ├── 06-metrics-business-impact.md   ← Product + business KPIs
│   ├── 07-tradeoffs.md                 ← Decisions we explicitly made
│   └── 08-demo-script.md               ← 7-minute demo narrative
├── prototype/
│   ├── index.html                      ← Single-page working prototype
│   ├── app.js                          ← UI + API client + API Inspector
│   ├── styles.css                      ← Production-feel styling
│   └── sample-data.js                  ← Realistic patient cohort
├── server/
│   ├── main.py                         ← FastAPI reference server (Claude API)
│   ├── claude_client.py                ← Prompt templates + caching
│   ├── rag.py                          ← Vector retrieval stub
│   └── requirements.txt
└── samples/
    ├── patient-360.json                ← Sample structured input
    ├── nurse-voice-note.txt            ← Sample unstructured input
    └── whatsapp-message.json           ← Sample inbound message
```

---

## How to Run the Prototype (90 seconds)

### Option A — Pure browser (no install, no API key)
The prototype ships with canned Claude responses so the full UX works offline.

```bash
# from repo root
cd prototype
python3 -m http.server 8000
# open http://localhost:8000
```

Toggle the **"Live API"** switch in the header to OFF (default). Every button call is
still routed through the API Inspector so you can see the exact request/response JSON.

### Option B — Live Claude API
Terminal 1:
```bash
cd server
pip install -r requirements.txt
export ANTHROPIC_API_KEY=sk-ant-...
uvicorn main:app --reload --port 8080
```
Terminal 2:
```bash
cd prototype && python3 -m http.server 8000
```
In the browser, turn **"Live API"** ON and point it to `http://localhost:8080`.

---

## What to Look At First

| If you have…  | Open this                              |
| ------------- | -------------------------------------- |
| 2 minutes     | `docs/01-product-brief.md`             |
| 10 minutes    | Product brief → prototype → API spec   |
| 30 minutes    | All docs in numbered order + prototype |
| An API mindset| `docs/03-api-specification.md` — every endpoint with full request, response, error paths, and latency budget |

---

## Core Idea in One Paragraph

An Apollo nurse walks into a patient's home with CareIQ on her phone. She taps
"Start Visit", dictates a 30-second voice note, and CareIQ — fused with the patient's
chronic history, last 7 days of IoT vitals, WhatsApp symptoms, and care plan —
returns a **structured SOAP note, a risk score, a next-best-action, and a
prioritized escalation list** before she leaves the room. Every output is
traceable to its sources, every decision is logged for audit, and nurse feedback
flows back into a weekly eval set that drives prompt and policy updates.

---

## Problem Chosen

**AI Nurse Copilot** — selected over the alternatives because it sits on the
highest-volume, highest-variance surface in Apollo's home-care business:
the nurse visit itself. Every other listed problem (triage, coordination, memory,
risk) becomes a *capability inside* the Copilot, which is why this choice has the
broadest expansion path.

See `docs/07-tradeoffs.md` for the full decision rationale.

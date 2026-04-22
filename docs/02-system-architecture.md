# 02 — System Architecture

## 1. High-Level Diagram

```
┌──────────────────────────────────────────────────────────────────────────────────┐
│                                   CLIENTS                                        │
│                                                                                  │
│   [Nurse App (React Native)]   [Coordinator Web]   [Physician Portal]            │
│          │  TLS 1.3                   │                    │                     │
└──────────┼──────────────────────────── ┼───────────────────┼─────────────────────┘
           │                             │                   │
           ▼                             ▼                   ▼
┌──────────────────────────────────────────────────────────────────────────────────┐
│                            API GATEWAY (Kong / APIM)                             │
│   mTLS │ OAuth2 / OIDC │ Rate limits │ Per-role scopes │ Request signing         │
└──────────┬───────────────────────────────────────────────────────────────────────┘
           │
           ▼
┌──────────────────────────────────────────────────────────────────────────────────┐
│                        APPLICATION SERVICES (stateless)                          │
│                                                                                  │
│   visits-svc   patients-svc   copilot-svc   alerts-svc   feedback-svc            │
│                                                                                  │
│                          │                          │                            │
└──────────────────────────┼──────────────────────────┼────────────────────────────┘
                           │                          │
           ┌───────────────┴─────────┐        ┌──────┴─────────────────┐
           ▼                         ▼        ▼                        ▼
┌──────────────────────┐ ┌──────────────────────┐ ┌──────────────────────────────┐
│   DATA LAYER         │ │  INTELLIGENCE LAYER  │ │   DECISION & FEEDBACK LAYER  │
│                      │ │                      │ │                              │
│ Postgres (OLTP)      │ │  Prompt Orchestrator │ │  Rules Engine (safety)       │
│  └ PHI encrypted     │ │   └ Claude Opus 4.7  │ │  Alert Router                │
│                      │ │   └ Claude Sonnet 4.6│ │  Task / Action Dispatcher    │
│ S3 (voice, images)   │ │   └ Claude Haiku 4.5 │ │   └ pages / SMS / physician  │
│                      │ │                      │ │                              │
│ Kafka (events)       │ │  RAG: pgvector /     │ │  Audit Log (WORM)            │
│  └ visit.created     │ │       Pinecone       │ │  Feedback Store              │
│  └ vitals.ingested   │ │   └ 1536-dim OpenAI  │ │   └ thumbs / edits / accepts │
│  └ copilot.output    │ │     embeddings       │ │                              │
│                      │ │                      │ │  Eval Harness (offline)      │
│ Feature Store        │ │  Guardrails          │ │   └ weekly regression suite  │
│ (Feast)              │ │   └ PII redaction    │ │                              │
│                      │ │   └ hallucination    │ │  Human-in-loop review UI     │
│ Snowflake (OLAP)     │ │     check            │ │                              │
│                      │ │   └ schema validator │ │                              │
└──────────┬───────────┘ └────────┬─────────────┘ └──────────────────────────────┘
           │                      │
           ▼                      ▼
┌──────────────────────────────────────────────────────────────────────────────────┐
│                              INGESTION FABRIC                                    │
│                                                                                  │
│  CRM (Salesforce) │ Nurse voice (S3→Whisper) │ WhatsApp BSP │ IoT (BP/SpO₂/…)    │
│  Lab LIS/HL7 FHIR │ Call center (Exotel)    │ EMR HL7       │ CGM streaming      │
└──────────────────────────────────────────────────────────────────────────────────┘
```

## 2. The Four Layers, in Detail

### 2.1 Data Layer

**Sources**

| Source                  | Shape                 | Volume/patient/month | Freshness need |
| ----------------------- | --------------------- | -------------------- | -------------- |
| CRM (Salesforce Health) | Structured            | ~200 rows            | Minutes        |
| Nurse voice notes       | Audio → transcript    | ~8 MB + 3 KB         | Real-time      |
| WhatsApp messages       | Text + media          | ~40 msgs             | Real-time      |
| Call center recordings  | Audio → transcript    | ~2 calls             | 5 min          |
| BP / SpO₂ / glucose IoT | Telemetry JSON        | ~120 readings        | < 30 s         |
| CGM (if enrolled)       | 5-min streaming       | ~8,640 readings      | < 60 s         |
| Lab results             | HL7 v2 / FHIR R4      | ~6 reports           | Hours          |
| Prescriptions / EMR     | FHIR R4               | Varies               | Hours          |

**Ingestion approach**

- **Streams** → Kafka topics (`vitals.raw`, `whatsapp.inbound`, `visit.events`),
  Avro schemas in Schema Registry, exactly-once semantics for clinical events.
- **Batch** → nightly dbt jobs land EMR/lab/claims into Snowflake; features
  materialised into Feast every hour.
- **Voice** → upload to S3 with server-side KMS; event triggers Whisper-large-v3
  on GPU autoscaler; transcript + diarization dropped to Postgres + Kafka.

**Cleaning & transformation**

- **Structured:** dbt + Great Expectations tests (not-null, ranges, referential
  integrity). Failing rows quarantined; alerts to data-ops.
- **Unstructured:** PII/PHI redaction pipeline (Presidio + custom medical NER)
  before anything leaves the trust boundary. Medical term normalisation via
  UMLS + custom Apollo lexicon (brand→generic drugs, regional symptom terms).
- **IoT:** spike filter + device-specific calibration, then persisted raw AND
  cleaned, with lineage. No retro-editing of raw.

### 2.2 Intelligence Layer

**Model strategy — three-tier, cost-aware**

| Tier       | Model                | Use                                                 | Budget        |
| ---------- | -------------------- | --------------------------------------------------- | ------------- |
| Reasoning  | Claude Opus 4.7      | Risk reasoning, escalation drafting, multi-step plans | ≤ 10% traffic |
| Workhorse  | Claude Sonnet 4.6    | SOAP notes, summarisation, recommendations          | ~70%          |
| Low-latency| Claude Haiku 4.5     | Intent classification, WhatsApp autoreply drafts, redaction | ~20%  |

Prompting over fine-tuning, initially. See `04-technical-deep-dive.md §3`.

**RAG**

- **pgvector** for the patient's own 30-day history (hot, <50ms).
- **Pinecone** for Apollo clinical protocols, SOPs, and a curated literature
  corpus (warm, <200ms).
- **Query plan:** always retrieve the patient's own records + top-5 protocol
  chunks + top-3 similar anonymised cases. No cross-patient retrieval that
  leaks PHI.

**Agents vs Workflows — a deliberate split**

- **Workflows** (deterministic DAGs) for everything that touches clinical output
  — SOAP generation, risk scoring, recommendation. Predictable latency,
  auditable, testable.
- **Agents** (tool-using, loopy) only for the Coordinator persona where tasks
  are composite ("find me all CHF patients whose weight trended up and whose
  nurse flagged SOB in the last 3 days"). Even there, agent steps are capped
  and every tool call is logged.

We do **not** let an agent free-form-dispatch medication changes. The Rules
Engine in the Decision Layer is the final authority on anything safety-classified.

### 2.3 Decision Layer

Outputs, by type:

1. **Structured SOAP note** — persisted to EMR.
2. **Risk score** — 0–100 scalar + top-3 contributing factors.
3. **Recommendations** — ranked list of next-best-actions, each tagged
   `(safe_to_auto | needs_physician | needs_coordinator)`.
4. **Alerts** — paged out to the right persona:
   - *Red* → physician on-call, SMS + app push + voice call.
   - *Amber* → coordinator dashboard + 15-min SLA.
   - *Green* → into the nurse's next-visit brief.
5. **Automations** — protocol-safe only: schedule follow-up, order refill,
   dispatch phlebotomist, send WhatsApp education message.

**Safety gating** — every output passes through:
- Schema validator (JSON shape + required fields)
- Hallucination check (claims must be grounded in retrieved context OR marked `source: model_prior` and down-weighted)
- Rules Engine (hard thresholds, drug interaction DB, allergy check)
- Persona guard (nurse cannot see physician-only reasoning)

### 2.4 Feedback Loop

- **Implicit:** nurse accept / edit / reject on every recommendation; time-to-edit;
  whether the physician later overrode.
- **Explicit:** 👍 / 👎 with optional reason codes (wrong, incomplete, unsafe, fine).
- **Outcome-based:** did the risk prediction come true within 72 h? Did the
  escalation prevent an ER visit?

**How the system improves**

Weekly cadence:

1. Feedback store → labelled eval set (2,000 examples, stratified by disease).
2. **Offline eval** runs current prompts + a candidate prompt against the set;
   a human reviews diffs on regressions before promotion.
3. New protocol additions get ingested into Pinecone within 24 h of Medical
   Affairs sign-off.
4. Quarterly, curated high-quality examples feed a **small adapter fine-tune**
   on Haiku for the redaction + classification layer (never for the clinical
   reasoning layer, which stays prompted + RAG'd).

## 3. Real-time vs Batch Boundaries

| Path                        | Mode       | P95 latency budget | Why                                   |
| --------------------------- | ---------- | ------------------ | ------------------------------------- |
| SOAP generation             | Real-time  | 2.5 s              | Nurse is in the room                  |
| Risk score during visit     | Real-time  | 800 ms             | Influences nurse's actions            |
| IoT alert (threshold breach)| Streaming  | 5 s end-to-end     | Life-safety                           |
| Weekly risk re-scoring      | Batch      | 4 h job window     | Long-horizon trend                    |
| Eval + prompt regression    | Batch      | Weekly             | Non-urgent, human-reviewed            |
| Feature materialisation     | Micro-batch| 5 min              | Good enough for next visit            |

## 4. Deployment Topology

- India-resident AWS (ap-south-1, ap-south-2) for data residency under DPDP Act.
- EKS for services, Bedrock + direct Anthropic API for models (data-processing
  addendum signed, no training on our data).
- Blue/green per service; model/prompt releases are a separate flag-gated
  release train (`04-technical-deep-dive.md §5`).

## 5. Why This Shape

The architecture is designed around three constraints that the case study
implies but does not state:

1. **A nurse's phone is on 2G in a patient's bedroom** — so the client is
   offline-first, and anything that *must* be real-time has a graceful
   degraded mode (last-cached summary + risk tier).
2. **One bad LLM output can kill someone** — so the Decision Layer has a
   rules-based last-mile, and no automation is allowed to mutate a
   prescription without human sign-off.
3. **Apollo must own the learning loop** — so feedback, eval, and the
   protocol corpus all live inside Apollo's trust boundary, and only
   redacted, schema-constrained prompts leave it.

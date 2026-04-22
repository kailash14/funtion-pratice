# 01 — Product Brief: CareIQ AI Nurse Copilot

## 1. Problem Definition

**Apollo's home healthcare nurses are flying blind.**

A single nurse conducts 6–9 home visits per day across chronic care, post-op recovery,
and geriatric patients. For each visit, she must:

- Read the patient's last 30 days of notes (scattered across CRM, WhatsApp, and paper)
- Interpret IoT vitals (BP monitor, glucometer, SpO₂, weight scale)
- Decide care actions on the spot (escalate, adjust dose, schedule diagnostic, reassure)
- Write a visit note that downstream doctors and coordinators can act on

Today this is **manual, fragmented, and reactive**:

| Pain point                                          | What it costs Apollo                                              |
| --------------------------------------------------- | ----------------------------------------------------------------- |
| ~18 min/visit on admin + chart reading              | ~2 of 8 visit-hours/day lost per nurse                            |
| Notes vary wildly in quality and structure          | Physician overseers cannot safely automate review                 |
| Early deterioration signals missed                  | Preventable hospitalisations — each ~₹1.5–3L in cost + LTV damage |
| WhatsApp/call/IoT data is not fused into decisions  | Patient "memory" resets at every touchpoint                       |

## 2. Target Users

| Primary                  | Secondary                         | Tertiary                  |
| ------------------------ | --------------------------------- | ------------------------- |
| **Home-visit nurses**    | **Care coordinators** (ops desk)  | **Supervising physicians**|
| On-phone, high-frequency | Workstation, triage + scheduling  | Weekly review, exception  |
| Needs: <2s, offline-ok   | Needs: risk-sorted worklist       | Needs: audit + override   |

Explicit non-user in v1: the **patient**. We deliberately do not ship patient-facing
AI until clinical sign-off matures (see `07-tradeoffs.md`).

## 3. Why This Problem Matters

- **Business scale:** Home healthcare in India is projected to grow ~20% CAGR through
  2028. Apollo's at-home arm is the largest organised player; a 10% productivity gain
  per nurse is worth crores in EBITDA and unlocks geographic expansion without
  linearly hiring.
- **Clinical outcome:** Early deterioration detection in chronic care (CHF, COPD,
  diabetes) reduces 30-day readmission by 15–25% (published benchmarks).
  Apollo's data shows ~8% of chronic patients have at least one avoidable escalation
  per quarter.
- **Strategic moat:** Every visit generates structured, longitudinal, multi-modal
  patient data. Apollo becomes the only Indian home-care provider with a
  *learning* care delivery system.

## 4. Why AI Is Required (vs Rules or Automation)

| Capability needed                                        | Why rules fail                                             | Why AI fits                                                                    |
| -------------------------------------------------------- | ---------------------------------------------------------- | ------------------------------------------------------------------------------ |
| Parse free-text nurse voice notes and WhatsApp messages  | Grammar, code-mixed Hindi/English, spelling, abbreviations | LLMs handle noisy multilingual text natively                                   |
| Summarise 30 days of mixed structured + unstructured data | Too many permutations to template                          | Long-context LLMs + RAG compress to action-ready briefs                        |
| Trigger the *right* escalation from soft signals         | Threshold rules produce false-positive storms              | Learned risk scoring + reasoning across correlated signals                     |
| Produce nurse-speakable recommendations grounded in protocol | Rules speak like forms, not clinicians                 | Instruction-tuned LLMs produce fluent, editable language                       |
| Improve continuously from nurse accept/reject signal     | Static rules decay                                         | Closed-loop eval + prompt/policy updates (RLHF-lite on small, curated set)     |

**Rules are kept where they belong** — hard clinical safety guardrails (e.g.,
"SpO₂ < 88% always pages the physician") override the model. AI only moves
the grey zone, which is where 80% of the value sits.

## 5. Expected Business Impact (12-month target)

| Metric                                          | Baseline   | Target      | How we measure                                     |
| ----------------------------------------------- | ---------- | ----------- | -------------------------------------------------- |
| Admin time per visit                            | 18 min     | 7 min       | App timing + random visit audits                   |
| Visits completed per nurse per day              | 6.2        | 7.5         | Ops system                                         |
| 30-day unplanned readmission (chronic cohort)   | 9.1%       | 7.0%        | Claims + Apollo hospital data                      |
| Nurse-initiated physician escalations accepted  | 41%        | 70%         | Physician accept/reject in Copilot                 |
| NPS — nurses                                    | n/a        | ≥ 50        | In-app pulse survey                                |
| PHI incidents                                   | —          | 0 critical  | Security monitoring                                |
| Gross margin on chronic care subscription       | 22%        | 30%+        | Finance                                            |

## 6. 6-Slide Summary (for deck)

1. **Problem** — Nurses are the decision layer; they are overloaded and blind.
2. **Solution** — CareIQ Nurse Copilot: voice-in, decision-out, in 2 seconds.
3. **How it works** — 4-layer architecture (Data → Intelligence → Decision → Feedback).
4. **Prototype demo** — Live SOAP + risk + recommendation + API Inspector.
5. **Impact** — 60% admin time cut, 23% readmission reduction, 20% visit throughput gain.
6. **Roadmap** — v1 Copilot → v2 Coordinator → v3 Patient Memory Layer.

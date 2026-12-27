# 1-Page Technical Scope & Fixed-Price Agreement

**Project Title:** `[e.g., Automated Supplier Invoice Pipeline]`  
**Client:** `[Client Name & Company]`  
**Engineer:** Jo Timothy  
**Date:** `[YYYY-MM-DD]`  
**Fixed Price:** `$[1,200 – 2,500] USD`  
**Timeline:** `[7–14 calendar days from deposit + credential receipt]`

---

## 1. Objective & Success Metric
Automate `[current manual workflow]` to save `[estimated X hours/week]` and prevent duplicate or miscalculated entries into `[target database / sheet / ERP]`.

## 2. Exact Scope (In-Scope Deliverables)
1. **Input:** `[e.g., PDF/PNG supplier invoices uploaded via REST API or Telegram bot, max 10 MB]`
2. **Processing & Guardrails:** `[e.g., Structured extraction to Pydantic schema + deterministic math validation + SHA-256 duplicate prevention]`
3. **Human-in-the-Loop / Output:** `[e.g., Telegram inline Approve/Reject gate -> idempotent write into PostgreSQL/Supabase]`
4. **Testing & Handover:** Automated `pytest` suite, live walkthrough demo, deployment on client's VPS/cloud, and 2-page SOP Runbook.

## 3. Explicitly Out of Scope (Scope Freeze)
- Custom frontend web dashboard UI or mobile app development
- Unofficial / scraping-based WhatsApp or CRM integrations (official APIs only)
- Historical migration of old archives beyond `[N]` sample documents
- Any feature not listed in Section 2 (can be added via a separate written change order)

## 4. Client Responsibilities (Required Before Day 1)
- Provide `20–30` anonymized sample documents or API sandbox access
- Provide least-privilege API keys / hosting credentials (client retains direct ownership & pays own API/hosting usage)
- Designate 1 point of contact for feedback within 24–48 hours

## 5. Payment Milestones & Warranty
- **50% Deposit (`$[X]`)** upon scope approval (starts sprint clock)
- **50% Final Payment (`$[X]`)** upon live verification against agreed acceptance criteria, prior to final production repository transfer
- **14-Day Bug-Fix Warranty** for defects inside Section 2; optional maintenance retainer available at `$[300–750]/month`.

---
**Approved by Client:** ______________________  **Date:** __________  
**Approved by Engineer:** Jo Timothy             **Date:** __________

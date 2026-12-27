# Client Handover SOP & Operational Runbook

**Project:** `[Project Name — e.g., Automated Supplier Invoice Parser]`  
**Client:** `[Client Company Name]`  
**Delivered By:** Jo Timothy (AI Automation & Python API Engineer)  
**Handover Date:** `[YYYY-MM-DD]`  
**Repository:** `[GitHub / Private Repo URL]`  
**Live URL / Host:** `[https://api.clientdomain.com or VPS IP]`

---

## 1. System Overview & Architecture

- **Purpose:** `[1–2 sentences describing the automated workflow and measurable time/error savings.]`
- **Core Components:**
  1. **API Service (`uvicorn` / Docker):** Receives authenticated webhooks or uploaded documents on `127.0.0.1:8000` behind HTTPS (Cloudflare Tunnel / Nginx).
  2. **Background Worker / Bot (`python -m app.worker` or `app.telegram_bot`):** Processes retries, dead-letter queue, or Telegram human-in-the-loop approvals independently from the API.
  3. **Database (`PostgreSQL / Supabase`):** Stores events, extracted records, approval audit logs, and DLQ records.
  4. **Orchestrator (`n8n`, if applicable):** Runs scheduled triggers and routes downstream SaaS notifications.

---

## 2. Credentials & Security Handover Checklist

All secrets live exclusively in `.env` on the production server (never committed to Git). Rotate any temporary build credentials immediately after handover:

| Variable | Owner | Permission Scope (Least Privilege) | Rotated Post-Handover? |
| :--- | :--- | :--- | :--- |
| `DATABASE_URL` | Client | App schema read/write only | `[ ]` |
| `GEMINI_API_KEY` | Client (Paid Tier) | Generative Language API only | `[ ]` |
| `TELEGRAM_BOT_TOKEN` | Client | Dedicated ops bot only | `[ ]` |
| `WEBHOOK_SECRET` / `INTERNAL_API_KEY` | Client | 64-char random hex secret | `[ ]` |

- **Data Hygiene:** Confirm all synthetic/test records created during QA have been deleted from production tables.

---

## 3. Daily Operations & Restart Commands

### Check Service Health
```bash
# HTTP health check (must return HTTP 200 {"status":"ok","database":"connected"})
curl -sS https://api.clientdomain.com/health

# If running with PM2 on Linux VPS:
pm2 status
pm2 logs --lines 50

# If running with Docker Compose:
docker compose ps
docker compose logs --tail=50
```

### Safe Restart Procedure
```bash
# PM2:
pm2 restart all

# Docker Compose:
docker compose restart
```

---

## 4. Incident Triage & Troubleshooting (Top 5 Issues)

| Symptom / HTTP Code | Likely Cause | Action to Resolve |
| :--- | :--- | :--- |
| **`401 Unauthorized`** | Sender HMAC signature or `X-API-Key` mismatch | Verify the secret in `.env` matches the sender/n8n header; ensure raw body is signed without formatting changes. |
| **`422 Unprocessable Content`** | Malformed JSON or missing required field | Inspect JSON log entry by `correlation_id`; fix sender payload schema. |
| **`429` or `503` from AI Provider** | Temporary rate limit or upstream spike | Built-in exponential backoff retries automatically; if persistent >15 min, verify billing quota on client's API dashboard. |
| **Rows appearing in `dead_letter_queue`** | Downstream API failed 3 consecutive retries | Query `SELECT id, event_id, last_error, failed_at FROM dead_letter_queue ORDER BY failed_at DESC LIMIT 10;`, resolve downstream issue, then reset `webhook_events.status = 'pending', attempts = 0` to replay. |
| **Invoice flagged `Math Check: MISMATCH`** | Supplier invoice arithmetic error or blurry scan | Human reviewer checks original PDF/photo before clicking `Approve` or `Reject` in Telegram. |

---

## 5. Automated Verification Before Any Code Update

Always run the automated test suite before restarting production after any change:

```bash
pytest -v
```

---

## 6. Post-Handover Support & Maintenance Scope

- **Included Bug-Fix Warranty (14 Days):** Covers defects within the signed Technical Scope at no extra cost.
- **Optional Monthly Maintenance & Monitoring Retainer (`$300–$750/month`):**
  - Weekly DLQ / error-log review and uptime checks
  - Minor prompt/schema tuning when new supplier invoice layouts appear
  - API SDK & security dependency updates
  - Priority response SLA within 1 business day (excludes new major features, quoted separately)

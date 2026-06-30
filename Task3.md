# Task 03 — Integration Design

**Scope:** Landing page → HubSpot CRM → WhatsApp confirmation → Google Ads conversion, triggered by `consultation_form_submitted`.

---

## Architecture

```
Patient
   │
   ▼
Landing Page
   │
POST /consultation
   │
   ▼
Backend API
   │
   ├── Search Contact by Phone
   │
   ├── Create / Update HubSpot
   │
   ├── Queue WhatsApp Job
   │
   ├── Return Success (HTTP 200)
   │
   ▼
Frontend
   │
GA4 Event
consultation_form_submitted
   │
Google Ads Conversion

Background Worker
   │
Karix API
```

I'd use a **direct backend API call** rather than HubSpot's native embed or an automation tool like Zapier/Make. A native HubSpot form embed can't do phone-based dedup or write to Karix in the same flow. Zapier/Make add 1–3 minutes of trigger-polling latency on most plans, which directly threatens the 2-minute WhatsApp SLA, and they also make custom logic like "search by phone, then decide create vs. update" awkward to express reliably. A small backend (Node/Express or a serverless function) gives full control over sequencing, retries, and logging, at the cost of slightly more upfront build time — worth it here given the SLA and the dedup requirement.

The backend calls HubSpot first since the contact record is the source of truth. After HubSpot successfully creates or updates the contact, the backend places a WhatsApp job onto a background queue. The API immediately returns success (HTTP 200) to the frontend, which then fires the GA4 `consultation_form_submitted` event and Google Ads conversion — while a separate background worker processes the Karix request asynchronously. This keeps the landing page responsive (the patient isn't stuck waiting on a slow or rate-limited WhatsApp API call, which can take 30–40 seconds in practice) while still ensuring the WhatsApp confirmation is delivered within the 2-minute SLA. The Google Ads conversion still only fires after a successful HubSpot write, so Ads optimisation data stays accurate even though WhatsApp delivery happens out-of-band.

## HubSpot Phone Deduplication

HubSpot's default contact deduplication runs on **email**, not phone — and this form only collects name and phone. Without handling this explicitly, every resubmission from the same patient (e.g. retrying after an error, or contacting two clinics) would create a duplicate contact. The integration must therefore call the **Contacts Search API filtering on the phone property** before writing: if a match exists, update that contact (Lead Status, Clinic Preference, Source); if not, create a new one. If two patients submit with the same phone number but different names — a shared family phone, for instance — my setup does not blindly overwrite the existing name, since that risks corrupting CRM data the sales team relies on. Instead, name updates are applied only if validated by business rules (e.g. matching against a known alternate name); otherwise the existing name is kept, the new name is stored in an `alternate_name` property, and the contact is flagged for manual review so a human resolves which name is correct before it's treated as authoritative.

## Biggest Failure Point & Fallback

The biggest risk is the **HubSpot or Karix API being unavailable or timing out** mid-request, since both are external dependencies. Fallback: every form submission is first written to a local queue/database (even before calling either API), so a failed HubSpot or Karix call doesn't lose the lead — it's retried with exponential backoff (e.g. 3 attempts over a few minutes) by a background worker, and the queue is monitored so nothing silently drops. Each submission is assigned a correlation ID at intake, so every job — HubSpot write, Karix send, retry attempt — can be traced across server logs and both providers' dashboards during debugging.

## WhatsApp 2-Minute SLA

Threats to the SLA: Karix API timeout or downtime, backend server load/cold starts (serverless cold starts can add seconds), and queue delay if retries stack up during a traffic spike. Monitoring: structured logs with timestamps at each step (form received → HubSpot written → Karix sent), an alert (Slack/email) if the HubSpot-to-WhatsApp gap exceeds 90 seconds, and a daily dashboard tracking SLA-breach rate so degradation is caught before it becomes a pattern.

Key metrics tracked on that dashboard: API latency, queue length, retry count, failed WhatsApp percentage, HubSpot API failure rate, and average end-to-end delivery time.

## Production Readiness

All credentials (HubSpot API key, Karix credentials) are stored as environment variables, never committed to the repo. All API communication occurs over HTTPS. Server-side input validation rejects malformed or malicious requests before they reach HubSpot or Karix, and basic rate limiting on the `/consultation` endpoint protects against abuse or accidental traffic spikes from the landing page.
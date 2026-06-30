# Task 01 — GTM Event Schema

**Client:** OrthoNow (9 clinics — Bengaluru, Hyderabad, Chennai)
**Goal:** Full event tracking via GTM → GA4, ready for paid campaigns.

---

## 1. Event Schema

| Event Name | Trigger Type | Key Parameters | GA4 Report / Audience |
|---|---|---|---|
| `booking_step_complete` | Custom Event (dataLayer push) | `step_number`, `step_name`, `clinic_location`, `specialty` | Funnel Exploration (Booking Funnel) |
| `consultation_form_submitted` | Custom Event (dataLayer push, fires on Step 3 confirm) | `name`, `phone`, `clinic_location`, `source` | Conversions / Google Ads import |
| `call_now_click` | Click (GTM Click trigger, Just Links / All Elements with class `.call-now`) | `page`, `clinic`, `button_location` | Engagement report; "High Intent — No Form" audience |
| `whatsapp_click` | Click (Just Links — `href` contains `wa.me`) | `page`, `device`, `clinic` | Engagement report; remarketing audience for non-converters |
| `patient_guide_download` | Form Submit (gated PDF form) | `name`, `phone`, `pdf_name` | Lead Generation report; nurture audience |
| `clinic_page_view` | Page View (Page URL contains `/clinics/`) | `clinic_name`, `city`, `url` | Pages and Screens report; location-based remarketing |
| `blog_scroll_90` | Scroll Depth (90% trigger, blog template only) | `article_name`, `percentage`, `category` | Content Engagement report; blog-readers remarketing audience |

Every event carries a minimum of 3 parameters and is mapped to a specific GA4 report or audience so the marketing team can act on it, not just see it logged.

Notes on a few triggers:
- `call_now_click` and `whatsapp_click` use native GTM Click triggers (Just Links), filtered by CSS class or `href` pattern — no custom dataLayer push is required from the dev team for these two, since they're static, single-step interactions GTM can listen for directly.
- `clinic_page_view` fires on a standard GTM Page View trigger filtered to Page URL containing `/clinics/` — appropriate since OrthoNow's site is a traditional multi-page WordPress site, not a single-page app, so a full page load occurs on every clinic page visit and no History Change trigger is needed. `blog_scroll_90` uses GTM's built-in Scroll Depth trigger (90% threshold, scoped to the blog template) — this also works without any front-end code changes.
- `booking_step_complete`, `consultation_form_submitted`, and `patient_guide_download` are the three events that **do** require explicit `dataLayer.push()` calls from the front-end developer — covered in detail below.

---

## 2. Booking Funnel — Step-by-Step Tracking

The booking form is a 3-step, single-page (no full reload between steps) flow. **GTM cannot reliably detect application state changes in a multi-step single-page form without explicit signals from the frontend** — there's no URL change, no native click trigger that maps cleanly to "user completed step 2," and no DOM event GTM listens to by default for this kind of in-page state change. The front-end developer has to explicitly push a `dataLayer` event at the moment each step is completed, and GTM is configured with a Custom Event trigger that listens for that specific `event` name.

### Step 1 — Select Clinic + Specialty

```json
{
  "event": "booking_step_complete",
  "step_number": 1,
  "step_name": "location_specialty_selected",
  "clinic_location": "Indiranagar",
  "specialty": "Orthopaedics"
}
```

### Step 2 — Name, Phone, Preferred Date

```json
{
  "event": "booking_step_complete",
  "step_number": 2,
  "step_name": "contact_details_entered",
  "clinic_location": "Indiranagar",
  "specialty": "Orthopaedics",
  "preferred_date": "2026-07-04"
}
```

### Step 3 — Booking Confirmed

```json
{
  "event": "booking_step_complete",
  "step_number": 3,
  "step_name": "booking_confirmed",
  "clinic_location": "Indiranagar",
  "specialty": "Orthopaedics"
}
```

A separate, more specific conversion event also fires at this exact moment:

```json
{
  "event": "consultation_form_submitted",
  "name": "Anita Rao",
  "phone": "9876543210",
  "clinic_location": "Indiranagar",
  "source": "Google Ads - Consultation Landing Page"
}
```

`booking_step_complete` is the funnel-tracking event (used for drop-off analysis); `consultation_form_submitted` is the dedicated conversion event imported into Google Ads. Keeping them separate means GA4's funnel exploration stays clean (3 steps, one event name, varying `step_number`) while the conversion event stays simple and stable for the Ads platform.

**GTM Trigger:** Custom Event where `event = consultation_form_submitted`. This trigger fires a GA4 Event tag that sends the conversion event to GA4, marked as a key event there, and is later imported into Google Ads as the optimisation target.

### Who writes the dataLayer push?

**The front-end developer writes it, not GTM.** GTM is purely a listener — it has no visibility into in-page JavaScript state like "which step of a form is the user on right now." The brief to the front-end team would be:

> "At the exact moment a user completes Step 1 (clicks 'Next' after selecting clinic + specialty), fire `window.dataLayer.push({...})` with the JSON shown above, before the UI transitions to Step 2. Repeat for Step 2 and Step 3, each with its own `step_number` and `step_name`. Don't fire it on page load, don't fire it speculatively — only on actual successful completion of that step's required fields."

In GTM, three Custom Event triggers are then created — one per `step_number` value (or one trigger filtered on `event = booking_step_complete` with `step_number` passed through as an event parameter in GA4, which is the cleaner approach) — each firing a GA4 Event tag that forwards the dataLayer payload to GA4.

### Architecture at a Glance

```
Frontend
      │
window.dataLayer.push()
      │
      ▼
Google Tag Manager
(Custom Event Trigger)
      │
      ▼
GA4 Event Tag
      │
      ▼
Google Analytics 4
      │
      ├── Funnel Exploration
      ├── Reports
      └── Audiences
```

The values `step_number`, `step_name`, `clinic_location`, `specialty`, and `preferred_date` are registered as Custom Dimensions in GA4 (Admin → Custom Definitions) so they're available as breakdowns inside Funnel Exploration, can be used to build remarketing audiences (e.g. "reached Step 2, did not reach Step 3"), and show up in standard reports rather than sitting unused inside the raw event payload.

Data quality also matters here: the `dataLayer.push()` for each step must execute exactly once, only after that step's required fields are successfully completed — not on render, not on a back-button revisit, and not retried on a failed validation attempt. Firing it speculatively or on every re-render would double-count step completions and distort both the funnel drop-off percentages and the conversion volume sent to Google Ads.

### Surfacing Drop-off in GA4 Funnel Exploration

In GA4, a Funnel Exploration is built with three open steps, all using the condition `event_name = booking_step_complete`, segmented by the `step_number` parameter:

```
Step 1: booking_step_complete AND step_number = 1
   ↓
Step 2: booking_step_complete AND step_number = 2
   ↓
Step 3: booking_step_complete AND step_number = 3
```

GA4 automatically calculates the percentage of users who reach each step relative to the previous one. If 1,000 users complete Step 1, 600 complete Step 2, and 360 complete Step 3, the funnel surfaces:

- Step 1 → Step 2: 40% drop-off (600/1000 continued)
- Step 2 → Step 3: 40% drop-off (360/600 continued)

This tells the team exactly where users abandon — e.g., if the Step 1→2 drop is the larger one, the issue is likely clinic/specialty selection (too many options, unclear copy); if Step 2→3 is larger, it's the contact-details form itself (too many fields, validation friction, or hesitation before sharing a phone number). The "open funnel" setting (rather than "closed") is used so users entering mid-flow are still counted at the step they're on, which matters here since paid traffic can land directly inside the booking widget via deep links from ads.

---

## 3. Google Ads Conversion Action

**Import: `consultation_form_submitted`**

Not `call_now_click`, not `whatsapp_click`, and not `booking_step_complete` (step 1 or 2) — those are intent signals, not conversions. `consultation_form_submitted` is the one event that represents an actual qualified lead: a real person with a real phone number requesting an appointment at a specific clinic. Optimising Google Ads bidding toward `call_now_click` or `whatsapp_click` would teach the algorithm to chase clicks, not leads — those buttons get pressed by people just browsing or comparing clinics, with much lower intent than someone who completed a 3-step form with their personal contact details.

Importing `step_number = 1` or `2` versions of `booking_step_complete` was considered and rejected: those represent partial engagement, not commitment, and using them as the optimisation target would bias the campaign toward cheap, low-quality form starts rather than completed bookings. `consultation_form_submitted` is the cleanest 1:1 mapping to "this person wants a consultation" — which is also the exact action the WhatsApp confirmation and HubSpot contact creation in Task 03 are triggered by, keeping the whole stack consistent around a single source-of-truth conversion event.
# Namoza Developer Assignment

Developer Assignment Submission for **Namoza Private Limited**

**Candidate:** Kamal Yadav

## Live Demo

🔗 Vercel Deployment: https://namoza-assignment.vercel.app/

## Repository

🔗 GitHub: https://github.com/arekamaltum/namoza-assignment

---

# Assignment Overview

This repository contains my submission for the Namoza Developer Assignment.

The submission consists of:

- Task 1 – GTM Event Schema
- Task 2 – Landing Page Build
- Task 3 – Integration Design

---

# Project Structure

```
namoza-assignment/
│── index.html
│── Task1.md
│── Task3.md
│── README.md
│── pagespeed.png
```

---

# Task 1 – GTM Event Schema

Created a complete Google Tag Manager event schema covering:

- Appointment Booking Funnel
- Consultation Form Submission
- Call Now Click Tracking
- WhatsApp Click Tracking
- Patient Guide Download
- Clinic Page Views
- Blog Scroll Tracking

Includes:

- Event Schema
- dataLayer JSON
- GTM Trigger Strategy
- GA4 Funnel Exploration
- Google Ads Conversion Strategy

---

# Task 2 – Landing Page

Built using:

- HTML5
- CSS3
- Vanilla JavaScript

Features:

- Responsive design
- Two-field consultation form
- Trust section
- Call Now CTA
- Mobile-first layout
- GTM dataLayer integration
- Thank-you state without page reload

Example GTM event:

```javascript
window.dataLayer.push({
    event: "consultation_form_submitted",
    name: name,
    phone: phone,
    clinic_location: "Bengaluru",
    source: "Google Ads - Consultation Landing Page"
});
```

---

# Task 3 – Integration Design

Designed an end-to-end integration covering:

- Landing Page
- Backend API
- HubSpot CRM
- Phone-based Contact Deduplication
- Karix WhatsApp Business API
- Google Ads Conversion
- Retry Strategy
- SLA Monitoring

---

# Performance

Google PageSpeed Insights (Mobile)

- Performance: **100**
- Accessibility: **98**
- Best Practices: **100**
- SEO: **90**

## Screenshot

![PageSpeed Insights](pagespeed.png)

---

# Run Locally

Clone the repository:

```bash
git clone https://github.com/arekamaltum/namoza-assignment.git
```

Move into the project:

```bash
cd namoza-assignment
```

Run a local server:

```bash
python3 -m http.server 8000
```

Open:

```
http://localhost:8000
```

---

# Technologies Used

- HTML5
- CSS3
- JavaScript (ES6)
- Google Tag Manager
- Google Analytics 4
- Google Ads
- HubSpot CRM
- Karix WhatsApp API

---

# Author

**Kamal Kumar**

GitHub: https://github.com/arekamaltum

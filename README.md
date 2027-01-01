# Medwin Diagnostics Center

Full-stack diagnostic centre website demo with booking, report delivery, automation and a private owner admin.

**Status: working demo / deploy-ready draft, not a live client website.** Centre name, rates, phone, address and registration details are samples to replace with real details after owner approval. No real patient data belongs in this repository.

## What this is, and why

A diagnostic centre (pathology, digital X-ray, ECG) needs more than a brochure site: patients must find tests and rates, book home sample collection, and get reports without phoning repeatedly; staff must not spend the day manually updating statuses. This project solves both sides in one website.

## Screenshots / annotated views

Each view below is an annotated diagram of the actual screen layout (what / why / how), so this README explains itself without opening the site. Real screenshots are prepared alongside this documentation; diagrams are used in-repo because they render reliably on GitHub.

### Public homepage

![Public homepage — annotated diagram](docs/images/medwin-diagnostics-center-1.svg)

- **What you see:** Hero, departments, search, booking entry points
- **Why it matters:** Patient decides in seconds: test, rate, book

### Booking flow

![Booking flow — annotated diagram](docs/images/medwin-diagnostics-center-2.svg)

- **What you see:** Home collection form with segment/referring doctor
- **Why it matters:** Structured data powers automation later

### Report tracking

![Report tracking — annotated diagram](docs/images/medwin-diagnostics-center-3.svg)

- **What you see:** Booking ID + mobile, timeline, PDF download
- **Why it matters:** No phone calls asking 'report ready?'

### Admin Today

![Admin Today — annotated diagram](docs/images/medwin-diagnostics-center-4.svg)

- **What you see:** Exception-first dashboard, grouped menu
- **Why it matters:** Staff handle only what needs a human

### Bulk report upload

![Bulk report upload — annotated diagram](docs/images/medwin-diagnostics-center-5.svg)

- **What you see:** Drop PDFs, auto-match, unmatched queue
- **Why it matters:** Minutes instead of per-patient status updates

## Features

- Public site: pathology / X-ray / ECG departments, searchable tests with sample rates, health packages, offers, preparation guide, FAQs, timings, visit/Google listing card, English/Hindi/Marathi, dark and light mode, mobile/tablet/desktop responsive, slim sticky header (64px, 48px on scroll), chosen flat-vector logo (navy cross, ECG pulse, teal line).
- Booking: home sample collection or centre visit with age, gender, referring doctor and customer segment; auto-confirmation with expected report time computed from slot + test turnaround.
- Reports: staff bulk-drop signed report PDFs; each file auto-matches a booking by booking ID or mobile number in the file name; patient downloads with booking ID + mobile, sees timeline and PDF preview; WhatsApp/email report-ready messages are queued for staff review (no silent sends). Report is never marked ready by the clock alone — only an uploaded PDF does that.
- Automation with near-zero manual updates: statuses advance by clock, confirmation queued at booking, confirming/report-sent closes follow-ups and queues next-day Google review request, monthly sugar/thyroid/health-check reminders, abandoned-enquiry follow-ups, duplicate prevention by phone-normalised matching, IST dates, daily morning automation run.
- Private owner admin (owner account only, server-side gated): grouped menu — Daily work (Today, Reports/bulk upload, Bookings, Automations), Patients & growth (Customers, Business Leverage), Website content (Tests & Rates, Packages, Offers, Plans), Centre setup (Centre Details). Exception-first dashboard (overdue reports, unmatched PDFs, unanswered enquiries), full add/edit/delete for bookings, enquiries, follow-ups, tests, packages, offers, plans, customers; admin search; bookings/customers CSV export; delete confirmations.
- Business Leverage: revenue dashboard from real bookings, doctor-referral tracking, home-collection slot load, corporate quote message, repeat-customer WhatsApp campaigns by segment, genuine Google review flow (no fake reviews).
- Admin is the backbone: one synced centre number for calls and WhatsApp with live 'Patients will see' preview and unsaved-changes warning; admin edits reflect on the public site immediately.

## How it flows

- Patient: search test -> see rate/preparation -> book home collection -> confirmation with expected report time -> report-ready message -> download with booking ID + mobile.
- Staff: open Today -> handle only exceptions -> bulk-drop signed PDFs -> unmatched files assigned manually -> messages reviewed and sent in one tap.
- Owner: edit tests/rates/packages/offers/timings/centre details in admin -> public site updates; check revenue, referrals and slot load in Business Leverage.

## Implementation notes

- Hosted as a full-stack Space (web app with server actions + database). This repository is a documentation snapshot: the Space source is not exportable to a single file, so no source code is claimed here. The declared server actions are listed in docs/IMPLEMENTATION.md so the system can be rebuilt faithfully.
- Public reads (getSite) are separate from owner-only mutations; every admin read/write enforces owner identity server-side. Patient report access requires booking ID + matching mobile; wrong mobile returns a generic not-found.
- Messaging model: staff-reviewed WhatsApp/email deep links by default (free); fully automatic sending needs WhatsApp Business API with per-message cost paid directly by the client — never promise unlimited free automation.

See [docs/IMPLEMENTATION.md](docs/IMPLEMENTATION.md) for the detailed build/data/action notes and [docs/FEATURES.md](docs/FEATURES.md) for the full feature checklist.

## Honest limits

- Demo/sample data only where labelled; no fake clients, ratings, reviews, revenue or production claims.
- No secrets, personal contact details or patient/customer data in this repository.
- Running costs (domain, hosting, WhatsApp/SMS per-message) are paid directly by the client in the client's name; setup/support is charged separately.
- Fully automatic WhatsApp sending is a paid add-on with per-message cost, never unlimited free automation.

## Roadmap

- Replace sample centre details, rates, registration, photos; owner approval; domain + hosting.
- Owner smoke test: bulk report PDF upload/download with one real PDF; re-check admin number sync across header, Call, WhatsApp and footer.
- Google Business Profile setup with genuine reviews only; WhatsApp API / SMS fallback if volume justifies per-message cost; PWA home-screen install before any native app.

# Medwin Diagnostics Center — Features

- [x] Public site: pathology / X-ray / ECG departments, searchable tests with sample rates, health packages, offers, preparation guide, FAQs, timings, visit/Google listing card, English/Hindi/Marathi, dark and light mode, mobile/tablet/desktop responsive, slim sticky header (64px, 48px on scroll), chosen flat-vector logo (navy cross, ECG pulse, teal line).
- [x] Booking: home sample collection or centre visit with age, gender, referring doctor and customer segment; auto-confirmation with expected report time computed from slot + test turnaround.
- [x] Reports: staff bulk-drop signed report PDFs; each file auto-matches a booking by booking ID or mobile number in the file name; patient downloads with booking ID + mobile, sees timeline and PDF preview; WhatsApp/email report-ready messages are queued for staff review (no silent sends). Report is never marked ready by the clock alone — only an uploaded PDF does that.
- [x] Automation with near-zero manual updates: statuses advance by clock, confirmation queued at booking, confirming/report-sent closes follow-ups and queues next-day Google review request, monthly sugar/thyroid/health-check reminders, abandoned-enquiry follow-ups, duplicate prevention by phone-normalised matching, IST dates, daily morning automation run.
- [x] Private owner admin (owner account only, server-side gated): grouped menu — Daily work (Today, Reports/bulk upload, Bookings, Automations), Patients & growth (Customers, Business Leverage), Website content (Tests & Rates, Packages, Offers, Plans), Centre setup (Centre Details). Exception-first dashboard (overdue reports, unmatched PDFs, unanswered enquiries), full add/edit/delete for bookings, enquiries, follow-ups, tests, packages, offers, plans, customers; admin search; bookings/customers CSV export; delete confirmations.
- [x] Business Leverage: revenue dashboard from real bookings, doctor-referral tracking, home-collection slot load, corporate quote message, repeat-customer WhatsApp campaigns by segment, genuine Google review flow (no fake reviews).
- [x] Admin is the backbone: one synced centre number for calls and WhatsApp with live 'Patients will see' preview and unsaved-changes warning; admin edits reflect on the public site immediately.

## Flows

- Patient: search test -> see rate/preparation -> book home collection -> confirmation with expected report time -> report-ready message -> download with booking ID + mobile.
- Staff: open Today -> handle only exceptions -> bulk-drop signed PDFs -> unmatched files assigned manually -> messages reviewed and sent in one tap.
- Owner: edit tests/rates/packages/offers/timings/centre details in admin -> public site updates; check revenue, referrals and slot load in Business Leverage.

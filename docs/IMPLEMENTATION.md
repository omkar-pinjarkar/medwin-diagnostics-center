# Medwin Diagnostics Center — Implementation

- Hosted as a full-stack Space (web app with server actions + database). This repository is a documentation snapshot: the Space source is not exportable to a single file, so no source code is claimed here. The declared server actions are listed in docs/IMPLEMENTATION.md so the system can be rebuilt faithfully.
- Public reads (getSite) are separate from owner-only mutations; every admin read/write enforces owner identity server-side. Patient report access requires booking ID + matching mobile; wrong mobile returns a generic not-found.
- Messaging model: staff-reviewed WhatsApp/email deep links by default (free); fully automatic sending needs WhatsApp Business API with per-message cost paid directly by the client — never promise unlimited free automation.

## Rebuild notes

- Recreate public pages first (responsive, dark/light where applicable), then owner-gated admin, then automation queues.
- Keep sample/demo labelling until real client details replace samples.
- Verify admin-to-public sync yourself before calling any change done; test phone, tablet and desktop.
- Never put real patient/customer data, secrets or personal contact details in git.

# iSKABUYAO prototype

## Run it

Open `index.html` in a modern browser. This is a static, dependency-free front-end prototype; it does not need a server. Some browser security settings may limit local-file behavior, but the prototype's interactions use in-memory page state.

## What is implemented

- Responsive admin-style navigation and overview dashboard.
- Application table with search and status/category filters; sample application detail dialogs.
- Document review screen with explicitly simulated OCR fields, visibly marked unverified, and temporary review-state buttons.
- Disbursement summary/list and a demo-only record form.
- Announcement list and form, calendar/event list and form, and community posts/post form. Added items last only for the open page session.
- Users and security preview screen that explains that authentication and authorization are not active.
- Prototype notes page, linked in the navigation, listing data limitations and production dependencies.

## Mock data — for show only

Every person, account, application/reference/scholar ID, school, category assignment, application status, dashboard count/chart/bar/category summary, document file name/preview, OCR field/value, financial amount, period, date, notification, event, forum identity/post, and user/role is fictional illustrative data. The example dates and categories are not an official CYDC schedule or policy. In particular:

- The dashboard's counts, totals, chart, category distribution, and activity are static.
- Document previews are CSS placeholders, not actual uploaded files. OCR extraction is simulated and must not be treated as real or verified.
- Disbursement amounts and states are samples; no payment is executed.
- The displayed Maria Cruz admin identity is static and does not represent a signed-in user.
- New announcement, event, forum post, review, and disbursement actions only alter in-memory demo state; reloading the page discards them.

Do not enter real personal, applicant, school, or financial information.

## Not implemented / needs permissions or deployment

- Real user registration/login, CYDC-approved account provisioning, role-based access enforcement, MFA, secure recovery, session security, and audit logs. The Users screen is a visual preview, not access control.
- CYDC decisions on eligibility, categories, requirements, required applicant fields, application states/transitions, exceptions, review authority, allowance rules, forum policies, privacy notice/consent, and data retention/deletion.
- Backend/API, database, durable storage, validation against configured rules, secure document upload/access, OCR service/image preprocessing, human verification persistence, and report exports.
- Official email service/provider credentials and sender identity, notification triggers/templates/retries/delivery outcomes, and calendar reminders.
- Bank/payment integration is outside the SRS scope; this prototype only previews recording disbursement information and does not move funds.
- Production hosting, backups/recovery, security review, accessibility target, browser support, monitoring, and acceptance testing.

The source requirements are in [documentation/iSKABUYAO_SRS.md](documentation/iSKABUYAO_SRS.md). Policy and permission-dependent items remain subject to CYDC authorization and confirmation.

# Apptrove Support & Attribution Diagnostics Hub

> Built by **Ganesh Kambalimath** for **Customer Support Executive - Apptrove** at **Startup (Wellfound)**

- **Live Demo:** https://ganesh-kambalimath.github.io/POW-demos/startup-wellfound-customer-support-executive-app/
- **GitHub Folder:** https://github.com/Ganesh-kambalimath/POW-demos/tree/main/startup-wellfound-customer-support-executive-app

## Problem
Apptrove clients frequently encounter discrepancies in postback delivery and SDK initialization failures during mobile campaign setup. Support executives must rapidly diagnose these attribution anomalies across Intercom and WhatsApp to prevent campaign optimization downtime.

## Approach
1. Modeled Startup (Wellfound)'s customer integration / support triage lifecycle into an interactive zero-dependency browser console (`index.html`).
2. Included a live JSON payload & schema validator (`https://api.apptrove.io/v1/postbacks/webhook/dispatch`) with fault-injection testing.
3. Added a go-live readiness tracker and L1/L2 escalation runbook for common onboarding and runtime errors.

### Onboarding & Verification Checklist
- [x] Verify Apptrove iOS/Android SDK initialization snippet in the client's app delegate
- [x] Validate postback endpoint URL schema and HTTPS security headers
- [x] Cross-reference click_id parameters against incoming attribution logs in the dashboard
- [x] Check rate limit headers and webhook retry configurations on the client server
- [x] Confirm successful resolution and closure template dispatch via Intercom or WhatsApp

## Expected Impact
- Reduced average first-response time on Intercom and WhatsApp ticketing channels.
- Streamlined technical escalation workflows for complex attribution discrepancies.
- Enhanced client onboarding satisfaction through clear SDK and postback diagnostics.

---
*Candidate:* Ganesh Kambalimath | B.E. CSE (2026) | Immediate Joiner | REST APIs, Postman, SQL, Python, CRM & B2B SaaS Operations

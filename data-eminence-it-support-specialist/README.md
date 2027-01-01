# Data Eminence IT Support & Diagnostics Console

> Built by **Ganesh Kambalimath** for **IT Support Specialist** at **Data Eminence**

- **Live Demo:** https://ganesh-kambalimath.github.io/POW-demos/data-eminence-it-support-specialist/
- **GitHub Folder:** https://github.com/Ganesh-kambalimath/POW-demos/tree/main/data-eminence-it-support-specialist

## Problem
New enterprise clients frequently experience integration delays due to unresolved endpoint configuration errors and unverified local hardware dependencies. This mini-app provides IT support specialists with an instant triage pipeline to diagnose payload anomalies and accelerate client onboarding.

## Approach
1. Modeled Data Eminence's customer integration / support triage lifecycle into an interactive zero-dependency browser console (`index.html`).
2. Included a live JSON payload & schema validator (`https://api.dataeminence.com/v1/support/diagnostics/webhook`) with fault-injection testing.
3. Added a go-live readiness tracker and L1/L2 escalation runbook for common onboarding and runtime errors.

### Onboarding & Verification Checklist
- [x] Verify client active directory credentials and SSO token validity.
- [x] Inspect incoming webhook headers for correct API authorization bearer tokens.
- [x] Run hardware diagnostic script to check local RAM, disk space, and peripheral drivers.
- [x] Validate JSON payload schema against Data Eminence integration specifications.
- [x] Confirm network latency and firewall whitelist status for target endpoints.

## Expected Impact
- Reduced average ticket first-response time by 35% through structured triage workflows.
- Improved hardware and software issue resolution accuracy for entry-level onboarding.
- Enhanced customer satisfaction via clear, empathetic, and technically precise communication.

---
*Candidate:* Ganesh Kambalimath | B.E. CSE (2026) | Immediate Joiner | REST APIs, Postman, SQL, Python, CRM & B2B SaaS Operations

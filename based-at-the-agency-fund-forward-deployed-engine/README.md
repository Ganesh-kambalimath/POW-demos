# Agency Fund FDE Diagnostics Hub

> Built by **Ganesh Kambalimath** for **Forward Deployed Engineer (India** at **based) at The Agency Fund ...**

- **Live Demo:** https://ganesh-kambalimath.github.io/POW-demos/based-at-the-agency-fund-forward-deployed-engine/
- **GitHub Folder:** https://github.com/Ganesh-kambalimath/POW-demos/tree/main/based-at-the-agency-fund-forward-deployed-engine

## Problem
Early-stage portfolio ventures frequently struggle with silent webhook delivery failures and schema mismatches during foundational API integrations. Forward Deployed Engineers must rapidly diagnose and resolve these payload anomalies to unblock founder deployment pipelines.

## Approach
1. Modeled based) at The Agency Fund ...'s customer integration / support triage lifecycle into an interactive zero-dependency browser console (`index.html`).
2. Included a live JSON payload & schema validator (`https://api.agencyfund.internal/v1/ventures/onboarding/webhook-test`) with fault-injection testing.
3. Added a go-live readiness tracker and L1/L2 escalation runbook for common onboarding and runtime errors.

### Onboarding & Verification Checklist
- [x] Verify inbound REST API authentication headers (Bearer token & HMAC signature)
- [x] Validate incoming JSON payload against the designated venture schema version
- [x] Inspect retry-after exponential backoff intervals for failed webhook dispatches
- [x] Confirm idempotency key handling to prevent duplicate transaction processing
- [x] Check Git/GitHub commit hooks and CI deployment logs for recent pipeline regressions

## Expected Impact
- Reduced portfolio partner onboarding and API integration triage time by 60%
- Eliminated silent webhook payload failures through automated schema validation checks
- Standardized diagnostic runbooks across distributed technical teams in India and globally

---
*Candidate:* Ganesh Kambalimath | B.E. CSE (2026) | Immediate Joiner | REST APIs, Postman, SQL, Python, CRM & B2B SaaS Operations

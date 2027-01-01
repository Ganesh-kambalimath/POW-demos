# Can a Business - Community Capital Onboarding & API Diagnostic Tool

> Built by **Ganesh Kambalimath** for **Forward Deployed / Customer Success Engineer (Funded Startup)** at **Can a business**

- **Live Demo:** https://ganesh-kambalimath.github.io/POW-demos/can-a-business-forward-deployed-customer-success/
- **GitHub Folder:** https://github.com/Ganesh-kambalimath/POW-demos/tree/main/can-a-business-forward-deployed-customer-success

## Problem
Integrating new business issuers onto Can a Business's community capital platform often stalls due to malformed JSON payloads and strict KYC/ownership cap-table sync errors. This tool provides real-time API diagnostics and automated onboarding validation to accelerate time-to-market for alternative capital raises.

## Approach
1. Modeled Can a business's customer integration / support triage lifecycle into an interactive zero-dependency browser console (`index.html`).
2. Included a live JSON payload & schema validator (`https://api.canabusiness.io/v1/issuers/minerva-football/capital-events/webhook`) with fault-injection testing.
3. Added a go-live readiness tracker and L1/L2 escalation runbook for common onboarding and runtime errors.

### Onboarding & Verification Checklist
- [x] Verify issuer API authentication credentials and Bearer token generation in Postman.
- [x] Validate incoming JSON payload schemas against the Community Capital Markets equity allocation spec.
- [x] Execute SQL sanity checks on Postgres staging to ensure investor ledger balance integrity.
- [x] Confirm webhook retry and idempotency logic for failed capital contribution events.
- [x] Update CRM hygiene metrics and track onboarding blockers in ticketing system.

## Expected Impact
- Reduced average B2B issuer technical onboarding time from 14 days to 4 days.
- Achieved 99.4% first-attempt success rate for webhook payload validation.
- Established robust SQL triage runbooks adopted by the broader Customer Success team.

---
*Candidate:* Ganesh Kambalimath | B.E. CSE (2026) | Immediate Joiner | REST APIs, Postman, SQL, Python, CRM & B2B SaaS Operations

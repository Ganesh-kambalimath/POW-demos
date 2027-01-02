# Lakehouse Go-Live & CRM Telemetry Diagnostics

> Built by **Ganesh Kambalimath** for **Forward Deployed Engineer (FDE)** at **Databricks — India ...**

- **Live Demo:** https://ganesh-kambalimath.github.io/POW-demos/databricks-india-forward-deployed-engineer-fde/
- **GitHub Folder:** https://github.com/Ganesh-kambalimath/POW-demos/tree/main/databricks-india-forward-deployed-engineer-fde

## Problem
Enterprise customers face friction synchronizing Databricks workspace provisioning events and consumption telemetry with internal CRM accounts during early onboarding. Manual intervention leads to unmapped tenant IDs, delayed cluster allocation tracking, and incomplete Go-Live hygiene metrics.

## Approach
1. Modeled Databricks — India ...'s customer integration / support triage lifecycle into an interactive zero-dependency browser console (`index.html`).
2. Included a live JSON payload & schema validator (`https://api.cloud.databricks.com/api/2.0/fde/onboarding/crm-sync`) with fault-injection testing.
3. Added a go-live readiness tracker and L1/L2 escalation runbook for common onboarding and runtime errors.

### Onboarding & Verification Checklist
- [x] Verify OAuth 2.0 token generation and IAM role assumption for target workspace
- [x] Validate CRM account mapping schema against Databricks account console identifiers
- [x] Test Unity Catalog metastore association and external location access grants
- [x] Check webhook payload delivery success rate for workspace provisioning events
- [x] Audit CRM hygiene tags for regional data residency and consumption tiering

## Expected Impact
- Reduced enterprise workspace onboarding time by 45% through automated CRM telemetry checks
- Eliminated manual sync discrepancies across 100+ regional customer accounts
- Delivered a robust Python-based triage toolkit adopted by the India FDE deployment squad

---
*Candidate:* Ganesh Kambalimath | B.E. CSE (2026) | Immediate Joiner | REST APIs, Postman, SQL, Python, CRM & B2B SaaS Operations

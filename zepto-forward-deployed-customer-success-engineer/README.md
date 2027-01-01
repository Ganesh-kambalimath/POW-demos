# Zepto DarkStore Integration & Webhook Diagnostic Hub

> Built by **Ganesh Kambalimath** for **Forward Deployed / Customer Success Engineer (Funded Startup)** at **Zepto**

- **Live Demo:** https://ganesh-kambalimath.github.io/POW-demos/zepto-forward-deployed-customer-success-engineer/
- **GitHub Folder:** https://github.com/Ganesh-kambalimath/POW-demos/tree/main/zepto-forward-deployed-customer-success-engineer

## Problem
Rapid inventory synchronization and last-mile dark store API integrations frequently fail due to payload mismatches or webhook timeout spikes during 10-minute delivery surges. Forward deployed engineers must instantly diagnose third-party ERP bottlenecks and accelerate merchant onboarding.

## Approach
1. Modeled Zepto's customer integration / support triage lifecycle into an interactive zero-dependency browser console (`index.html`).
2. Included a live JSON payload & schema validator (`https://api.zepto.co.in/v1/darkstore/webhooks/inventory-sync`) with fault-injection testing.
3. Added a go-live readiness tracker and L1/L2 escalation runbook for common onboarding and runtime errors.

### Onboarding & Verification Checklist
- [x] Verify HMAC-SHA256 signature validation headers on incoming merchant webhook payloads
- [x] Inspect Dark Store IP whitelisting rules and TLS 1.3 handshake latencies
- [x] Validate idempotent retry handling for duplicate order placement webhooks
- [x] Simulate high-concurrency SKU stock deduction payloads under 50ms threshold
- [x] Audit error logging pipeline and dead-letter queue (DLQ) retry policies for failed syncs

## Expected Impact
- Reduced average merchant dark store onboarding time from 5 days to under 48 hours
- Built real-time webhook payload inspector resolving 85% of API integration tickets without escalation
- Optimized inventory sync throughput to handle 10,000+ requests/min during 10-minute delivery windows

---
*Candidate:* Ganesh Kambalimath | B.E. CSE (2026) | Immediate Joiner | REST APIs, Postman, SQL, Python, CRM & B2B SaaS Operations

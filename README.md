<div align="center">

<img src="assets/banners/proofloop-hero.svg" alt="ProofLoop — Autonomous SRE Mission Control Banner" width="100%" />

<br />

<p>
  <a href="docs/agents-and-verification.md"><img src="https://img.shields.io/badge/5_AI_Agents-071F19?style=for-the-badge&logo=check&logoColor=4ADE80" alt="5 AI Agents" /></a>
  <a href="docs/system-architecture.md"><img src="https://img.shields.io/badge/AWS_ECS_Fargate-0A1D29?style=for-the-badge&logo=amazonecs&logoColor=67E8F9" alt="AWS ECS Fargate" /></a>
  <a href="docs/engineering-challenges.md"><img src="https://img.shields.io/badge/P0_Fixes_%26_Resilience-111827?style=for-the-badge&logo=shield&logoColor=FCD34D" alt="P0 Fixes" /></a>
</p>

**Autonomous Incident Remediation & Closed-Loop Verification** · *FastAPI · React 19 · Amazon Bedrock · DynamoDB · AWS CDK*

</div>

---

```text
RULE #1 OF PROOFLOOP:
"Executing a fix is NOT proof of recovery. A ticket closes ONLY when 5 independent
 verification engines confirm the customer's original issue is gone — and the evidence
 is sealed in an immutable, ECDSA P-256 signed Proof Pack under 365-day S3 Object Lock."
```

---

## Proof Pack Structure (Synthetic Example)

```json
{
  "ticketId": "INC-DEMO-042",
  "closureGate": "PASS",
  "verifiers": {
    "httpProbe": "PASS",
    "apiAssertion": "PASS",
    "stateQuery": "PASS",
    "dataConsistency": "PASS",
    "metricsAndAlarms": "PASS"
  },
  "remediation": {
    "executionMode": "STS_ASSUME_ROLE_15M",
    "humanApprovalRequired": true,
    "autoRollbackReady": true
  },
  "integrity": {
    "hashAlgorithm": "SHA-256",
    "signature": "ECDSA-P256",
    "storage": "S3_OBJECT_LOCK_365D"
  }
}
```
<sub>*Illustrative synthetic schema — zero production tickets, logs, or customer data.*</sub>

---

## How the 5-Agent Loop Runs

<p align="center">
  <img src="assets/diagrams/agent-verification-pipeline.svg" alt="ProofLoop 5-Agent Closed-Loop Pipeline" width="100%" />
</p>

1. **Investigation Agent** *(read-only)* — Pulls CloudWatch Logs Insights, metrics, ECS task status, ALB target health, and OCR evidence from S3.
2. **Analysis Agent** *(Bedrock)* — Performs root-cause analysis using **Claude Haiku 4.5** & **Nova 2 Lite** protected by **Bedrock Guardrails** (`PROMPT_ATTACK` detection).
3. **Planning Agent** — Selects safe remediation steps from an approved catalog with blast-radius scoring & rollback plans.
4. **Execution Agent** *(gated)* — Runs human-approved actions using short-lived **STS `AssumeRole`** credentials (`ExternalId`, 15-min TTL).
5. **Verification Agent** — Runs **5 independent verification engines** before the deterministic closure gate seals the Proof Pack.

---

## Hard P0 Problems I Shipped (30 Verified Commits)

| Severity / Tag | What Broke or Needed Building | What I Shipped |
| :---: | --- | --- |
| `FEATURE` | Engineers couldn't inspect live AI agent steps | **AI Analysis Drawer** + Agent Operations Pipeline, **Ask Agent** checkpoint questions & **WebSocket** live updates. |
| `FEATURE` | Multi-tenant action execution wasn't wired end-to-end | **Live Action Executor**, target registry fallback, tenant-managed remediation & `ApprovalRecord.public_view`. |
| `P0 RESILIENCE` | Bedrock throttling & missing tracing risked outages | **Exponential backoff retries**, API pagination, orchestrator error boundaries & **correlation ID middleware**. |
| `INFRA / CDK` | Cyclic dependency blocked CDK stack deploys | Refactored **Frontend / Foundation** construct boundaries cleanly to resolve the cycle. |
| `DATABASE` | Tenant queries failed on DynamoDB schema mismatch | Added & verified `query_tenant_items` + optional field normalization & clean **HTTP 422** error formatting. |
| `SECURITY` | Plaintext deployment creds & hardcoded values | Removed plaintext credentials & hardcoded values; enforced same-origin production API URL. |
| `PROD BUGS` | Double modals, broken logout, navbar collapse | Fixed modal collisions, ticket workflow wiring, full logout state cleanup & `askAgent` endpoint. |
| `TESTING` | Needed automated regression safety | Built **Playwright E2E** framework + Ask Agent/WebSocket/OCR & ticket closure tests (**103+ tests passing**). |

---

## AWS Infrastructure & Security Blueprint

<p align="center">
  <img src="assets/diagrams/system-architecture.svg" alt="ProofLoop AWS Architecture" width="100%" />
</p>

| Plane | Services & Controls |
| --- | --- |
| **Edge & Portal** | React 19 + Vite · CloudFront + S3 (OAC) · WebSockets · AWS Cognito (JWT + RBAC) |
| **Compute** | FastAPI (Python 3.13) on **AWS ECS Fargate** + ALB · Docker |
| **AI & Safety** | Amazon Bedrock (Claude Haiku 4.5, Nova 2 Lite, Guardrails) · Tesseract OCR |
| **Data & Audit** | DynamoDB (GSIs + append-only ledger) · S3 (versioning + 365-day Object Lock) |
| **IaC & Testing** | AWS CDK · CloudWatch Logs & Metrics · Pytest · Playwright E2E |

---

## Deep Dive Docs

- **[5 Agents & Verification Engines](docs/agents-and-verification.md)** — Deterministic closure gate & Proof Pack signing
- **[AWS System Architecture](docs/system-architecture.md)** — Fargate, Cognito, STS, DynamoDB & S3 Object Lock
- **[My Verified Contributions](docs/my-contributions.md)** — Full-stack breakdown across 30 commits
- **[P0 Engineering Challenges](docs/engineering-challenges.md)** — Resilience, CDK cycles, DynamoDB & UX fixes

---

<div align="center">
<sub><b>Confidentiality Note:</b> Public portfolio case study only. No proprietary source code, internal Git history, AWS account IDs, ARNs, credentials, or production incident data are included.</sub>
</div>

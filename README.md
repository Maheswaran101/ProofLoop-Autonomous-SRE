<div align="center">

# ProofLoop — Autonomous Incident Remediation & Closed-Loop Verification

**5-Agent AI Platform for Deterministic AWS ECS Incident Resolution with Cryptographically Signed Proof Packs**

*Never Close a Ticket Until Recovery Is Independently Proven.*

<p>
  <a href="docs/system-architecture.md"><img src="https://img.shields.io/badge/Architecture-0F172A?style=flat-square&logo=diagram&logoColor=38BDF8" alt="Architecture" /></a>
  <a href="docs/agents-and-verification.md"><img src="https://img.shields.io/badge/5_AI_Agents-0F172A?style=flat-square&logo=sparkles&logoColor=C084FC" alt="5 AI Agents" /></a>
  <a href="docs/my-contributions.md"><img src="https://img.shields.io/badge/My_Contributions-0F172A?style=flat-square&logo=check&logoColor=2DD4BF" alt="Contributions" /></a>
  <a href="docs/engineering-challenges.md"><img src="https://img.shields.io/badge/Challenges-0F172A?style=flat-square&logo=wrench&logoColor=F8FAFC" alt="Engineering Challenges" /></a>
</p>

<p>
  <img src="https://img.shields.io/badge/React_19-20232A?style=for-the-badge&logo=react&logoColor=61DAFB" alt="React 19" />
  <img src="https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white" alt="FastAPI" />
  <img src="https://img.shields.io/badge/AWS_ECS_Fargate-FF9900?style=for-the-badge&logo=amazonecs&logoColor=white" alt="AWS ECS" />
  <img src="https://img.shields.io/badge/Amazon_Bedrock-232F3E?style=for-the-badge&logo=amazonaws&logoColor=white" alt="Amazon Bedrock" />
  <img src="https://img.shields.io/badge/DynamoDB-4053D6?style=for-the-badge&logo=amazondynamodb&logoColor=white" alt="DynamoDB" />
  <img src="https://img.shields.io/badge/AWS_CDK-232F3E?style=for-the-badge&logo=amazonaws&logoColor=FF9900" alt="AWS CDK" />
</p>

<sub>Hackathon &amp; Cloud AI Case Study · Full-Stack Engineering · Autonomous SRE · Portfolio Showcase</sub>

</div>

---

## Project Overview

**ProofLoop** is an autonomous incident remediation and closed-loop verification platform for AWS ECS workloads. It closes support tickets **only** after the customer's original issue is independently verified as resolved and sealed into a cryptographically signed **Proof Pack** (`SHA-256` digest + `ECDSA P-256` signature stored under 365-day **S3 Object Lock**).

> **Transparency Note:** This public portfolio repository documents verified architecture and personal engineering contributions. Proprietary source code, credentials, internal URLs, AWS account IDs, and customer data are strictly excluded.

---

## System Architecture

<p align="center">
  <img src="assets/diagrams/system-architecture.svg" alt="ProofLoop Autonomous Remediation Architecture" width="100%" />
</p>

Deep dive: [`docs/system-architecture.md`](docs/system-architecture.md).

---

## 5-Agent Closed-Loop Verification Pipeline

<p align="center">
  <img src="assets/diagrams/agent-verification-pipeline.svg" alt="ProofLoop 5-Agent Pipeline" width="100%" />
</p>

Deep dive: [`docs/agents-and-verification.md`](docs/agents-and-verification.md).

---

## My Verified Contributions

Across **30 verified commits** spanning `backend/app` (105+ file touchpoints), `frontend/src` (45+ touchpoints), `backend/tests` (15+ touchpoints), and `infra/lib`:

| Area | Summary of Work |
| --- | --- |
| **AI Analysis & Real-Time UX** | Built the **AI Analysis Drawer** with Agent Operations Pipeline, **Ask Agent** checkpoint questions, WebSocket real-time updates, and OCR support triage integration. |
| **Live Execution & Multi-Tenancy** | Wired the **Live Action Executor**, target registry fallback, tenant-managed application remediation, and `ApprovalRecord.public_view`. |
| **Production Resilience (P0)** | Added **Amazon Bedrock** exponential backoff retry logic, pagination across endpoints, orchestrator error handling, correlation ID middleware, and a **Playwright E2E** framework. |
| **Security & Infrastructure** | Removed plaintext deployment credentials & hardcoded values, resolved **AWS CDK** Frontend/Foundation cyclic dependency, fixed DynamoDB `query_tenant_items` schema error. |
| **Production Stability & Testing** | Fixed logout state cleanup, navbar collapse, `askAgent` endpoint, double-modal collisions, ticket workflow wiring, optional field normalization, and 422 formatting (103+ passing tests documented). |

Full breakdown: [`docs/my-contributions.md`](docs/my-contributions.md).

---

## Technology Stack

| Layer | Technologies |
| --- | --- |
| **Frontend** | React 19, Vite, CloudFront + S3 (OAC), WebSockets |
| **Backend** | FastAPI (Python 3.13), AWS ECS Fargate, ALB |
| **AI & Guardrails** | Amazon Bedrock (Claude Haiku 4.5, Nova 2 Lite, Guardrails), Tesseract OCR |
| **Data & Proof Storage** | Amazon DynamoDB (GSIs + append-only audit ledger), Amazon S3 (versioning + 365-day Object Lock) |
| **Security & Identity** | AWS Cognito (JWT + RBAC), AWS STS (`AssumeRole` + `ExternalId`, 15-min sessions) |
| **Observability & IaC** | CloudWatch Logs Insights & Metrics, AWS CDK, Docker |
| **Testing** | Pytest, integration tests, Playwright E2E framework |

---

## Documentation Index

- [`docs/system-architecture.md`](docs/system-architecture.md) — AWS ECS, security, and Proof Pack architecture
- [`docs/agents-and-verification.md`](docs/agents-and-verification.md) — 5 cooperative AI agents & deterministic closure gate
- [`docs/my-contributions.md`](docs/my-contributions.md) — Verified full-stack engineering contributions
- [`docs/engineering-challenges.md`](docs/engineering-challenges.md) — Real P0 bugs, resilience, and architecture fixes

---

## Confidentiality Notice

This repository is a **public personal portfolio case study**. No proprietary source code, internal Git history, credentials, AWS account IDs, ARNs, internal URLs, or customer data are included.

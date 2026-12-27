# 5 Cooperative AI Agents & Closed-Loop Verification

![ProofLoop 5-Agent Pipeline](../assets/diagrams/agent-verification-pipeline.svg)

1. **Investigation Agent (Read-Only):** Queries CloudWatch Logs Insights, CloudWatch Metrics, ECS task/service health, ALB target health, and S3 evidence attachments.
2. **Analysis Agent (Bedrock RCA):** Synthesizes root-cause analysis using Claude Haiku 4.5 and Nova 2 Lite under Bedrock Guardrails.
3. **Planning Agent (Safe Action Catalog):** Proposes remediation actions with risk scoring, blast-radius assessment, and explicit rollback plans.
4. **Execution Agent (Gated):** Executes approved actions via scoped STS `AssumeRole` credentials with automatic rollback and timeout guards.
5. **Verification Agent (5 Independent Engines):** Runs HTTP Probe, API Assertion, State Query, Data Consistency, and Metrics/Alarms checks (plus negative assertions).

## Deterministic Closure Gate & Proof Pack

A ticket closes **only** when every mandatory contract and verifier passes with zero data gaps. ProofLoop then canonicalizes the evidence JSON, computes a **SHA-256 digest**, signs it with **ECDSA P-256**, and stores it in **S3 Object Lock** (365-day retention). A **Reopen Guard** continues monitoring for symptom recurrence.

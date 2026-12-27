# System Architecture — ProofLoop Autonomous SRE

![ProofLoop Architecture](../assets/diagrams/system-architecture.svg)

ProofLoop runs on AWS using a security-first, closed-loop architecture designed for deterministic incident resolution:

- **Presentation & Edge:** React 19 + Vite hosted on **Amazon S3** behind **CloudFront** with Origin Access Control (OAC) and TLS.
- **API & Orchestration:** **FastAPI** (Python 3.13) on **AWS ECS Fargate** behind an Application Load Balancer (ALB), secured by **AWS Cognito** JWT validation and RBAC.
- **Cross-Account Execution:** Uses **AWS STS `AssumeRole`** with `ExternalId` and 15-minute session limits for tenant-isolated remediation actions.
- **AI & Guardrails:** **Amazon Bedrock** (Claude Haiku 4.5 for analysis, Nova 2 Lite for video analysis) protected by **Bedrock Guardrails** (`PROMPT_ATTACK` detection and content filtering), paired with **Tesseract OCR** evidence parsing.
- **Immutable Data & Proof Packs:** **DynamoDB** stores claims and an append-only audit ledger; **Amazon S3** stores versioned evidence and **Proof Packs** locked for 365 days with **Object Lock**.

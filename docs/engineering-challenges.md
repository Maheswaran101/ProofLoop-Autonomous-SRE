# Engineering Challenges & Solutions — ProofLoop

## 1. Transient Bedrock Throttling & Orchestrator Failures
- **Challenge:** Multi-agent pipelines hitting Amazon Bedrock under concurrent ticket analysis risked cascading failures.
- **Solution:** Implemented **exponential backoff retry logic**, robust orchestrator error boundaries, and **correlation ID middleware** for end-to-end tracing.

## 2. Cyclic AWS CDK Stack Dependencies
- **Challenge:** Cross-stack references between the Frontend and Foundation CDK stacks prevented clean deployments.
- **Solution:** Refactored construct boundaries and added `ApprovalRecord.public_view` to break the cycle cleanly.

## 3. DynamoDB Multi-Tenant Querying
- **Challenge:** Schema mismatches during tenant-scoped ticket lookups caused runtime query errors.
- **Solution:** Implemented and validated `query_tenant_items` with normalized optional target fields and clean HTTP 422 error formatting.

## 4. Production UX Collisions & Stale Auth State
- **Challenge:** Overlapping modals, broken `askAgent` routing, collapsed navbar state, and incomplete logout cleanup degraded production usability.
- **Solution:** Resolved modal collisions, wired investigation & ticket-detail workflows cleanly, enforced same-origin API URLs in production, and ensured full client state cleanup on logout.

## 5. Preventing Unverified Ticket Closures
- **Challenge:** AI agents can hallucinate success if allowed to close incidents based solely on action execution status.
- **Solution:** Enforced a **deterministic closure gate** backed by 5 independent verification engines and immutable **ECDSA P-256 signed Proof Packs**.

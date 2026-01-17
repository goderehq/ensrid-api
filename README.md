# Ensrid API Gateway 🌐

The Ensrid API Gateway is the public entry point into the Ensrid Trust Protocol.  
It bridges the **Protocol Engine** with the outside world: marketplaces, logistics platforms, gig networks, and financial partners.

---

## 1. Responsibilities

- **Partner Authentication & Authorization**
  - API key / secret management for tenants (e.g. Godere, future partners).
  - Scoped access (test vs production, per‑feature permissions).

- **Idempotency & Safety**
  - Idempotency keys for all mutating requests.
  - Protection against double‑locks and double‑charges on retries.

- **PSP / Bank Adapters**
  - Pluggable adapters for Nigerian PSPs/banks (e.g. Monnify, Providus, Wema, etc.).
  - Normalized interface for:
    - Locking funds (commit).
    - Releasing funds (settle).
    - Reversals and refunds (where allowed by contract).

- **Rate Limiting & Abuse Protection**
  - Per‑partner rate limits.
  - PIN verification endpoints are protected by strict attempt limits.

---

## 2. API Surface (v1 Sketch)

> Example paths – actual schema may evolve.

- `POST /v1/handshakes/initiate`
  - Creates a new Ensrid Handshake.
  - Locks funds via the configured PSP adapter.
  - Returns handshake ID, masked state, and any client prompts.

- `POST /v1/handshakes/verify`
  - Validates a Handshake PIN or verification payload.
  - On success, triggers settlement across merchant/agent/platform accounts.

- `GET /v1/trust-scores/:actorId`
  - Returns the Ensrid Score and basic trust metadata for a given actor.

- `GET /v1/handshakes/:id`
  - Fetches current handshake state and selected audit fields.

---

## 3. Integration with Godere

Godere integrates with Ensrid through a dedicated adapter (e.g. `godere-ensrid-integration`).

- Godere sends:
  - Order/transaction metadata.
  - Participant IDs (merchant, agent, customer).
  - Amounts and currencies.

- Ensrid API:
  - Executes trust logic via `ensrid-protocol`.
  - Issues lock/settle instructions to PSPs.
  - Emits webhooks (e.g. `ensrid.handshake.verified`, `ensrid.handshake.failed`, `ensrid.dispute.opened`).

This separation allows Godere to expand into new regions by simply configuring new PSP adapters in Ensrid, without rewriting marketplace logic.

---

## 4. Rate Limiting & PIN Security

- Default policy: **3 failed attempts per Handshake** before a cooldown or lockout is enforced.
- Per‑IP / per‑tenant throttling on sensitive endpoints.
- All verification attempts are logged and may feed into risk models.

---

## 5. Running Locally

> High‑level outline; fill in with actual commands once tech stack is finalized.

```bash
cp .env.example .env
# configure DB, PSP sandbox keys, etc.

npm install
npm run dev
```

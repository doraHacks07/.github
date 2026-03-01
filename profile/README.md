# Matan Neobank

Private payment rails for the next generation of on-chain commerce.

Matan combines wallet-native onboarding, private account infrastructure, and programmable payment routing so users can move value without exposing sensitive financial behavior on public chains.

---

## Product Thesis

Traditional crypto payments force a tradeoff: either transactions are fast and transparent, or private but hard to use.  
Matan bridges that gap with a neobank-style platform built on Unlink + Monad:

- Wallet-first onboarding with MetaMask-linked identity
- Private account layer powered by Unlink addresses
- Configurable routing: instant settlement or privacy-enhanced delayed flow
- Verifiable outcomes with internal status tracking + on-chain checks

The result is a payment foundation designed for consumer apps, marketplaces, and fintech teams that need privacy without sacrificing UX.

---

## System Design (MVP)

### Architecture Overview

```mermaid
flowchart LR
    U[End User / Merchant App] --> A[API Layer - Express]
    A --> I[Identity + Account Services]
    A --> T[Transaction Intake]
    A --> Q[Internal Ledger + State Machine]
    Q --> W1[Deposit Watcher Worker]
    Q --> W2[Executor Worker]
    W2 --> R[Routing Engine]
    R --> B[Burner Wallet Pool]
    R --> L[Liquidity Controls]
    W1 --> C[Monad RPC]
    W2 --> C
    I --> U2[Unlink Account Layer]
    Q --> D[(Operational DB)]
    L --> D
```

### High-Level Components

1. **API Layer**
   - Entry point for account creation, auth, balances, initiate, status, verify.
   - Applies CORS and global rate limiting.

2. **Identity and Account Services**
   - Wallet challenge/response signature auth.
   - Optional JWT issuance.
   - Account provisioning to Unlink with encrypted seed persistence.

3. **Transaction Intake**
   - Validates initiate requests.
   - Computes fee estimate.
   - Generates per-transaction deposit address.
   - Creates internal transaction record in `AWAITING_DEPOSIT`.

4. **Workers and Orchestration**
   - **Deposit Watcher:** scans chain blocks, detects deposits, tracks confirmations.
   - **Executor:** executes fast or delayed routing, retries failures, writes dead letters.

5. **Routing Engine**
   - **Fast mode:** liquidity-backed immediate payout.
   - **Delayed mode:** fragmented transfer path through rotating burners with randomized hop delays.

6. **Control and Observability**
   - Liquidity ledger (`IN` / `OUT`) and reserve-ratio checks.
   - Chain event logs, fragment/hop tracking, status endpoint by `internal_tx_id`.

---

## End-to-End Payment Lifecycle

### A) Onboarding and Account Linking

1. User connects wallet.
2. Backend creates/signs challenge.
3. User signs challenge via wallet.
4. Backend verifies signature and (optionally) issues JWT.
5. User creates username + Unlink account.

### B) Payment Initiation

1. Client calls initiate with sender, vendor, amount, mode, optional hop count.
2. Backend validates payload and calculates estimated fee.
3. Backend creates ephemeral deposit wallet for this internal transaction.
4. Response returns:
   - `internal_tx_id`
   - `deposit_address`
   - `estimated_fee`

### C) Deposit Confirmation

1. User funds `deposit_address`.
2. Deposit watcher detects transfer on Monad.
3. Confirmations are tracked until threshold.
4. Transaction transitions to `ROUTING`.

### D) Routing and Settlement

- **Fast mode**
  - Liquidity check passes reserve policy.
  - Immediate settlement transfer to recipient.
  - Status moves to `COMPLETED` with `final_tx_hash`.

- **Delayed mode**
  - Amount may be split into fragments.
  - Each fragment traverses burner path with randomized delays.
  - Final hop settles to recipient; fragment and hop records persisted.
  - Status finalizes as `COMPLETED`.

### E) Verification and Tracking

- `status` endpoint returns current state and optional error details.
- `verify` endpoint confirms final tx existence on-chain.
- Internal ledger keeps immutable ops history for audit and debugging.

---

## Transaction State Machine

```mermaid
stateDiagram-v2
    [*] --> AWAITING_DEPOSIT
    AWAITING_DEPOSIT --> CONFIRMING: deposit detected
    CONFIRMING --> ROUTING: confirmations met
    ROUTING --> SETTLING: execution starts
    SETTLING --> COMPLETED: settled
    ROUTING --> FAILED: unrecoverable error
    SETTLING --> ROUTING: retryable failure
    SETTLING --> FAILED: max retries exceeded
    AWAITING_DEPOSIT --> FAILED: timeout / invalid state
    CONFIRMING --> FAILED: chain/validation failure
```

---

## Data Model (Operational View)

- **users**
  - Wallet identity, username, Unlink address, encrypted mnemonic.

- **transactions**
  - Core lifecycle record: amount, mode, hop count, confirmations, fees, status, final hash.

- **transaction_fragments**
  - Fragmented delayed-route units.

- **transaction_hops**
  - Per-hop execution scheduling and tx hashes.

- **burners**
  - Rotating burner wallets, usage counters, expiry metadata.

- **liquidity_ledger**
  - Pool inflow/outflow records for solvency controls.

- **chain_events**
  - Event log for settlement and monitoring.

- **system_state**
  - Worker cursors and runtime checkpoints.

- **dead_letters**
  - Failed jobs after retry exhaustion.

---

## Security and Reliability Controls

### Security Controls

- Wallet signature challenge with short TTL.
- Encrypted key material at rest.
- Input validation on routing parameters.
- Optional JWT for app session integration.

### Reliability Controls

- Confirmations gate before routing execution.
- Exponential backoff behavior for RPC rate-limit conditions.
- Retry budget with dead-letter queue on repeated failures.
- Burner rotation by age and tx count.
- Configurable worker loop intervals and safety limits.

### Financial Risk Controls

- Liquidity reserve ratio check before fast settlement.
- Full internal ledgering of liquidity in/out movements.

---

## API Surface (Product-Level)

- `POST /api/account` - Provision private account + username
- `GET /api/balances` - Fetch private account balances
- `POST /api/auth/challenge` - Create sign-in challenge
- `POST /api/auth/verify` - Verify signature and optionally issue JWT
- `POST /api/initiate` - Start private-routed transfer
- `GET /api/status/:internalTxId` - Get transaction lifecycle status
- `GET /api/verify/:txHash` - Verify settlement hash on chain

---

## Current Scope and Boundaries

- Network: **Monad Testnet**
- Privacy substrate: **Unlink**
- Architecture: **Express + TypeScript + worker-driven orchestration**
- Persistence: **SQLite-compatible local operational store**
- Routing model: **Custodial privacy routing (MVP)**

This phase is focused on flow correctness, controllability, and observability.  
Next stages include production-grade storage, managed job infra, tenant isolation, richer auth middleware, and deeper compliance/reporting tooling.

---

## North Star

Matan aims to become the default private payment engine for crypto-native apps:

- Seamless wallet onboarding
- Privacy-preserving transfers by default
- Configurable speed/privacy tradeoffs
- Compliance-ready operational visibility for teams

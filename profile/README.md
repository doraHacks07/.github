# Matan Neobank

Private payment rails for the next generation of on-chain commerce.

Matan combines wallet-native onboarding, private account infrastructure, and programmable payment routing so users can move value without exposing sensitive financial behavior on public chains.

## Product Pitch

Traditional crypto payments force a tradeoff: either transactions are fast and transparent, or private but hard to use.  
Matan bridges that gap with a neobank-style backend built on Unlink and Monad:

- **Wallet-first onboarding** with MetaMask-linked identity
- **Private account layer** powered by Unlink addresses
- **Configurable routing** that supports both instant settlement and privacy-enhanced delayed paths
- **Verifiable outcomes** with on-chain transaction checks and internal lifecycle tracking

The result is a payment foundation designed for consumer apps, marketplaces, and fintech teams that need privacy without sacrificing UX.

## What We Have Built

### 1) Private Account Infrastructure

- Users connect an EVM wallet and create a unique username-backed Unlink account.
- Seed material is encrypted at rest before persistence.
- Balance retrieval supports private account monitoring while preserving wallet-linked identity.

### 2) Wallet Signature Authentication

- Challenge-response sign-in flow using wallet signatures.
- Optional JWT issuance for session-style app integration.
- Supports secure login without passwords.

### 3) Privacy Routing Engine

Matan includes a custodial routing backend with two operational modes:

- **Fast mode:** liquidity-backed near-immediate settlement to recipient address.
- **Delayed mode:** fragmented transfers routed across rotating burner wallets with randomized hop timing.

This enables flexible UX by product segment: instant checkout when speed matters, obfuscated routing when privacy is prioritized.

### 4) Operational Reliability Layer

- Deposit watcher that scans chain activity and advances transactions after required confirmations.
- Executor worker that processes routing/settlement with retry logic and dead-letter handling.
- Status machine for deterministic transaction state transitions.

### 5) Auditability and Risk Controls

- Internal transaction IDs and status endpoints for lifecycle visibility.
- Liquidity ledger to track pool inflows/outflows.
- Chain-event logging for settlement traceability.
- Reserve-ratio checks to gate fast-settlement risk exposure.

## Why This Matters

On-chain financial activity is increasingly public, permanent, and analyzable. For many use cases, that is a product risk:

- users do not want their spending graph exposed,
- merchants do not want competitors inferring revenue flow,
- platforms need defensible controls around liquidity and execution reliability.

Matan addresses this by providing privacy-aware payment orchestration with the ergonomics of modern fintech APIs.

## Current Scope (MVP)

- Network: **Monad Testnet**
- Privacy account substrate: **Unlink**
- Backend architecture: **Express + TypeScript + worker-driven routing**
- Data layer: **SQLite-compatible local persistence for transaction and ops state**

Current implementation prioritizes correctness of flow, observability, and routing logic. Production hardening (multi-tenant infra, managed persistence, and advanced auth/session controls) is the next stage.

## North Star

Matan’s direction is to become the default private payment engine for crypto-native apps:

- seamless wallet onboarding,
- privacy-preserving transfers by default,
- configurable speed/privacy tradeoffs,
- compliance-ready operational visibility for teams.

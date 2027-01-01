# Product Requirements Document (PRD): MeterLock

| Field | Detail |
| :--- | :--- |
| **Product Name** | **MeterLock** |
| **Version** | `v1.0.0-mvp` |
| **Category** | PropTech / Utility FinOps — Sub-Meter Reconciliation & Token Allocation Engine |
| **Target Environment** | Multi-tenant residential compounds, serviced apartments, and commercial plazas in Nigeria |
| **Core Guarantee** | Exact integer minor-unit conservation (`kobo` & `millikWh`), idempotent token/transfer matching, and append-only reconciliation audit trails |

---

## 1. Executive Summary & Problem Statement
Multi-tenant compounds, serviced apartments, and commercial plazas across Nigeria—especially in high-density urban hubs like Lagos and Ilorin—lose substantial revenue and face constant disputes over prepaid sub-meter top-ups and shared backup-power billing. Tenants frequently submit bank transfer screenshots via WhatsApp, caretakers track credits in mutable spreadsheets, and unallocated feeder losses or duplicate receipt claims go undetected until a building's main utility account faces disconnection.

**MeterLock** is a deterministic sub-meter credit and reconciliation engine. It represents energy and currency in exact integer minor units (`millikWh` and `kobo`), enforces idempotent payment/token claim deduplication, ties every unit credit allocation to a building-level reconciliation run (including an explicit loss/parasitic-load bucket), and locks credit issuance when conservation or balance gates fail.

---

## 2. Goals & Non-Goals

### Goals (V1)
* **Exact Integer Accounting:** Store all balances, tariffs, and surcharges as `BIGINT` minor units (`millikWh` and `kobo`)—zero floating-point rounding drift.
* **Idempotent Claim Ingestion:** Deduplicate bank transfer references, voucher/token codes, and offline outbox replays using `idempotency_key` and row-level locks.
* **Feeder-to-Unit Conservation:** Reconcile bulk feeder credit/consumption against the sum of sub-meter allocations plus an explicit `LOSS_AND_SHARED` bucket.
* **Dispute & Arrears Gating:** Surface duplicate claims, negative balances, and unverified generator/inverter surcharges in a dedicated hold queue.

### Non-Goals (V1)
* Direct hardware firmware flashing or proprietary AMI/PLC meter-head control.
* Automated payment-gateway settlement or bank-account sweeping (V1 ingests transfer references/CSV statements and tracks verification state).
* Consumer utility-bill marketplace or peer-to-peer energy trading.

---

## 3. Target Users & Core Jobs-to-be-Done
1. **Facility Managers & Estate Accountants:** Need exact feeder-vs-sub-meter conservation checks and an unalterable ledger explaining every kobo/kWh variance.
2. **Caretakers / Billing Desks:** Need fast receipt-to-unit matching that rejects accidental double-credits before a voucher or credit is issued.
3. **Tenants & Commercial Occupants:** Need transparent statements showing base credit, generator/inverter surcharges, loss allocation, and remaining balance.

---

## 4. Functional Requirements

### Module A: Buildings, Feeders & Sub-Meters
* **FR-A1 (Hierarchy Modeling):** Register `buildings`, `feeders` (grid, gen, inverter/hybrid), and `sub_meters` (units/flats/shops) with `tariff_kobo_per_kwh_milli` (or scaled integer tariff) and `allow_negative_balance` policy.
* **FR-A2 (Meter Read Snapshots):** Record monotonic `register_millikwh` snapshots with `captured_at` and source (`MANUAL_PHOTO`, `CSV`, `SIMULATOR`) to compute period deltas without negative rollbacks.

### Module B: Token Claims & Idempotent Allocation
* **FR-B1 (Claim Deduplication):** Every incoming payment/token claim carries `claim_ref` (normalized) and `idempotency_key`. Replays return the original allocation receipt without mutating balances.
* **FR-B2 (Surcharge & Loss Split):** Supports splitting a top-up into `CREDIT_ALLOCATION`, `GEN_SURCHARGE`, and `SERVICE_CHARGE` entries in a single atomic transaction.

### Module C: Reconciliation Runs & Hold Queue
* **FR-C1 (Run Lifecycle):** Group feeder top-ups/reads and unit allocations into `reconciliation_runs` with explicit conservation math (`feeder_pool_millikwh == sum(unit_allocations) + loss_bucket_millikwh`).
* **FR-C2 (Duplicate & Variance Holds):** Route conflicting claims (`DUPLICATE_REF`, `CONSERVATION_MISMATCH`, `OVERDRAFT_BLOCK`) to a review queue requiring manager resolution before closing the run.

---

## 5. Conservation & Reconciliation State Machine

```text
[DRAFT_RUN]
     │  lock feeder pool & ingest claims (idempotent)
     ▼
[COLLECTING]
     │  run conservation check
     ├── sum(allocations) + loss_bucket == feeder_pool
     │   AND zero unresolved CRITICAL holds ────────────► [BALANCED]
     │                                                        │  manager sign-off
     │                                                        ▼
     │                                                 [SEALED_LOCKED] (terminal)
     │
     └── mismatch OR duplicate/unverified claim ──────► [VARIANCE_HOLD]
                                                              │
                               ┌──────────────────────────────┴──────────────────────────────┐
                               ▼                                                             ▼
                 [ADJUSTMENT_POSTED]                                             [DISPUTE_ESCALATED]
                  (re-verify conservation)                                       (supervisor override + audit)
```

### Transition Guards
* **Conservation Gate:** `BALANCED` → `SEALED_LOCKED` requires `feeder_pool_millikwh = allocated_sum_millikwh + loss_bucket_millikwh` and `open_critical_holds = 0`.
* **Immutability After Seal:** Once a `reconciliation_runs` row enters `SEALED_LOCKED`, prior `credit_entries` cannot be edited; corrections must post a new adjustment run.
* **Concurrency Lock:** `SELECT ... FOR UPDATE` on `sub_meters` and `token_claims` prevents race-condition double credits.

---

## 6. Sub-Meter Reconciliation Schema (PostgreSQL)

```sql
CREATE TABLE buildings (
  id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  code                TEXT NOT NULL UNIQUE,
  name                TEXT NOT NULL,
  currency            TEXT NOT NULL DEFAULT 'NGN',
  created_at          TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE TABLE sub_meters (
  id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  building_id         UUID NOT NULL REFERENCES buildings(id),
  unit_label          TEXT NOT NULL,
  meter_serial        TEXT NOT NULL,
  balance_millikwh    BIGINT NOT NULL DEFAULT 0,
  balance_kobo        BIGINT NOT NULL DEFAULT 0,
  allow_overdraft     BOOLEAN NOT NULL DEFAULT FALSE,
  status              TEXT NOT NULL CHECK (status IN ('ACTIVE', 'SUSPENDED', 'ARCHIVED')),
  created_at          TIMESTAMPTZ NOT NULL DEFAULT NOW(),
  UNIQUE (building_id, meter_serial)
);

CREATE TABLE reconciliation_runs (
  id                      UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  building_id             UUID NOT NULL REFERENCES buildings(id),
  period_label            TEXT NOT NULL,
  state                   TEXT NOT NULL CHECK (
                            state IN (
                              'DRAFT_RUN',
                              'COLLECTING',
                              'VARIANCE_HOLD',
                              'DISPUTE_ESCALATED',
                              'BALANCED',
                              'SEALED_LOCKED'
                            )
                          ),
  feeder_pool_millikwh    BIGINT NOT NULL CHECK (feeder_pool_millikwh >= 0),
  allocated_sum_millikwh  BIGINT NOT NULL DEFAULT 0 CHECK (allocated_sum_millikwh >= 0),
  loss_bucket_millikwh    BIGINT NOT NULL DEFAULT 0 CHECK (loss_bucket_millikwh >= 0),
  open_critical_holds     INT NOT NULL DEFAULT 0 CHECK (open_critical_holds >= 0),
  sealed_at               TIMESTAMPTZ,
  created_at              TIMESTAMPTZ NOT NULL DEFAULT NOW(),
  UNIQUE (building_id, period_label)
);

CREATE TABLE token_claims (
  id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  building_id         UUID NOT NULL REFERENCES buildings(id),
  sub_meter_id        UUID NOT NULL REFERENCES sub_meters(id),
  claim_ref           TEXT NOT NULL,
  amount_kobo         BIGINT NOT NULL CHECK (amount_kobo > 0),
  idempotency_key     UUID NOT NULL UNIQUE,
  status              TEXT NOT NULL CHECK (status IN ('POSTED', 'DUPLICATE_REJECTED', 'HELD')),
  created_at          TIMESTAMPTZ NOT NULL DEFAULT NOW(),
  UNIQUE (building_id, claim_ref)
);

CREATE TABLE credit_entries (
  id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  run_id              UUID NOT NULL REFERENCES reconciliation_runs(id),
  sub_meter_id        UUID REFERENCES sub_meters(id),
  claim_id            UUID REFERENCES token_claims(id),
  entry_type          TEXT NOT NULL CHECK (
                        entry_type IN (
                          'CREDIT_ALLOCATION',
                          'GEN_SURCHARGE',
                          'LOSS_BUCKET_ALLOCATION',
                          'REVERSAL_ADJUSTMENT'
                        )
                      ),
  delta_millikwh      BIGINT NOT NULL,
  delta_kobo          BIGINT NOT NULL,
  idempotency_key     UUID NOT NULL UNIQUE,
  actor_id            TEXT NOT NULL,
  created_at          TIMESTAMPTZ NOT NULL DEFAULT NOW()
);
```

---

## 7. Non-Negotiable Testable Invariants (TDD Targets)
1. **Invariant 1 (Claim Idempotency):** *Replaying an identical `idempotency_key` or `(building_id, claim_ref)` N times creates exactly one `POSTED` claim and never increments `sub_meters.balance_millikwh` or `balance_kobo` more than once.*
2. **Invariant 2 (Feeder Conservation):** *For every `SEALED_LOCKED` reconciliation run, `feeder_pool_millikwh = allocated_sum_millikwh + loss_bucket_millikwh` and `open_critical_holds = 0`.*
3. **Invariant 3 (Ledger-to-Balance Parity):** *For every `sub_meter`, `balance_millikwh` equals `SUM(delta_millikwh)` across all `credit_entries` referencing that meter (excluding building-level loss rows).*
4. **Invariant 4 (Overdraft Protection):** *When `allow_overdraft = FALSE`, no transaction may commit a negative `balance_millikwh`.*

---

## 8. Two-Week MVP Roadmap

| Window | Focus | Deliverables |
| :--- | :--- | :--- |
| **Days 1–3** | Schema & Ledger Guards | PostgreSQL schema, `CHECK` & unique constraints, idempotent claim ingestion service, TDD tests for Invariants 1 & 4 |
| **Days 4–7** | Conservation Engine | Reconciliation run state machine, feeder-to-unit conservation verifier, adjustment/reversal entries, TDD tests for Invariants 2 & 3 |
| **Days 8–10** | Operator Console | Next.js App Router unit balance board, claim matching queue, loss-bucket diff visualizer |
| **Days 11–14** | Exports & Demo Harness | Tenant statement CSV/PDF generator, seeded duplicate-claim & feeder-mismatch demo script, CI test gate |

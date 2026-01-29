# M06 AFK Management - Requirements Specification

**Module ID**: M06  
**Priority**: P2  
**Phase**: 2  
**Status**: 📋 Requirements

---

## 1. Overview

### 1.1 Purpose
Manage Aktív Felhasználói Közösség (Active User Communities / AFK) portfolios. AFKs aggregate small-scale prosumers (PV + storage) under a single balance group, enabling collective market participation.

### 1.2 Scope
- Member registration and management
- Portfolio aggregation
- Allocation rules for energy flows
- Settlement with members
- Regulatory compliance

### 1.3 Success Criteria
- [ ] Support for 100+ AFK members initially
- [ ] Automated monthly settlement per member
- [ ] Compliance with AFK regulatory requirements

---

## 2. AFK Concept

### 2.1 Regulatory Background

Per Hungarian regulations (VET, Government Decrees):
- AFKs allow residential/small commercial prosumers to participate collectively
- Single balance group responsibility held by aggregator (EEV)
- Members have individual metering but collective settlement
- Flexibility services possible through aggregation

### 2.2 Member Types

| Type | Typical Size | Features |
|------|--------------|----------|
| Residential PV | 5-10 kW | Net metering, self-consumption |
| Small Commercial PV | 10-50 kW | With/without storage |
| Prosumer with BESS | Variable | Dispatchable storage |

---

## 3. Business Requirements

### 3.1 Member Management

| ID | Requirement | Priority | Notes |
|----|-------------|----------|-------|
| BR-01 | System SHALL register AFK members | Must | Onboarding |
| BR-02 | System SHALL store member contract details | Must | Terms, dates |
| BR-03 | System SHALL track member PODs | Must | Meter association |
| BR-04 | System SHALL support member exit | Must | Offboarding |
| BR-05 | System SHALL maintain member contact info | Should | Communication |

### 3.2 Portfolio Aggregation

| ID | Requirement | Priority | Notes |
|----|-------------|----------|-------|
| BR-06 | System SHALL aggregate member generation | Must | For scheduling |
| BR-07 | System SHALL aggregate member consumption | Must | For scheduling |
| BR-08 | System SHALL calculate net portfolio position | Must | Export/import |
| BR-09 | System SHALL provide portfolio forecasts | Should | M05 integration |

### 3.3 Allocation & Settlement

| ID | Requirement | Priority | Notes |
|----|-------------|----------|-------|
| BR-10 | System SHALL allocate energy costs/revenues | Must | Per member |
| BR-11 | System SHALL support multiple allocation methods | Should | Pro-rata, fixed |
| BR-12 | System SHALL generate member statements | Must | Monthly |
| BR-13 | System SHALL integrate with billing | Should | Invoice generation |

### 3.4 Flexibility (Future)

| ID | Requirement | Priority | Notes |
|----|-------------|----------|-------|
| BR-14 | System SHALL aggregate member flexibility | Could | For M09 |
| BR-15 | System SHALL compensate members for activations | Could | Settlement |

---

## 4. Functional Requirements

### 4.1 Member Onboarding

```
FR-01: Member Registration
├── Capture:
│   ├── Personal/company information
│   ├── POD details (EIC code, meter)
│   ├── Installation details (PV size, BESS)
│   ├── Contract terms (start date, pricing)
│   └── Banking details
├── Validation:
│   ├── POD exists in M01
│   ├── No conflicting memberships
│   └── Contract completeness
├── Activation:
│   ├── Add to AFK balance group
│   ├── Start data collection
│   └── Notify member
└── Documentation: Generate membership agreement
```

### 4.2 Portfolio Aggregation

```
FR-02: Portfolio Calculation
├── Input:
│   ├── All member POD readings (M01)
│   ├── Member installation capacities
│   └── Time period
├── Aggregation:
│   ├── Sum all generation (export)
│   ├── Sum all consumption (import)
│   ├── Calculate net (gen - cons)
│   └── By 15-min period
├── Output:
│   ├── Portfolio totals
│   ├── Member contributions
│   └── Imbalance position
└── Frequency: Daily (for D-1), real-time (if M07 active)
```

### 4.3 Settlement Engine

```
FR-03: Member Settlement
├── Input:
│   ├── Member metered data (M01)
│   ├── Market prices (M04)
│   ├── Allocation rules (config)
│   └── Contract terms
├── Calculation:
│   ├── Energy exported value (MWh × price)
│   ├── Energy imported cost (MWh × price)
│   ├── Network fees (if applicable)
│   ├── Platform fee (EEV margin)
│   └── Net settlement amount
├── Output:
│   ├── Member statement
│   ├── Payment/invoice amount
│   └── Detailed breakdown
└── Schedule: Monthly (M+5 for M data)
```

---

## 5. Integration Points

### 5.1 Inbound

| Source | Data | Frequency |
|--------|------|-----------|
| M01 Metering Data | Member metered data | Daily |
| M04 Market Data | Settlement prices | Monthly |
| CRM (external) | Member master data | On change |

### 5.2 Outbound

| Target | Data | Frequency |
|--------|------|-----------|
| M03 Scheduling | Aggregated forecast | Daily |
| M10 Reporting | Settlement reports | Monthly |
| Billing System | Invoice data | Monthly |

---

## 6. Data Model (Summary)

```
AFKCommunity
├── id: UUID
├── name: String
├── balance_group_id: FK → BalanceGroup
├── entity_id: FK → Entity
├── status: Enum (active, closed)
└── created_at, updated_at

AFKMember
├── id: UUID
├── community_id: FK → AFKCommunity
├── member_type: Enum (residential, commercial)
├── name: String
├── contact_info: JSON
├── pod_id: FK → POD
├── installation_capacity_kw: Decimal
├── storage_capacity_kwh: Decimal
├── contract_start: Date
├── contract_end: Date
├── pricing_scheme: String
├── status: Enum (active, pending, terminated)
└── created_at, updated_at

AFKSettlement
├── id: UUID
├── member_id: FK → AFKMember
├── period_start: Date
├── period_end: Date
├── energy_exported_kwh: Decimal
├── energy_imported_kwh: Decimal
├── export_revenue: Decimal
├── import_cost: Decimal
├── fees: Decimal
├── net_amount: Decimal
├── currency: Enum
├── status: Enum (draft, approved, paid)
└── created_at, updated_at
```

---

## 7. Open Questions

1. [ ] How many AFK communities are planned?
2. [ ] What are the current allocation/pricing models?
3. [ ] Is there an existing member management system?
4. [ ] What is the settlement timeline (M+5 days)?
5. [ ] Will AFK members provide flexibility for balancing?


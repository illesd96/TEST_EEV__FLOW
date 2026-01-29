# M09 Balancing Aggregator - Requirements Specification

**Module ID**: M09  
**Priority**: P4 (Critical for MAVIR deadline)  
**Phase**: 4  
**Status**: 📋 Requirements

---

## 1. Overview

### 1.1 Purpose
Enable participation in MAVIR balancing markets (aFRR/mFRR) as an aggregator. This module manages capacity tenders, activation signal handling, real-time dispatch to assets, settlement calculation, and MAVIR compliance.

### 1.2 Scope
- aFRR (automatic Frequency Restoration Reserve) participation
- mFRR (manual Frequency Restoration Reserve) participation
- Tender/bid submission to BOSS system
- MAVIR signal reception (Spectrum/TTMR interfaces)
- Real-time asset dispatch via M07
- Performance monitoring and settlement support
- Reference value calculation for settlement

### 1.3 Critical Deadline
> ⚠️ **DEADLINE: December 31, 2026**  
> Must be production-ready for 2027 MAVIR tenders.  
> Qualification testing must be complete by Q4 2026.

### 1.4 Success Criteria
- [ ] MAVIR qualification achieved
- [ ] aFRR activation response < 5 minutes (ramping)
- [ ] mFRR activation response < 15 minutes
- [ ] 95%+ availability during contracted periods
- [ ] Settlement deviation < 5%

---

## 2. Regulatory Context

### 2.1 MAVIR Requirements

Based on knowledge base documents:

| Requirement | aFRR | mFRR |
|-------------|------|------|
| Minimum capacity | 1 MW | 1 MW |
| Full activation time | 5 min | 15 min |
| Metering | 4-second resolution | 1-minute |
| Control signal | IEC 104 (Spectrum) | Via BOSS |
| Qualification | Required | Required |

### 2.2 Tender Process

| Tender Type | Frequency | Lead Time |
|-------------|-----------|-----------|
| Annual | December | Y+1 |
| Monthly | Monthly | M+1 |
| Daily | D-1 | D |

---

## 3. Business Requirements

### 3.1 Capacity Tender Management

| ID | Requirement | Priority | Notes |
|----|-------------|----------|-------|
| BR-01 | System SHALL calculate available capacity for tender | Must | From M07 flexibility |
| BR-02 | System SHALL support annual/monthly/daily tenders | Must | MAVIR process |
| BR-03 | System SHALL generate tender documents | Should | PDF/XML |
| BR-04 | System SHALL track tender status (submitted, won, lost) | Must | Portfolio view |
| BR-05 | System SHALL manage capacity obligations | Must | Contracted MW |

### 3.2 BOSS Integration

| ID | Requirement | Priority | Notes |
|----|-------------|----------|-------|
| BR-06 | System SHALL upload bids to BOSS | Must | API integration |
| BR-07 | System SHALL download tender results from BOSS | Must | Won capacity |
| BR-08 | System SHALL submit activation offers | Must | Energy bids |
| BR-09 | System SHALL receive activation commands | Must | For mFRR |

### 3.3 MAVIR Signal Handling (aFRR)

| ID | Requirement | Priority | Notes |
|----|-------------|----------|-------|
| BR-10 | System SHALL receive signals from Spectrum (IEC 104) | Must | Real-time |
| BR-11 | System SHALL send metering data to TTMR (Modbus) | Must | Every 4 sec |
| BR-12 | System SHALL calculate and send gradient signal | Must | Dynamic |
| BR-13 | System SHALL handle signal failover | Must | Redundancy |

### 3.4 Real-Time Dispatch

| ID | Requirement | Priority | Notes |
|----|-------------|----------|-------|
| BR-14 | System SHALL translate MAVIR signals to asset commands | Must | Via M07 |
| BR-15 | System SHALL distribute activation across assets | Must | Optimization |
| BR-16 | System SHALL respect asset limits and SOC | Must | Safety |
| BR-17 | System SHALL track activation vs delivery | Must | Performance |

### 3.5 Reference Value Calculation

| ID | Requirement | Priority | Notes |
|----|-------------|----------|-------|
| BR-18 | System SHALL calculate reference for settlement | Must | Baseline |
| BR-19 | System SHALL support multiple reference methods | Should | Per DM Lab analysis |
| BR-20 | System SHALL store reference with actual for audit | Must | Compliance |

### 3.6 Settlement Support

| ID | Requirement | Priority | Notes |
|----|-------------|----------|-------|
| BR-21 | System SHALL calculate delivered energy per activation | Must | MWh |
| BR-22 | System SHALL calculate deviation from instruction | Must | Penalty calc |
| BR-23 | System SHALL generate settlement reports | Must | MAVIR format |

---

## 4. Functional Requirements

### 4.1 Capacity Aggregation

```
FR-01: Available Capacity Calculation
├── Input (from M07):
│   ├── Each asset's current flexibility (up/down MW)
│   ├── SOC and storage duration
│   ├── Scheduled commitments
│   └── Maintenance windows
├── Process:
│   ├── Sum available flexibility per direction
│   ├── Apply aggregation factors (communication margin)
│   ├── Calculate sustainable duration
│   ├── Consider ramp rates
│   └── Reserve buffer (10% recommended)
├── Output:
│   ├── Available aFRR up capacity (MW)
│   ├── Available aFRR down capacity (MW)
│   ├── Available mFRR capacity (MW)
│   └── Duration capability (hours)
└── Update: Real-time (every 15 seconds)
```

### 4.2 Tender Submission

```
FR-02: Tender Workflow
├── Tender Creation:
│   ├── Select tender type (annual, monthly, daily)
│   ├── Select product (aFRR up, aFRR down, mFRR)
│   ├── Enter capacity (MW)
│   ├── Enter price (EUR/MW/h or EUR/MWh)
│   ├── Enter availability periods
│   └── Select assets for backing
├── Validation:
│   ├── Check capacity available
│   ├── Check no overlapping commitments
│   ├── Check price reasonableness
│   └── Check qualification status
├── Submission:
│   ├── Generate tender document
│   ├── Submit to BOSS API
│   ├── Track confirmation
│   └── Store in database
└── Result Processing:
    ├── Download results from BOSS
    ├── Update commitment register
    └── Notify stakeholders
```

### 4.3 MAVIR Spectrum Interface (aFRR)

```
FR-03: IEC 104 Signal Handler
├── Connection:
│   ├── IEC 104 client to Spectrum servers
│   ├── Redundant connections (primary + backup)
│   ├── Automatic failover
│   └── Heartbeat monitoring
├── Signal Reception:
│   ├── Activation setpoint (MW)
│   ├── Timestamp
│   ├── Instruction ID
│   └── Store in signal log
├── Response:
│   ├── Calculate current delivered power
│   ├── Calculate gradient (slope)
│   ├── Send back to Spectrum
│   └── 4-second resolution
└── Error Handling:
    ├── Connection loss detection
    ├── Switch to backup
    ├── Alert operators
    └── Log all events
```

### 4.4 MAVIR TTMR Interface

```
FR-04: Modbus Server for TTMR
├── Server Configuration:
│   ├── Modbus TCP server
│   ├── Defined register map
│   └── MAVIR-provided address
├── Data Published:
│   ├── Current power delivery (MW)
│   ├── Available capacity (up/down)
│   ├── Status indicators
│   └── Gradient values
├── Update Frequency: 4 seconds
└── Logging: All reads logged
```

### 4.5 Activation Dispatch

```
FR-05: Activation Algorithm
├── Input:
│   ├── MAVIR activation signal (target MW)
│   ├── Current aggregated output
│   ├── Asset states from M07
│   └── Priority/cost configuration
├── Algorithm:
│   ├── Calculate delta required
│   ├── Select assets by priority order
│   ├── Distribute delta considering:
│   │   ├── Available headroom
│   │   ├── Ramp rate capability
│   │   ├── SOC state
│   │   └── Marginal cost
│   ├── Generate setpoints per asset
│   └── Send commands via M07
├── Monitoring:
│   ├── Track actual vs commanded
│   ├── Compensate for deviation
│   └── Log all decisions
└── Output: Executed MW matching instruction
```

### 4.6 Reference Calculation

```
FR-06: Reference Value Engine
├── Methods (configurable per asset type):
│   ├── Statistical (schedule-following)
│   ├── Reference inverter (PV)
│   ├── Peak sampling (PV)
│   ├── Irradiation-based (PV with sensor)
│   └── SOC-based (BESS)
├── Process:
│   ├── Capture reference at activation start
│   ├── Adjust reference during activation (if applicable)
│   ├── Calculate delivered delta (actual - reference)
│   └── Aggregate across assets
├── Storage:
│   ├── Reference value per 4-second interval
│   ├── Actual value per 4-second interval
│   ├── Delivered value per interval
│   └── Audit trail
└── Settlement: Use for MAVIR settlement calculation
```

### 4.7 Settlement Calculation

```
FR-07: Settlement Engine
├── Input:
│   ├── MAVIR activation instructions
│   ├── Delivered energy (reference-adjusted)
│   ├── Imbalance prices
│   └── Capacity prices
├── Calculations:
│   ├── Contracted capacity payment (MW × hours × price)
│   ├── Activation energy payment (MWh × price)
│   ├── Deviation penalty (if underdelivery)
│   └── Availability penalty (if unavailable)
├── Output:
│   ├── Settlement report
│   ├── Expected revenue
│   ├── Deviation analysis
│   └── Performance metrics
└── Export: MAVIR settlement format
```

---

## 5. DM Lab Integration Learnings

From DM Lab documentation, key features to implement or integrate:

| DM Lab Feature | EEV Implementation |
|----------------|-------------------|
| Reference calculation methods | Implement in FR-06 |
| Priority-based plant ordering | Implement in FR-05 |
| MAVIR Spectrum connector | May partner with DM Lab |
| MAVIR TTMR connector | May partner with DM Lab |
| Gradient calculation | Implement in FR-03 |
| Azure cloud deployment | Consider similar architecture |

---

## 6. Non-Functional Requirements

### 6.1 Performance

| Metric | Target |
|--------|--------|
| Signal reception latency | < 500 ms |
| Dispatch command latency | < 2 seconds |
| TTMR update latency | < 4 seconds |
| Settlement calculation | < 1 minute (per day) |

### 6.2 Availability

| Metric | Target |
|--------|--------|
| System availability | 99.9% |
| MAVIR connection availability | 99.95% |
| Failover time | < 10 seconds |

### 6.3 Compliance

- Full audit trail for MAVIR inspection
- Data retention for 7 years
- All activations logged with 4-second resolution
- Settlement data reproducible

---

## 7. Integration Points

### 7.1 Inbound

| Source | Protocol | Data | Frequency |
|--------|----------|------|-----------|
| MAVIR Spectrum | IEC 104 | Activation signals | Real-time |
| BOSS | REST API | Tender results, prices | Daily |
| M07 Asset Control | Internal API | Asset flexibility | 15 sec |
| M04 Market Data | Internal API | Imbalance prices | Hourly |

### 7.2 Outbound

| Target | Protocol | Data | Frequency |
|--------|----------|------|-----------|
| MAVIR TTMR | Modbus TCP | Metering data | 4 sec |
| MAVIR Spectrum | IEC 104 | Response signals | 4 sec |
| BOSS | REST API | Bids, tenders | Per submission |
| M07 Asset Control | Internal API | Dispatch commands | Real-time |
| M10 Reporting | Internal API | Settlement data | Daily |

---

## 8. Data Model (Summary)

```
BalancingContract
├── id: UUID
├── entity_id: FK → Entity
├── product: Enum (afrr_up, afrr_down, mfrr)
├── tender_type: Enum (annual, monthly, daily)
├── period_start: DateTime
├── period_end: DateTime
├── contracted_mw: Decimal
├── price_capacity: Decimal (EUR/MW/h)
├── price_energy: Decimal (EUR/MWh)
├── mavir_reference: String
├── status: Enum (active, expired, terminated)
└── assets: [Asset] (backing assets)

ActivationInstruction
├── id: UUID
├── contract_id: FK → BalancingContract
├── instruction_id: String (MAVIR ID)
├── instruction_time: DateTime
├── target_mw: Decimal
├── direction: Enum (up, down)
├── source: Enum (spectrum, boss)
└── status: Enum (received, executing, completed)

ActivationDelivery
├── id: UUID
├── instruction_id: FK → ActivationInstruction
├── timestamp: DateTime (4-second resolution)
├── reference_mw: Decimal
├── actual_mw: Decimal
├── delivered_mw: Decimal (actual - reference)
├── target_mw: Decimal
├── deviation_mw: Decimal
└── assets_detail: JSON (per-asset breakdown)

BalancingSettlement
├── id: UUID
├── contract_id: FK → BalancingContract
├── settlement_period: Date
├── capacity_payment: Decimal
├── energy_payment: Decimal
├── deviation_penalty: Decimal
├── availability_penalty: Decimal
├── net_amount: Decimal
├── currency: Enum
└── mavir_confirmed: Boolean
```

---

## 9. User Stories

| ID | Story | Acceptance Criteria |
|----|-------|---------------------|
| US-01 | As an operator, I want to see current activation status | Real-time dashboard |
| US-02 | As an operator, I want to see deviation from instructions | Actual vs target chart |
| US-03 | As a trader, I want to submit capacity tenders | Tender form with validation |
| US-04 | As a trader, I want to see tender results | Results dashboard |
| US-05 | As finance, I want settlement calculations | Detailed settlement report |
| US-06 | As management, I want availability metrics | Performance dashboard |

---

## 10. MAVIR Qualification

### 10.1 Qualification Steps

1. **Technical Documentation**: System description, communication specs
2. **Communication Test**: IEC 104 + Modbus connectivity
3. **Activation Test**: Simulated activations with response measurement
4. **Measurement Audit**: Metering accuracy verification
5. **Availability Demonstration**: System uptime during test period

### 10.2 Timeline (2026)

| Month | Activity |
|-------|----------|
| Jul | Requirements finalization |
| Aug | Core development |
| Sep | Internal testing, MAVIR pre-qualification |
| Oct | MAVIR qualification tests |
| Nov | Final certification |
| Dec | Production deployment |

---

## 11. Risk Factors

| Risk | Impact | Mitigation |
|------|--------|------------|
| MAVIR protocol changes | High | Early engagement, buffer time |
| Qualification failure | High | Multiple test rounds planned |
| DM Lab partnership delays | Medium | Parallel internal development |
| Asset availability issues | Medium | Diversified portfolio |
| Settlement disputes | Medium | Detailed logging, audit trail |

---

## 12. Open Questions

1. [ ] Will EEV pursue qualification independently or via DM Lab partnership?
2. [ ] What is the initial portfolio size (MW) for balancing?
3. [ ] Is there existing MAVIR portal access for tender submission?
4. [ ] What is the preferred reference calculation method?
5. [ ] Is geo-redundancy required for MAVIR connections?
6. [ ] What is the BOSS API specification?


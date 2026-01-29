# M03 Scheduling - Requirements Specification

**Module ID**: M03  
**Priority**: P1 (Critical)  
**Phase**: 1  
**Status**: 📋 Requirements

---

## 1. Overview

### 1.1 Purpose
Generate and submit energy schedules (menetrendek) to MAVIR and other TSOs. Schedules declare the planned energy flows for each balance group, derived from trades, forecasts, and physical asset operations.

### 1.2 Scope
- Schedule generation from trades and forecasts
- MAVIR XML format compliance
- Schedule submission via MAVIR portal/API
- Cross-border schedule coordination (SK, RO)
- Schedule versioning and amendments
- Deviation tracking (schedule vs actual)

### 1.3 Success Criteria
- [ ] Automated schedule generation from M02 positions
- [ ] MAVIR format compliance (100%)
- [ ] Submission within gate closure deadlines
- [ ] Support for intraday schedule updates

---

## 2. Schedule Types

### 2.1 Hungarian Market (MAVIR)

| Schedule Type | Deadline | Purpose |
|---------------|----------|---------|
| DAM Schedule | D-1 14:00 | Day-ahead declaration |
| ID Schedule | H-1 (rolling) | Intraday updates |
| Physical Schedule | H-1 | Actual delivery plan |
| aFRR Schedule | D-1 or H-1 | Balancing capacity |

### 2.2 Cross-Border (JAO/TSOs)

| Direction | Schedule To | Deadline |
|-----------|-------------|----------|
| HU → SK | SEPS | D-1 14:00 |
| HU → RO | Transelectrica | D-1 14:00 |
| SK → HU | MAVIR | D-1 14:00 |

---

## 3. Business Requirements

### 3.1 Schedule Generation

| ID | Requirement | Priority | Notes |
|----|-------------|----------|-------|
| BR-01 | System SHALL generate schedules from confirmed trades | Must | M02 integration |
| BR-02 | System SHALL include forecasted production (PV, wind) | Must | M05 integration |
| BR-03 | System SHALL include forecasted consumption | Must | M05 integration |
| BR-04 | System SHALL calculate net position per balance group | Must | Aggregation |
| BR-05 | System SHALL support multiple balance groups | Must | Per entity |
| BR-06 | System SHALL resolve to 15-minute intervals | Must | MAVIR requirement |

### 3.2 MAVIR Compliance

| ID | Requirement | Priority | Notes |
|----|-------------|----------|-------|
| BR-07 | System SHALL output MAVIR XML format | Must | ESS standard |
| BR-08 | System SHALL validate against MAVIR schema | Must | Pre-submission check |
| BR-09 | System SHALL assign schedule version numbers | Must | Amendment tracking |
| BR-10 | System SHALL track MAVIR acknowledgment status | Must | Confirmation |
| BR-11 | System SHALL support signed XML submission | Should | Digital signature |

### 3.3 Cross-Border Coordination

| ID | Requirement | Priority | Notes |
|----|-------------|----------|-------|
| BR-12 | System SHALL match import/export with border schedules | Must | Capacity validation |
| BR-13 | System SHALL generate counterpart schedules | Should | Mirror schedules |
| BR-14 | System SHALL track cross-border capacity usage | Must | Nomination limits |

### 3.4 Schedule Management

| ID | Requirement | Priority | Notes |
|----|-------------|----------|-------|
| BR-15 | System SHALL allow manual schedule adjustments | Must | Override |
| BR-16 | System SHALL track all schedule versions | Must | Audit trail |
| BR-17 | System SHALL alert on gate closure deadlines | Must | Notifications |
| BR-18 | System SHALL compare schedule vs actual (post-delivery) | Should | M01 integration |

---

## 4. Functional Requirements

### 4.1 Schedule Generation Engine

```
FR-01: Generate Schedule
├── Input:
│   ├── Confirmed trades from M02 (for date range)
│   ├── Production forecasts from M05 (PV, wind, BESS)
│   ├── Consumption forecasts from M05
│   └── Cross-border capacity allocations
├── Process:
│   ├── Aggregate trades by balance group
│   ├── Add forecasted production
│   ├── Subtract forecasted consumption
│   ├── Calculate net per 15-min interval
│   ├── Apply rounding rules (MAVIR specs)
│   └── Validate balance (supply = demand)
├── Output:
│   ├── Schedule record in database
│   ├── MAVIR XML file
│   └── Summary report
└── Trigger: Manual or automated (D-1 12:00)
```

### 4.2 MAVIR XML Format

```
FR-02: XML Generation
├── Header:
│   ├── Sender ID (EIC)
│   ├── Receiver ID (MAVIR)
│   ├── Message type (A08 - Schedule)
│   ├── Document version
│   └── Creation timestamp
├── Time Series:
│   ├── Balance area (EIC)
│   ├── In/Out area (EIC for cross-border)
│   ├── Business type (A01, A02, etc.)
│   ├── Product (electricity)
│   └── Periods (96 × 15-min values)
└── Validation: XSD schema check
```

### 4.3 Submission Workflow

```
FR-03: Schedule Submission
├── Generate schedule (FR-01)
├── Review and approve (UI)
├── Optional: manual adjustments
├── Generate final XML
├── Sign XML (digital signature if required)
├── Submit to MAVIR:
│   ├── Option A: MAVIR portal upload
│   ├── Option B: MAVIR API (if available)
│   └── Option C: Email (legacy)
├── Track submission status
├── Store acknowledgment
└── Alert on rejection
```

### 4.4 Version Management

```
FR-04: Schedule Versioning
├── Initial version: v1
├── Amendments:
│   ├── Create new version (v2, v3, ...)
│   ├── Reference previous version
│   ├── Highlight changes
│   └── Require approval
├── Version history:
│   ├── All versions stored
│   ├── Comparison view
│   └── Reason for change
└── MAVIR version numbering compliance
```

### 4.5 Deadline Management

```
FR-05: Gate Closure Alerts
├── Configure deadlines:
│   ├── DAM: D-1 14:00
│   ├── ID updates: H-1
│   └── Cross-border: per border
├── Alert schedule:
│   ├── T-2 hours: reminder
│   ├── T-30 min: warning
│   ├── T-5 min: urgent
│   └── T-0: deadline passed
├── Notification channels:
│   ├── In-app notification
│   ├── Email
│   └── Optional: SMS
└── Status: pending, submitted, confirmed
```

---

## 5. Schedule Components

### 5.1 Balance Group Structure

```
Balance Group (Mérlegkör)
├── Identification: EIC code
├── Responsible party: EIC
├── Members:
│   ├── Generators (POD list)
│   ├── Consumers (POD list)
│   └── Storage (POD list)
├── Cross-border:
│   ├── Import schedules
│   └── Export schedules
└── Internal transfers
```

### 5.2 Schedule Line Items

| Component | Source | Sign |
|-----------|--------|------|
| Purchased energy | M02 trades (buy) | + |
| Sold energy | M02 trades (sell) | - |
| Generation forecast | M05 | + |
| Consumption forecast | M05 | - |
| Storage charge | Asset schedule | - |
| Storage discharge | Asset schedule | + |
| Import | Cross-border buy | + |
| Export | Cross-border sell | - |

---

## 6. Non-Functional Requirements

### 6.1 Performance

| Metric | Target |
|--------|--------|
| Schedule generation | < 30 seconds (full day) |
| XML generation | < 5 seconds |
| Version comparison | < 2 seconds |

### 6.2 Reliability

| Metric | Target |
|--------|--------|
| Submission success rate | 99.9% |
| Deadline compliance | 100% (must) |
| Data accuracy | 100% (from source) |

### 6.3 Compliance

- MAVIR ESS specification adherence
- Digital signature support (qualified electronic signature)
- Audit trail for regulatory inspection

---

## 7. Integration Points

### 7.1 Inbound

| Source | Protocol | Data | Frequency |
|--------|----------|------|-----------|
| M02 Trading | Internal API | Positions | On-demand |
| M05 Forecasting | Internal API | Forecasts | Daily + updates |
| M07 Asset Control | Internal API | BESS schedules | On-demand |

### 7.2 Outbound

| Target | Protocol | Data | Frequency |
|--------|----------|------|-----------|
| MAVIR | Portal/API | XML schedules | Per deadline |
| SEPS (SK) | Email/Portal | Cross-border | Per deadline |
| M10 Reporting | Internal API | Schedule data | On-demand |
| M01 Metering Data | Internal API | Scheduled values | For comparison |

---

## 8. Data Model (Summary)

```
Schedule
├── id: UUID
├── entity_id: FK → Entity
├── balance_group_id: FK → BalanceGroup
├── schedule_type: Enum (dam, intraday, physical, afrr)
├── delivery_date: Date
├── version: Integer
├── status: Enum (draft, approved, submitted, confirmed, rejected)
├── created_by: FK → User
├── approved_by: FK → User
├── submitted_at: DateTime
├── mavir_reference: String
├── mavir_status: Enum
├── xml_content: Text (stored XML)
├── notes: Text
└── created_at, updated_at

SchedulePeriod
├── id: UUID
├── schedule_id: FK → Schedule
├── period_start: DateTime
├── period_end: DateTime
├── value_mw: Decimal
├── component_type: Enum (trade, generation, consumption, storage, import, export)
├── source_id: UUID (trade_id, forecast_id, etc.)
└── is_manual_override: Boolean

BalanceGroup
├── id: UUID
├── eic_code: String
├── name: String
├── entity_id: FK → Entity
├── responsible_party_eic: String
├── status: Enum (active, inactive)
└── pods: [POD] (many-to-many)
```

---

## 9. User Stories

### 9.1 Scheduler Stories

| ID | Story | Acceptance Criteria |
|----|-------|---------------------|
| US-01 | As a scheduler, I want to generate tomorrow's schedule automatically | One-click generation from trades + forecasts |
| US-02 | As a scheduler, I want to review and adjust schedule before submission | Editable grid with validation |
| US-03 | As a scheduler, I want to be notified before gate closure | Configurable alerts |
| US-04 | As a scheduler, I want to submit schedule to MAVIR | XML generation + upload |
| US-05 | As a scheduler, I want to track MAVIR acknowledgment | Status updates |

### 9.2 Analyst Stories

| ID | Story | Acceptance Criteria |
|----|-------|---------------------|
| US-06 | As an analyst, I want to compare schedule vs actual | Deviation report |
| US-07 | As an analyst, I want to see schedule version history | Version comparison |

---

## 10. MAVIR Specifications

### 10.1 Message Types (A08)

| Code | Description |
|------|-------------|
| A01 | Production schedule |
| A04 | Consumption schedule |
| A02 | Exchange schedule (cross-border) |
| A03 | Aggregated schedule |

### 10.2 Time Series Resolution

- Period: 15 minutes (PT15M)
- Values: MW (power, not energy)
- Rounding: 0.1 MW precision

### 10.3 Validation Rules

| Rule | Description |
|------|-------------|
| Balance check | Sum of in = Sum of out |
| Period count | 96 periods per day (or 92/100 for DST) |
| Value range | Within registered capacity |
| EIC validity | Valid and registered EICs |

---

## 11. Assumptions & Constraints

### Assumptions
1. MAVIR portal remains the primary submission channel
2. Digital signatures use qualified certificates
3. All balance groups are registered with MAVIR
4. Cross-border schedules follow JAO timelines

### Constraints
1. Gate closure times are fixed by regulation
2. Schedule format is defined by MAVIR ESS specification
3. Version numbering must follow MAVIR rules

---

## 12. Open Questions

1. [ ] Is there MAVIR API access, or only portal?
2. [ ] What digital signature solution is used currently?
3. [ ] How are cross-border schedules submitted today?
4. [ ] What is the process for schedule rejection handling?
5. [ ] Are there any special handling rules for DST transitions?
6. [ ] What balance groups are currently operated?


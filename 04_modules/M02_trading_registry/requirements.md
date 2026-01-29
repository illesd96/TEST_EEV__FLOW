# M02 Trade Register - Requirements Specification

> **Module ID**: M02  
> **Name**: Trade Register (alt: Trading Registry)  
> **Priority**: P1 (Critical)  
> **Phase**: 1  
> **Status**: 📋 Requirements  
> **Updated**: December 29, 2025

---

## 1. Overview

### 1.1 Purpose
The Trade Register is the core ETRM (Energy Trading & Risk Management) module. It manages all trades, positions, and exposures across multiple entities, countries, and markets. This is the central source of truth for trading activity.

> **Note**: Industry terminology uses "Trade Register" (tréd registr). The folder name `M02_trading_registry` may be renamed in future.

### 1.2 Scope
- Deal entry and management (OTC and exchange)
- Position calculation (physical and financial)
- Multi-entity support (CYEB HU, SK, RO; HBP)
- Multi-commodity (electricity, gas, capacity)
- Cross-border capacity booking
- Counterparty management
- Trade lifecycle management

### 1.3 Success Criteria
- [ ] All current Excel-based trades migrated
- [ ] Real-time position visibility
- [ ] < 5 minutes to enter and validate a trade
- [ ] Support for 1000+ trades/year initially

---

## 2. Stakeholders

| Stakeholder | Interest | Involvement |
|------------|----------|-------------|
| Traders | Deal entry, position view | Primary user |
| Risk Manager | Exposure monitoring | Consumer |
| Finance | P&L, settlement | Consumer |
| Schedulers | Physical delivery info | Consumer |
| Management | Portfolio overview | Consumer |

---

## 3. Business Requirements

### 3.1 Deal Management

| ID | Requirement | Priority | Notes |
|----|-------------|----------|-------|
| BR-01 | System SHALL support OTC bilateral trades | Must | Main trade type |
| BR-02 | System SHALL support HUPX exchange trades | Must | DAM, ID15 |
| BR-03 | System SHALL support cross-border capacity trades | Must | SK, RO borders |
| BR-04 | System SHALL support internal trades between entities | Should | Intercompany |
| BR-05 | System SHALL track trade status (draft, confirmed, settled) | Must | Lifecycle |
| BR-06 | System SHALL support trade amendments | Must | With audit trail |
| BR-07 | System SHALL support trade cancellation | Must | With reason |

### 3.2 Trade Attributes

| ID | Requirement | Priority | Notes |
|----|-------------|----------|-------|
| BR-08 | System SHALL capture delivery period (start/end) | Must | Hourly or block |
| BR-09 | System SHALL capture volume (MW or MWh) | Must | Per period |
| BR-10 | System SHALL capture price (EUR/MWh or HUF/MWh) | Must | Fixed or indexed |
| BR-11 | System SHALL capture counterparty | Must | From registry |
| BR-12 | System SHALL capture trading entity | Must | CYEB HU/SK/RO, HBP |
| BR-13 | System SHALL capture market/product type | Must | DAM, ID, bilateral |
| BR-14 | System SHALL capture direction (buy/sell) | Must | - |
| BR-15 | System SHALL capture associated PODs | Should | For physical trades |

### 3.3 Position Management

| ID | Requirement | Priority | Notes |
|----|-------------|----------|-------|
| BR-16 | System SHALL calculate net position per entity/period | Must | MW per hour |
| BR-17 | System SHALL separate physical vs financial positions | Must | Different treatment |
| BR-18 | System SHALL show real-time position updates | Must | After trade entry |
| BR-19 | System SHALL compare position vs consumption forecast | Should | Gap analysis |
| BR-20 | System SHALL track open positions vs hedged | Should | Risk view |

### 3.4 Multi-Entity Support

| ID | Requirement | Priority | Notes |
|----|-------------|----------|-------|
| BR-21 | System SHALL support multiple trading entities | Must | Min 4 initially |
| BR-22 | System SHALL support multiple countries | Must | HU, SK, RO |
| BR-23 | System SHALL support multiple currencies | Must | EUR, HUF |
| BR-24 | System SHALL consolidate positions across entities | Should | Group view |
| BR-25 | System SHALL enforce entity-level trading limits | Should | Risk control |

### 3.5 Cross-Border

| ID | Requirement | Priority | Notes |
|----|-------------|----------|-------|
| BR-26 | System SHALL track cross-border capacity allocations | Must | Explicit/implicit |
| BR-27 | System SHALL link capacity to physical trades | Must | Nomination support |
| BR-28 | System SHALL support capacity resale | Should | If market allows |

---

## 4. Functional Requirements

### 4.1 Trade Entry

```
FR-01: Trade Entry Workflow
├── Select trade type (OTC, Exchange, Internal)
├── Select entity (CYEB HU/SK/RO, HBP)
├── Select counterparty (from registry)
├── Enter delivery period
│   ├── Block trade (e.g., Base, Peak)
│   └── Hourly trade (per-hour MW)
├── Enter volume and price
├── Attach documents (optional)
├── Validate trade
│   ├── Check delivery period validity
│   ├── Check position limits
│   ├── Check counterparty credit
│   └── Check data completeness
├── Save as draft or submit
└── Generate trade confirmation (PDF)
```

### 4.2 Position Calculation

```
FR-02: Position Calculation Engine
├── Input: All confirmed trades for entity/date range
├── Process:
│   ├── Aggregate buy volumes per hour
│   ├── Aggregate sell volumes per hour
│   ├── Calculate net (buy - sell)
│   ├── Convert blocks to hourly (standard profiles)
│   └── Handle cross-border (import/export)
├── Output:
│   ├── Net position per hour (MW)
│   ├── Total exposure (MWh)
│   └── P&L at current prices
└── Store: Position snapshot table
```

### 4.3 Counterparty Management

```
FR-03: Counterparty Registry
├── Company information (name, address, VAT)
├── Contact persons
├── Banking details
├── Credit limit
├── EIC code (for nominations)
├── Trading relationship status
└── Historical trades
```

### 4.4 Trade Lifecycle

```
FR-04: Trade Status Machine
├── DRAFT → User creates trade
├── PENDING_APPROVAL → Submitted for approval (if limit exceeded)
├── CONFIRMED → Trade is active
├── AMENDED → Trade modified (creates new version)
├── SETTLED → Delivery complete, invoiced
├── CANCELLED → Trade void (with reason)
└── Transitions: logged with user, timestamp, reason
```

### 4.5 Block Trade Handling

```
FR-05: Standard Products
├── Baseload: Hours 1-24 (all days)
├── Peakload: Hours 8-20 (weekdays)
├── Off-peak: Hours 1-8, 20-24 (weekdays) + weekends
├── Custom blocks: User-defined hour ranges
└── Conversion: Block × hours = hourly positions
```

---

## 5. Non-Functional Requirements

### 5.1 Performance

| Metric | Target |
|--------|--------|
| Trade entry to position update | < 5 seconds |
| Position query (1 month) | < 2 seconds |
| Trade search (1000 results) | < 3 seconds |
| Concurrent users | 10+ |

### 5.2 Availability

| Metric | Target |
|--------|--------|
| Uptime | 99.5% (trading hours: 99.9%) |
| Planned maintenance | Weekends only |

### 5.3 Auditability

- Full audit trail for all trade changes
- Trade version history
- User action logging
- Regulatory reporting capability

---

## 6. Integration Points

### 6.1 Inbound

| Source | Protocol | Data | Frequency |
|--------|----------|------|-----------|
| M01 Metering Data | Internal API | Actuals for settlement | Daily |
| M04 Market Data | Internal API | Prices for P&L | Real-time |
| HUPX | API (future M08) | Exchange trades | Real-time |

### 6.2 Outbound

| Target | Protocol | Data | Frequency |
|--------|----------|------|-----------|
| M03 Scheduling | Internal API | Physical positions | On-demand |
| M10 Reporting | Internal API | Trades, P&L | On-demand |
| Finance (SAP/etc) | Export/API | Settlement data | Daily |

---

## 7. Data Model (Summary)

### Core Entities

```
Trade
├── id: UUID
├── trade_number: String (unique, sequential)
├── entity_id: FK → Entity
├── counterparty_id: FK → Counterparty
├── trade_type: Enum (otc_bilateral, hupx_dam, hupx_id, internal, capacity)
├── direction: Enum (buy, sell)
├── commodity: Enum (electricity, gas, capacity)
├── delivery_start: DateTime
├── delivery_end: DateTime
├── volume_mw: Decimal (for block) OR null
├── price: Decimal
├── currency: Enum (EUR, HUF)
├── price_type: Enum (fixed, indexed)
├── status: Enum (draft, confirmed, settled, cancelled)
├── version: Integer
├── parent_trade_id: FK → Trade (for amendments)
├── notes: Text
├── created_by: FK → User
├── created_at, updated_at
└── attachments: [TradeAttachment]

TradeHourlyVolume
├── id: UUID
├── trade_id: FK → Trade
├── hour: DateTime
├── volume_mw: Decimal
└── Override for hourly-shaped trades

Position
├── id: UUID
├── entity_id: FK → Entity
├── hour: DateTime
├── buy_volume_mw: Decimal
├── sell_volume_mw: Decimal
├── net_volume_mw: Decimal
├── calculated_at: DateTime
└── trade_ids: [UUID] (contributing trades)

Counterparty
├── id: UUID
├── name: String
├── short_name: String
├── eic_code: String
├── vat_number: String
├── address: JSON
├── credit_limit: Decimal
├── currency: Enum
├── status: Enum (active, suspended, closed)
└── contacts: [Contact]
```

---

## 8. User Stories

### 8.1 Trader Stories

| ID | Story | Acceptance Criteria |
|----|-------|---------------------|
| US-01 | As a trader, I want to enter a new bilateral trade so I can record my deals | Form with validation, confirmation |
| US-02 | As a trader, I want to see my current position so I know my exposure | Real-time position dashboard |
| US-03 | As a trader, I want to import HUPX trades so I don't enter them manually | Auto-import from HUPX reports |
| US-04 | As a trader, I want to amend a trade so I can correct errors | Amendment with version history |
| US-05 | As a trader, I want to see P&L on my trades so I know profitability | MTM calculation with current prices |

### 8.2 Risk Manager Stories

| ID | Story | Acceptance Criteria |
|----|-------|---------------------|
| US-06 | As risk manager, I want to see exposure by counterparty | Aggregated exposure report |
| US-07 | As risk manager, I want to set trading limits by entity | Configurable limits, warnings |
| US-08 | As risk manager, I want to approve large trades | Approval workflow for limit breaches |

### 8.3 Finance Stories

| ID | Story | Acceptance Criteria |
|----|-------|---------------------|
| US-09 | As finance, I want to see trades for settlement | Filtered by delivery period, status |
| US-10 | As finance, I want to generate invoices from trades | Invoice generation or export |

---

## 9. Business Rules

### 9.1 Validation Rules

| Rule | Description |
|------|-------------|
| VR-01 | Delivery period must be in the future (for new trades) |
| VR-02 | Volume must be positive |
| VR-03 | Price must be within reasonable range (±50% from market) |
| VR-04 | Counterparty must be active |
| VR-05 | Entity must have trading rights for commodity |
| VR-06 | Cross-border trades require capacity allocation |

### 9.2 Position Limits

| Limit Type | Scope | Action |
|------------|-------|--------|
| Entity daily net | Per entity, per day | Warning at 80%, block at 100% |
| Counterparty exposure | Per counterparty | Warning at credit limit |
| Open position | Per entity | Configurable by management |

---

## 10. Current State (Excel)

Based on kick-off discussion, current process:
- Trades tracked in Excel with VBA scripts
- Position calculations done manually
- No real-time position view
- Limited audit trail
- No integration with scheduling

**Migration**: Historical trades should be importable via bulk import.

---

## 11. Assumptions & Constraints

### Assumptions
1. All trades will be in 15-min or hourly granularity
2. Main currencies are EUR and HUF
3. Existing counterparty master data is available
4. Trading limits will be defined during implementation

### Constraints
1. Must support existing Excel trade format for migration
2. Must integrate with existing accounting system (export)
3. Exchange trades (HUPX) are confirmed externally

---

## 12. Open Questions

1. [ ] What is the current Excel trade format?
2. [ ] How many counterparties are actively traded with?
3. [ ] What are the current trading limits (if any)?
4. [ ] What is the approval workflow for large trades?
5. [ ] Is there integration with SAP or other ERP?
6. [ ] How are cross-border capacity allocations currently tracked?


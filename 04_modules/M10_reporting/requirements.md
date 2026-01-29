# M10 Reporting - Requirements Specification

**Module ID**: M10  
**Priority**: P2  
**Phase**: 2  
**Status**: 📋 Requirements

---

## 1. Overview

### 1.1 Purpose
Provide comprehensive reporting capabilities for trading P&L, risk monitoring, operational performance, and regulatory compliance. Consolidate data from all modules into actionable insights.

### 1.2 Scope
- Daily/weekly/monthly P&L reports
- Position and exposure reports
- Cashflow projections
- VAR and risk metrics
- Operational KPIs
- Regulatory reports
- Executive dashboards

### 1.3 Success Criteria
- [ ] Daily P&L available by 09:00 (D+1)
- [ ] Automated report generation and distribution
- [ ] Excel export for all reports
- [ ] Configurable report templates

---

## 2. Report Categories

### 2.1 Financial Reports

| Report | Frequency | Audience |
|--------|-----------|----------|
| Daily P&L | Daily | Trading, Management |
| Weekly P&L Summary | Weekly | Management |
| Monthly P&L | Monthly | Finance, Management |
| MTM Valuation | Daily | Trading, Risk |
| Cashflow Projection | Weekly | Finance |

### 2.2 Risk Reports

| Report | Frequency | Audience |
|--------|-----------|----------|
| Position Summary | Real-time | Trading |
| Exposure by Counterparty | Daily | Risk, Management |
| VAR Report | Daily | Risk |
| Limit Utilization | Real-time | Trading, Risk |

### 2.3 Operational Reports

| Report | Frequency | Audience |
|--------|-----------|----------|
| Schedule vs Actual | Daily | Operations |
| Forecast Accuracy | Daily | Trading, Operations |
| Asset Performance | Daily | Operations |
| Balancing Settlement | Monthly | Finance |

### 2.4 Regulatory Reports

| Report | Frequency | Audience |
|--------|-----------|----------|
| REMIT Transaction Report | Per trade | Compliance |
| Balance Group Statement | Monthly | MAVIR |
| AFK Settlement | Monthly | Members, Regulator |

---

## 3. Business Requirements

### 3.1 P&L Reporting

| ID | Requirement | Priority | Notes |
|----|-------------|----------|-------|
| BR-01 | System SHALL calculate realized P&L | Must | Settled trades |
| BR-02 | System SHALL calculate unrealized P&L (MTM) | Must | Open positions |
| BR-03 | System SHALL break down P&L by entity | Must | Multi-entity |
| BR-04 | System SHALL break down P&L by commodity | Should | Product view |
| BR-05 | System SHALL compare actual vs budget | Should | Variance analysis |

### 3.2 Risk Reporting

| ID | Requirement | Priority | Notes |
|----|-------------|----------|-------|
| BR-06 | System SHALL calculate position summary | Must | By entity/product |
| BR-07 | System SHALL calculate exposure by counterparty | Must | Credit risk |
| BR-08 | System SHALL track limit utilization | Must | Trading limits |
| BR-09 | System SHALL calculate VAR (optional) | Could | Advanced risk |

### 3.3 Operational Reporting

| ID | Requirement | Priority | Notes |
|----|-------------|----------|-------|
| BR-10 | System SHALL compare schedule vs actual | Must | Deviation |
| BR-11 | System SHALL report forecast accuracy | Must | KPI tracking |
| BR-12 | System SHALL report asset availability | Should | M07 integration |
| BR-13 | System SHALL report balancing performance | Must | M09 integration |

### 3.4 Report Distribution

| ID | Requirement | Priority | Notes |
|----|-------------|----------|-------|
| BR-14 | System SHALL schedule automated reports | Must | Daily/weekly |
| BR-15 | System SHALL email reports to recipients | Must | PDF/Excel |
| BR-16 | System SHALL provide on-demand generation | Must | Ad-hoc |
| BR-17 | System SHALL support drill-down analysis | Should | Interactive |

---

## 4. Functional Requirements

### 4.1 Daily P&L Report

```
FR-01: Daily P&L Generation
├── Schedule: Daily at 08:00 (for D-1)
├── Data Sources:
│   ├── Trades from M02
│   ├── Market prices from M04
│   ├── Actuals from M01
│   └── Settlement data
├── Calculations:
│   ├── Realized P&L = Σ(trades × settlement price - cost)
│   ├── Unrealized P&L = Σ(positions × (MTM - entry))
│   ├── Total P&L = Realized + Unrealized
│   └── By entity, product, counterparty
├── Output:
│   ├── Summary table
│   ├── Trend chart (last 30 days)
│   ├── Breakdown by dimension
│   └── Commentary section (manual)
└── Distribution: Email to trading@, management@
```

### 4.2 Position Report

```
FR-02: Position Dashboard
├── Update: Real-time (from M02)
├── Content:
│   ├── Current position (MW by hour)
│   ├── Position chart (delivery period)
│   ├── Breakdown by entity
│   ├── Comparison to limits
│   └── Open trades contributing
├── Filters:
│   ├── Entity
│   ├── Date range
│   ├── Product type
│   └── Counterparty
└── Export: Excel, PDF
```

### 4.3 Report Builder

```
FR-03: Custom Report Configuration
├── Define:
│   ├── Report name
│   ├── Data sources (modules)
│   ├── Dimensions (entity, date, product)
│   ├── Measures (volume, value, P&L)
│   └── Filters
├── Format:
│   ├── Table layout
│   ├── Chart types
│   ├── Grouping/subtotals
│   └── Styling
├── Schedule:
│   ├── Frequency
│   ├── Time
│   ├── Recipients
│   └── Format (PDF, Excel)
└── Save: As template for reuse
```

---

## 5. Integration Points

### 5.1 Inbound

| Source | Data | Frequency |
|--------|------|-----------|
| M01 Metering Data | Actuals | Daily |
| M02 Trading | Trades, positions | Real-time |
| M03 Scheduling | Scheduled values | Daily |
| M04 Market Data | Prices for MTM | Daily |
| M05 Forecasting | Accuracy metrics | Daily |
| M07 Asset Control | Performance data | Daily |
| M09 Balancing | Settlement data | Monthly |

### 5.2 Outbound

| Target | Data | Frequency |
|--------|------|-----------|
| Email | Report PDFs/Excel | Per schedule |
| Dashboard | Visualizations | Real-time |
| Finance System | Settlement data | Monthly |

---

## 6. Data Model (Summary)

```
ReportTemplate
├── id: UUID
├── name: String
├── category: Enum (financial, risk, operational, regulatory)
├── query_definition: JSON
├── layout_definition: JSON
├── schedule: JSON (cron expression, recipients)
├── status: Enum (active, draft, archived)
└── created_by, updated_at

ReportExecution
├── id: UUID
├── template_id: FK → ReportTemplate
├── executed_at: DateTime
├── parameters: JSON (date range, filters)
├── status: Enum (success, failed)
├── output_path: String
├── recipients: [String]
└── error_message: String

DailyPnL (materialized)
├── date: Date
├── entity_id: FK → Entity
├── commodity: Enum
├── realized_pnl: Decimal
├── unrealized_pnl: Decimal
├── total_pnl: Decimal
├── currency: Enum
└── calculated_at: DateTime
```

---

## 7. Standard Reports Checklist

| Report | Status | Template |
|--------|--------|----------|
| Daily P&L | ⏳ TBD | REP-001 |
| Position Summary | ⏳ TBD | REP-002 |
| Schedule vs Actual | ⏳ TBD | REP-003 |
| Forecast Accuracy | ⏳ TBD | REP-004 |
| Counterparty Exposure | ⏳ TBD | REP-005 |
| Monthly Settlement | ⏳ TBD | REP-006 |
| Balancing Performance | ⏳ TBD | REP-007 |

---

## 8. Open Questions

1. [ ] What reports are currently generated in Excel?
2. [ ] Who are the report recipients and their needs?
3. [ ] What is the current budget/forecast process?
4. [ ] Are there existing regulatory report templates?
5. [ ] What BI tool (if any) is preferred for dashboards?


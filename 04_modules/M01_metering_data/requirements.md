# M01 Metering Data - Requirements Specification

> **Module ID**: M01  
> **Name**: Metering Data (renamed from "Measurements" per Dec 29, 2025 meeting)  
> **Priority**: P1 (Critical)  
> **Phase**: 1  
> **Status**: 📋 Requirements  
> **Updated**: December 29, 2025

---

## 1. Overview

### 1.1 Purpose
Collect, validate, and store meter readings from all PODs (Points of Delivery) managed by EEV and partner entities. This module serves as the foundational data layer for trading, scheduling, settlement, and reporting.

### 1.1.1 Key Updates (Dec 29, 2025)
- **POD count**: ~200+ PODs from January 2025, dynamic (changes monthly)
- **Historical data**: Only available from customer sign-up date
- **Multi-company**: Must support 2-3+ companies per client

### 1.2 Scope
- Meter data collection from FT (MAVIR measurement center)
- Data validation and quality control
- 15-minute resolution storage
- Historical data management
- Multi-entity support (HU/SK/RO operations)

### 1.3 Success Criteria
- [ ] Automated daily import from FT by 08:00
- [ ] < 0.1% data quality issues requiring manual intervention
- [ ] 99.9% system availability
- [ ] Support for 500+ PODs initially, scalable to 2000+

---

## 2. Stakeholders

| Stakeholder | Interest | Involvement |
|------------|----------|-------------|
| Traders | Position accuracy | Consumer |
| Schedulers | Schedule vs actual | Consumer |
| Finance | Settlement accuracy | Consumer |
| Operations | Data quality | Consumer + Input |
| IT | System integration | Builder |

---

## 3. Business Requirements

### 3.1 Data Collection

| ID | Requirement | Priority | Notes |
|----|-------------|----------|-------|
| BR-01 | System SHALL collect meter data from FT API | Must | Primary source |
| BR-02 | System SHALL support manual data entry for missing values | Must | Fallback |
| BR-03 | System SHALL support bulk import via Excel/CSV | Should | Migration, corrections |
| BR-04 | System SHALL collect data from Solarity controllers | Should | PV sites |
| BR-05 | System SHALL support real-time data from ESI549 | Could | BESS sites |

### 3.2 Data Types

| ID | Requirement | Priority | Notes |
|----|-------------|----------|-------|
| BR-06 | System SHALL store consumption (import) data | Must | MWh, 15-min |
| BR-07 | System SHALL store production (export) data | Must | MWh, 15-min |
| BR-08 | System SHALL store reactive energy data | Should | MVArh |
| BR-09 | System SHALL track meter status codes | Must | FT status |
| BR-10 | System SHALL store temperature data | Could | Weather correlation |

### 3.3 Validation

| ID | Requirement | Priority | Notes |
|----|-------------|----------|-------|
| BR-11 | System SHALL validate data completeness (96 QH/day) | Must | Gap detection |
| BR-12 | System SHALL detect outliers vs historical patterns | Must | ±3σ default |
| BR-13 | System SHALL flag estimated vs measured values | Must | Audit trail |
| BR-14 | System SHALL check sum consistency (QH vs H) | Should | Cross-validation |
| BR-15 | System SHALL alert on missing data within 2 hours | Must | Operations |

### 3.4 Data Management

| ID | Requirement | Priority | Notes |
|----|-------------|----------|-------|
| BR-16 | System SHALL retain raw data for 7 years | Must | Regulatory |
| BR-17 | System SHALL support data corrections with audit trail | Must | Versioning |
| BR-18 | System SHALL aggregate to hourly/daily/monthly | Must | Reporting |
| BR-19 | System SHALL export data in MAVIR/HUPX formats | Must | Compliance |

---

## 4. Functional Requirements

### 4.1 FT Integration

```
FR-01: FT Data Import
├── Connect to FT API (credentials from settings)
├── Query meter readings for date range
├── Parse response into standard format
├── Validate data structure
├── Store in measurements table
├── Log import status and errors
└── Retry failed imports (max 3 attempts)
```

**Trigger**: Daily at 07:00 (previous day data)  
**Fallback**: Manual trigger from UI

### 4.2 POD Management

```
FR-02: POD Registry
├── Create/Update/Delete POD records
├── Associate POD with entity (company, country)
├── Associate POD with balance group
├── Associate POD with physical asset (PV, BESS, consumer)
├── Store meter serial numbers
├── Store connection point details
└── Track POD status (active/inactive/pending)
```

### 4.3 Data Validation Engine

```
FR-03: Validation Rules
├── Completeness check (96 values per day per POD)
├── Range check (min/max per POD type)
├── Pattern check (ML-based anomaly detection)
├── Consistency check (sum of parts = whole)
├── Sign check (import/export logic)
└── Status code interpretation
```

**Output**: Validation status per reading (OK, WARNING, ERROR)

### 4.4 Gap Filling

```
FR-04: Estimation Engine
├── Identify gaps in data
├── Apply estimation method:
│   ├── Linear interpolation (short gaps)
│   ├── Profile-based (longer gaps)
│   └── Weather-adjusted (PV sites)
├── Mark as estimated (is_estimated = true)
└── Allow manual override
```

### 4.5 Data Export

```
FR-05: Export Capabilities
├── CSV export with configurable columns
├── Excel export with pivot tables
├── MAVIR XML format
├── API endpoint for M02, M03, M05
└── Real-time WebSocket feed (optional)
```

---

## 5. Non-Functional Requirements

### 5.1 Performance

| Metric | Target | Notes |
|--------|--------|-------|
| Daily import time | < 5 minutes | For 500 PODs |
| Query response | < 2 seconds | For 1 month, 1 POD |
| Bulk query | < 30 seconds | For 1 year, 100 PODs |
| Storage growth | ~50 MB/month | For 500 PODs |

### 5.2 Availability

| Metric | Target |
|--------|--------|
| Uptime | 99.9% |
| Recovery Time Objective | 1 hour |
| Recovery Point Objective | 15 minutes |

### 5.3 Security

- All FT credentials encrypted at rest
- Role-based access control
- Audit log for all data modifications
- Data retention policy enforcement

---

## 6. Integration Points

### 6.1 Inbound

| Source | Protocol | Data | Frequency |
|--------|----------|------|-----------|
| FT | REST API | Meter readings | Daily |
| Solarity | Modbus TCP | PV/BESS data | 5-min |
| ESI549 | Modbus RTU | BESS data | 1-min |
| Excel | File upload | Corrections | Ad-hoc |

### 6.2 Outbound

| Target | Protocol | Data | Frequency |
|--------|----------|------|-----------|
| M02 Trading | Internal API | Actuals | On-demand |
| M03 Scheduling | Internal API | Actuals | Daily |
| M05 Forecasting | Internal API | Historical | On-demand |
| M10 Reporting | Internal API | Aggregates | On-demand |

---

## 7. Data Model (Summary)

### Core Entities

```
POD (Point of Delivery)
├── id: UUID
├── code: String (EIC code)
├── name: String
├── entity_id: FK → Entity
├── balance_group_id: FK → BalanceGroup
├── asset_id: FK → Asset (nullable)
├── meter_serial: String
├── connection_voltage: Integer (kV)
├── max_capacity: Decimal (MW)
├── status: Enum (active, inactive, pending)
└── timestamps

MeterReading
├── id: UUID
├── pod_id: FK → POD
├── timestamp: DateTime (UTC)
├── value: Decimal
├── unit: Enum (kWh, kVArh)
├── direction: Enum (import, export)
├── source: Enum (ft, manual, estimated, device)
├── is_estimated: Boolean
├── quality_flag: Enum (ok, warning, error)
├── raw_status: String
├── version: Integer
└── created_at, updated_at
```

---

## 8. User Stories

### 8.1 Operator Stories

| ID | Story | Acceptance Criteria |
|----|-------|---------------------|
| US-01 | As an operator, I want to see today's import status so I know if data is complete | Dashboard shows % complete per entity |
| US-02 | As an operator, I want to be alerted about missing data so I can investigate | Email/notification within 2 hours of gap |
| US-03 | As an operator, I want to manually enter missing values so data is complete | Form with validation, audit trail |
| US-04 | As an operator, I want to approve estimated values so they're marked verified | Approval workflow with reason |

### 8.2 Analyst Stories

| ID | Story | Acceptance Criteria |
|----|-------|---------------------|
| US-05 | As an analyst, I want to export historical data for analysis | Export to Excel, configurable date range |
| US-06 | As an analyst, I want to compare actual vs scheduled | Side-by-side view with variance |
| US-07 | As an analyst, I want to see data quality metrics | QC dashboard with trends |

---

## 9. Assumptions & Constraints

### Assumptions
1. FT API will remain stable and available
2. All PODs have valid EIC codes
3. Data is primarily 15-minute resolution
4. Time zone is CET/CEST (Hungarian market time)

### Constraints
1. FT may have delayed data (up to D+2 for some readings)
2. Some PODs may not be in FT (manual sources required)
3. Historical data migration may have gaps

---

## 10. Risks

| Risk | Probability | Impact | Mitigation |
|------|-------------|--------|------------|
| FT API changes | Medium | High | Abstract integration, version detection |
| Data quality issues | High | Medium | Robust validation, alerting |
| Scale beyond expectations | Low | Medium | Cloud-native architecture |
| Network failures | Medium | Medium | Retry logic, queue-based processing |

---

## 11. Open Questions

1. [ ] What is the exact FT API specification? (Need credentials)
2. [ ] How many PODs are currently tracked in Excel?
3. [ ] What are the current data quality SLAs?
4. [ ] Are there any PODs not in FT that need alternative sources?
5. [ ] What is the historical data migration scope?


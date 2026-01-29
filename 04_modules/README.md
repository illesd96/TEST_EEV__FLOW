# System Modules

This folder contains specifications for each module of the EEV ETRM system.

> **Updated**: December 29, 2025 (Based on Dec 29 meeting with Kornél)

---

## Module Overview

```
Module Dependency Graph (Updated Dec 29, 2025):
═══════════════════════════════════════════════════════════════════════════════

                           ┌────────────────────────┐
                           │   M01 Metering Data    │
                           │   (was: Measurements)  │
                           └───────────┬────────────┘
                                       │
            ┌──────────────────────────┼──────────────────────────┐
            │                          │                          │
            ▼                          ▼                          ▼
    ┌───────────────┐         ┌───────────────┐         ┌───────────────┐
    │M04 Market Data│         │M02 Trade      │         │M05 Forecasting│
    │               │         │   Register    │         │               │
    └───────┬───────┘         └───────┬───────┘         └───────┬───────┘
            │                         │                         │
            └────────────┬────────────┘                         │
                         │                                      │
                         ▼                                      │
              ┌─────────────────────┐                           │
              │M12 Portfolio        │◄──────────────────────────┘
              │   Optimization (NEW)│
              └──────────┬──────────┘
                         │
     ┌───────────┬───────┴───────┬───────────┬───────────┐
     │           │               │           │           │
     ▼           ▼               ▼           ▼           ▼
┌─────────┐ ┌─────────┐   ┌───────────┐ ┌─────────┐ ┌─────────┐
│M06 AFK  │ │M07 Asset│   │M11 DAM    │ │M08 Intra│ │M03 Sched│
│Mgmt     │ │Control  │   │Trading NEW│ │ -day    │ │ -uling  │
└─────────┘ └────┬────┘   └───────────┘ └─────────┘ └────┬────┘
                 │                                       │
                 │                                       ▼
                 │                               ┌───────────────┐
                 │                               │M10 Reporting  │
                 │                               └───────────────┘
                 │
                 └───────────────┐
                                 ▼
                         ┌───────────────┐
                         │M09 Balancing  │
                         │  (aFRR/mFRR)  │
                         └───────────────┘

═══════════════════════════════════════════════════════════════════════════════
```

---

## Module List

| ID | Module | Description | Priority | Phase | Status |
|----|--------|-------------|----------|-------|--------|
| M01 | Metering Data | Meter data from FT, Solarity | P1 | 1 | 📋 Req |
| M02 | Trade Register | ETRM core - trades & positions | P1 | 1 | 📋 Req |
| M03 | Scheduling | MAVIR schedule generation | P1 | 1 | 📋 Req |
| M04 | Market Data | HUPX, Montel, forward curves | P2 | 1 | 📋 Req |
| M05 | Forecasting | Consumption & generation prediction | P2 | 2 | 📋 Req |
| M06 | AFK Management | Active User Community portfolio | P2 | 2 | 📋 Req |
| M07 | Asset Control | BESS & PV control (replaces Solarity) | P3 | 3 | 📋 Req |
| M08 | Intraday Trading | HUPX ID15 API trading | P3 | 3 | 📋 Req |
| M09 | Balancing Aggregator | aFRR/mFRR via MAVIR | P4 | 4 | 📋 Req |
| M10 | Reporting | P&L, cashflow, KPIs | P2 | 2 | 📋 Req |
| **M11** | **DAM Trading** | **HUPX Day-Ahead trading** | **P2** | **2** | 📋 Req |
| **M12** | **Portfolio Optimization** | **Central optimization engine** | **P2** | **2** | 📋 Req |
| **M13** | **Quoting** | **Consumer pricing (⚠️ NOT shared)** | **v3.0** | **Future** | 📋 Req |

---

## Future Modules (v3.0+)

These modules were discussed but are NOT in initial scope:

| ID | Module | Description | Notes |
|----|--------|-------------|-------|
| **M13** | **Quoting** | Consumer pricing/costing | ⚠️ **NOT shared** with other clients - competitive advantage |
| - | Gas Trading | Natural gas trading | Similar structure, daily resolution |
| - | Cross-Commodity | Gas + electricity optimization | Requires both commodities |
| - | Border Capacity | Cross-border capacity trading | When direct JAO access achieved |

---

## Folder Structure

```
04_modules/
├── M01_metering_data/             # ✅ Renamed from M01_measurements
│   └── requirements.md            ✅ Created
├── M02_trading_registry/          # Alt name: Trade Register
│   └── requirements.md            ✅ Created
├── M03_scheduling/
│   └── requirements.md            ✅ Created
├── M04_market_data/
│   └── requirements.md            ✅ Created
├── M05_forecasting/
│   └── requirements.md            ✅ Created
├── M06_afk_management/
│   └── requirements.md            ✅ Created
├── M07_asset_control/
│   └── requirements.md            ✅ Created
├── M08_intraday_trading/
│   └── requirements.md            ✅ Created
├── M09_balancing/
│   └── requirements.md            ✅ Created
├── M10_reporting/
│   └── requirements.md            ✅ Created
├── M11_dam_trading/               ✅ NEW
│   └── requirements.md            ✅ Created
├── M12_portfolio_optimization/    ✅ NEW
│   └── requirements.md            ✅ Created
├── M13_quoting/                   ✅ NEW (v3.0 - NOT shared)
│   └── requirements.md            ✅ Created
└── README.md                      (this file)
```

### Future additions per module:
```
M##_module_name/
├── requirements.md      # Business requirements ✅
├── design.md           # Technical design (Phase 2)
├── data_model.md       # Detailed data structures (Phase 2)
├── interfaces.md       # API/integration specs (Phase 2)
└── test_cases.md       # Test scenarios (Phase 3)
```

---

## Phase 1 Modules (Feb - Jun 2025)

### M01 Metering Data (was: Measurements)
**Purpose**: Foundation data layer - all meter readings  
**Key Integrations**: FT API, Solarity, ESI549  
**Deliverables**: POD registry, daily imports, validation engine
**Note**: ~200+ PODs from Jan 2025, dynamic (changes monthly)

### M02 Trade Register (was: Trading Registry)
**Purpose**: Core ETRM - trades, positions, counterparties  
**Key Features**: Multi-entity, multi-currency, position calculation  
**Deliverables**: Trade entry, position dashboard, P&L tracking
**Note**: Both volumetric AND financial limits required

### M03 Scheduling
**Purpose**: MAVIR schedule generation and submission  
**Key Features**: Trade + forecast aggregation, XML generation  
**Deliverables**: Schedule workflow, MAVIR compliance
**Note**: 2 balance groups, may be 1-2 (wholesale vs retail)

### M04 Market Data
**Purpose**: Price collection and curve building  
**Key Integrations**: HUPX, Montel, NAPSYS, JAO  
**Deliverables**: Price feeds, forward curves, FX rates

---

## Phase 2 Modules (Jul - Dec 2025)

### M05 Forecasting
**Purpose**: Consumption and generation prediction  
**Key Features**: ML models, weather integration, accuracy tracking  
**Deliverables**: Day-ahead forecasts, intraday updates
**AI Opportunity**: Price forecasting, load forecasting - key area for AI

### M06 AFK Management
**Purpose**: Active User Community portfolio management  
**Key Features**: Member registry, allocation, settlement  
**Deliverables**: Member portal, monthly statements

### M10 Reporting
**Purpose**: Business intelligence and compliance  
**Key Features**: P&L, risk metrics, regulatory reports  
**Deliverables**: Daily P&L, dashboards, export tools

### M11 DAM Trading (NEW)
**Purpose**: HUPX Day-Ahead Market participation  
**Key Features**: Order management, bid curves, auction workflow  
**Deliverables**: DAM trading interface, position integration
**Note**: Separate from Intraday (M08) as per Dec 29 meeting

### M12 Portfolio Optimization (NEW)
**Purpose**: Central decision-making engine  
**Key Features**: Position analysis, trade recommendations, dispatch optimization  
**Deliverables**: Optimization algorithm, recommendation engine
**AI Opportunity**: Core area for ML-driven strategies

---

## Phase 3 Modules (Jan - Jun 2026)

### M07 Asset Control
**Purpose**: Physical asset dispatch and monitoring  
**Key Integrations**: ModBus (replaces Solarity)  
**Key Features**: Setpoint control, SOC tracking, schedule execution  
**Deliverables**: Real-time monitoring, flexibility calculation
**Note**: REPLACES Solarity (not integration). 10-12 sites target. 6-8 inverter types.

### M08 Intraday Trading
**Purpose**: HUPX ID15 market participation  
**Key Integrations**: HUPX Trading API  
**Key Features**: Order management, auto-balancing  
**Deliverables**: Trading interface, position optimization
**AI Opportunity**: Pre-intraday optimization

---

## Phase 4 Modules (Jul - Dec 2026)

### M09 Balancing Aggregator
**Purpose**: MAVIR aFRR/mFRR market participation  
**Key Integrations**: MAVIR Spectrum (IEC 104), TTMR (Modbus), BOSS  
**Key Features**: Capacity tenders, activation dispatch, settlement  
**Deliverables**: MAVIR qualification, 2027 tender readiness

> ⚠️ **CRITICAL**: Must be production-ready by December 31, 2026 for 2027 MAVIR tenders.

---

## Integration Map

| From → To | Protocol | Data Flow |
|-----------|----------|-----------|
| M01 → M02 | Internal API | Actuals for settlement |
| M01 → M05 | Internal API | Historical data for training |
| M02 → M03 | Internal API | Positions for scheduling |
| M02 → M12 | Internal API | Current positions |
| M03 → MAVIR | XML/Portal | Schedule submission |
| M04 → M02 | Internal API | Prices for MTM |
| M04 → M12 | Internal API | Market prices |
| M05 → M03 | Internal API | Forecasts for scheduling |
| M05 → M07 | Internal API | Expected output |
| M05 → M12 | Internal API | Forecasts for optimization |
| M07 → ESI549 | ModBus RTU | Power setpoints |
| M07 → M09 | Internal API | Flexibility data |
| M09 → MAVIR | IEC 104 | Activation response |
| M11 → HUPX | HUPX API | DAM orders |
| M12 → M06 | Internal API | AFK recommendations |
| M12 → M07 | Internal API | Dispatch recommendations |
| M12 → M08 | Internal API | Intraday recommendations |
| M12 → M11 | Internal API | DAM recommendations |
| All → M10 | Internal API | Reporting data |

---

## External System Dependencies

| System | Module | Protocol | Owner |
|--------|--------|----------|-------|
| FT | M01 | REST API | MAVIR |
| HUPX DAM | M04, M11 | REST API | HUPX |
| HUPX ID15 | M08 | REST API | HUPX |
| Montel | M04 | REST API | Montel |
| NAPSYS | M04 | REST API | NAPSYS |
| JAO | M04 (future) | REST API | JAO |
| MAVIR Spectrum | M09 | IEC 104 | MAVIR |
| MAVIR TTMR | M09 | Modbus | MAVIR |
| BOSS | M09 | REST API | MAVIR |
| ESI549 | M07 | ModBus RTU | On-site |
| Inverters | M07 | ModBus variants | Various (6-8 types) |
| Számláz.hu | M10 | REST API | Számláz.hu |

---

## Multi-Company Architecture

> ⚠️ **Important**: System must support multiple companies from day one.

From Dec 29 meeting:
- At least 2-3 companies per client (e.g., Feljébb group)
- Different user access/views per company
- Multi-balance-group support
- Company-specific reporting

---

## Status Legend

- 📋 Requirements phase (current)
- 🔧 Design phase
- 💻 Development phase
- 🧪 Testing phase
- ✅ Complete

---

## Open Questions Summary

See individual module requirements for detailed questions. Key cross-cutting items:

1. [x] Module hierarchy - Updated Dec 29 (added M11, M12)
2. [ ] Architecture decision: Monolith vs Microservices?
3. [ ] Database choice: PostgreSQL, SQL Server, other?
4. [ ] Frontend framework: React, Vue, other?
5. [ ] Deployment: Azure, AWS, on-premise?
6. [ ] Authentication: Azure AD, Keycloak, other?
7. [ ] HUPX API access status?
8. [ ] FT API credentials?

# M12 - Portfolio Optimization

> **Module**: Portfolio Optimization  
> **Priority**: P2  
> **Phase**: 2  
> **Status**: 📋 Requirements  
> **Created**: December 29, 2025

---

## Overview

### Purpose
Central decision-making engine that optimizes the energy portfolio by analyzing positions, forecasts, market data, and asset availability to recommend optimal trading and dispatch strategies.

### Scope
| In Scope | Out of Scope |
|----------|--------------|
| Position analysis and optimization | Trade execution (M02, M08, M11) |
| Trade recommendations | Physical asset control (M07) |
| Dispatch scheduling recommendations | Balancing market operations (M09) |
| Multi-market optimization | Cross-commodity optimization (future) |

### Key Stakeholders
- **Portfolio Manager**: Uses recommendations for decisions
- **Traders**: Receive trade suggestions
- **Asset Operators**: Receive dispatch recommendations

---

## Business Requirements

### BR-1: Position Analysis
| ID | Requirement | Priority |
|----|-------------|----------|
| BR-1.1 | Calculate current portfolio position by period (15-min) | Must |
| BR-1.2 | Show position breakdown by entity/company | Must |
| BR-1.3 | Display open position vs. expected consumption | Must |
| BR-1.4 | Calculate imbalance exposure | Must |
| BR-1.5 | Support multiple balance groups | Must |

### BR-2: Forecast Integration
| ID | Requirement | Priority |
|----|-------------|----------|
| BR-2.1 | Import consumption forecasts from M05 | Must |
| BR-2.2 | Import generation forecasts from M05 | Must |
| BR-2.3 | Import price forecasts from M04/M05 | Must |
| BR-2.4 | Calculate forecast uncertainty bands | Should |

### BR-3: Optimization Engine
| ID | Requirement | Priority |
|----|-------------|----------|
| BR-3.1 | Recommend DAM positions for next day | Must |
| BR-3.2 | Recommend intraday adjustments | Should |
| BR-3.3 | Recommend asset dispatch schedules | Should |
| BR-3.4 | Optimize for profit/risk balance | Must |
| BR-3.5 | Consider trading limits and constraints | Must |

### BR-4: Output Recommendations
| ID | Requirement | Priority |
|----|-------------|----------|
| BR-4.1 | Generate buy/sell recommendations for DAM (M11) | Must |
| BR-4.2 | Generate adjustment recommendations for Intraday (M08) | Should |
| BR-4.3 | Generate dispatch recommendations for Asset Control (M07) | Should |
| BR-4.4 | Generate AFK allocation recommendations (M06) | Could |

---

## Functional Requirements

### FR-1: Data Flow
```
┌─────────────────────────────────────────────────────────────────┐
│                    INPUTS TO OPTIMIZATION                        │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  ┌──────────────┐   ┌──────────────┐   ┌──────────────┐        │
│  │ M01 Metering │   │ M04 Market   │   │ M05 Forecast │        │
│  │    Data      │   │    Data      │   │              │        │
│  └──────┬───────┘   └──────┬───────┘   └──────┬───────┘        │
│         │                  │                  │                 │
│         ▼                  ▼                  ▼                 │
│  ┌──────────────────────────────────────────────────────────┐  │
│  │           M02 Trade Register (Current Positions)          │  │
│  └────────────────────────────┬─────────────────────────────┘  │
│                               │                                 │
│                               ▼                                 │
│  ┌──────────────────────────────────────────────────────────┐  │
│  │                M12 PORTFOLIO OPTIMIZATION                 │  │
│  │  ┌─────────────────────────────────────────────────────┐ │  │
│  │  │  • Position calculation                             │ │  │
│  │  │  • Forecast vs. position gap analysis              │ │  │
│  │  │  • Price-driven optimization                       │ │  │
│  │  │  • Risk-adjusted recommendations                   │ │  │
│  │  └─────────────────────────────────────────────────────┘ │  │
│  └──────────────────────────────┬───────────────────────────┘  │
│                                 │                               │
└─────────────────────────────────┼───────────────────────────────┘
                                  │
┌─────────────────────────────────┼───────────────────────────────┐
│                    OUTPUTS FROM OPTIMIZATION                     │
├─────────────────────────────────┼───────────────────────────────┤
│                                 │                                │
│    ┌────────────────────────────┼────────────────────────┐      │
│    │                            ▼                        │      │
│    ▼            ┌───────────────────────────────┐        ▼      │
│ ┌──────────┐   │    Trade Recommendations      │   ┌──────────┐│
│ │M06 AFK   │   │  ┌──────────┐  ┌──────────┐  │   │M07 Asset ││
│ │Management│   │  │M11 DAM   │  │M08 Intra │  │   │ Control  ││
│ └──────────┘   │  │Trading   │  │  -day    │  │   └──────────┘│
│                │  └──────────┘  └──────────┘  │                │
│                └───────────────────────────────┘                │
│                                                                  │
│                         ┌──────────┐                            │
│                         │M03 Sched │                            │
│                         │  -uling  │                            │
│                         └──────────┘                            │
└──────────────────────────────────────────────────────────────────┘
```

### FR-2: Optimization Scenarios
| Scenario | Inputs | Output |
|----------|--------|--------|
| Day-ahead | D+1 forecasts, current positions | DAM bid curves |
| Intraday | Updated forecasts, DAM results | Intraday adjustments |
| Real-time | Actual production, market prices | Dispatch adjustments |

### FR-3: Optimization Objectives
1. **Minimize imbalance cost**: Close open positions cost-effectively
2. **Maximize trading profit**: Exploit price spreads
3. **Manage risk**: Stay within VaR limits
4. **Asset utilization**: Optimal dispatch of BESS/PV

---

## AI/ML Integration

### Current State (from meeting)
Kornél mentioned existing models are "not very smart" ("nem voltak annyira okosak") - opportunity for improvement.

### AI Opportunities
| Application | Description | Priority |
|-------------|-------------|----------|
| Price forecasting | Predict DAM/intraday prices | High |
| Load forecasting | Predict consumption patterns | High |
| Generation forecasting | Predict PV output | High |
| Strategy optimization | ML-driven trading strategies | Medium |

### Requirements
- Historical data access (only available from customer sign-up)
- Good explanatory variables ("magyarázó változók")
- Model training and retraining pipelines

---

## Interfaces

### Inputs
| Source | Data | Frequency |
|--------|------|-----------|
| M01 Metering Data | Historical consumption | Daily |
| M02 Trade Register | Current positions, trades | Real-time |
| M04 Market Data | Prices, curves | Real-time |
| M05 Forecasting | Load/generation forecasts | Daily/Hourly |
| M07 Asset Control | Asset availability, SOC | Real-time |

### Outputs
| Destination | Data | Frequency |
|-------------|------|-----------|
| M11 DAM Trading | DAM trade recommendations | Daily (pre-auction) |
| M08 Intraday Trading | Intraday adjustments | Continuous |
| M07 Asset Control | Dispatch recommendations | Continuous |
| M06 AFK Management | Allocation recommendations | Daily |
| M03 Scheduling | Aggregated schedules | Daily |

---

## Non-Functional Requirements

| Requirement | Specification |
|-------------|---------------|
| Calculation time | Full optimization < 30 seconds |
| Accuracy | Recommendations within 5% of optimal |
| Transparency | All recommendations explainable |
| Auditability | Full logging of inputs, logic, outputs |

---

## Dependencies

| Module | Dependency Type | Notes |
|--------|-----------------|-------|
| M01 Metering Data | Required | Historical data for models |
| M02 Trade Register | Required | Current positions |
| M04 Market Data | Required | Price data |
| M05 Forecasting | Required | Load/generation forecasts |
| M07 Asset Control | Optional | Asset availability |

---

## Future Extensions

### Cross-Commodity (v3.0+)
From meeting: Similar structure for gas but with daily resolution and storage instead of AFK.

### Advanced Optimization
- Multi-commodity optimization
- Stochastic programming
- Reinforcement learning strategies

---

## Open Questions

| # | Question | Impact | Status |
|---|----------|--------|--------|
| 1 | What optimization algorithm to use? | Core design | ⏳ Pending |
| 2 | How to handle multiple companies? | Data segregation | ⏳ Pending |
| 3 | What historical data is available? | Model training | ⏳ Pending |
| 4 | Integration with existing Excel models? | Migration | ⏳ Pending |

---

## Related Documents

- [M02 Trade Register](../M02_trading_registry/requirements.md)
- [M04 Market Data](../M04_market_data/requirements.md)
- [M05 Forecasting](../M05_forecasting/requirements.md)
- [M11 DAM Trading](../M11_dam_trading/requirements.md)


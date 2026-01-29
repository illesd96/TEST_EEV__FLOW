# M11 - Day-Ahead Market Trading

> **Module**: DAM Trading  
> **Priority**: P2  
> **Phase**: 2  
> **Status**: 📋 Requirements  
> **Created**: December 29, 2025

---

## Overview

### Purpose
Automated and manual trading on the HUPX Day-Ahead Market (DAM). This module handles the procurement/selling of energy for D+1 based on portfolio optimization recommendations.

### Scope
| In Scope | Out of Scope |
|----------|--------------|
| HUPX DAM order submission | Intraday trading (M08) |
| Bid/offer curve generation | Cross-border capacity allocation |
| Market clearing feedback | Bilateral OTC trades (M02) |
| DAM price forecasting integration | Physical delivery |

### Key Stakeholders
- **Traders**: Execute DAM trades
- **Portfolio Manager**: Sets trading strategy
- **Risk Manager**: Monitors exposure

---

## Business Requirements

### BR-1: DAM Order Management
| ID | Requirement | Priority |
|----|-------------|----------|
| BR-1.1 | Submit buy and sell orders to HUPX DAM | Must |
| BR-1.2 | Support hourly product orders (24 hours) | Must |
| BR-1.3 | Support block orders (multi-hour products) | Should |
| BR-1.4 | Support linked/conditional orders | Could |
| BR-1.5 | Track order status (submitted, accepted, executed, rejected) | Must |

### BR-2: Position Integration
| ID | Requirement | Priority |
|----|-------------|----------|
| BR-2.1 | Receive position recommendations from M12 Portfolio Optimization | Must |
| BR-2.2 | Convert recommendations to order curves | Must |
| BR-2.3 | Apply trading limits from M02 Trade Register | Must |
| BR-2.4 | Feed executed trades back to M02 | Must |

### BR-3: Market Data Integration
| ID | Requirement | Priority |
|----|-------------|----------|
| BR-3.1 | Display current market prices from M04 | Must |
| BR-3.2 | Show price forecasts from M05 | Should |
| BR-3.3 | Display historical DAM prices | Must |
| BR-3.4 | Alert on price anomalies | Could |

### BR-4: Workflow Support
| ID | Requirement | Priority |
|----|-------------|----------|
| BR-4.1 | Support maker/approver workflow for orders | Must |
| BR-4.2 | Audit trail for all order actions | Must |
| BR-4.3 | Pre-submission validation | Must |
| BR-4.4 | Post-trade confirmation | Must |

---

## Functional Requirements

### FR-1: HUPX DAM Integration
```
┌─────────────────────────────────────────────────┐
│                 HUPX DAM                        │
│  ┌─────────────────────────────────────────┐   │
│  │  Day-Ahead Market Auction               │   │
│  │  - Gate opens: D-1 afternoon            │   │
│  │  - Gate closes: 12:00 D-1               │   │
│  │  - Results: ~12:45 D-1                  │   │
│  └─────────────────────────────────────────┘   │
└───────────────────────┬─────────────────────────┘
                        │
                        ▼
┌─────────────────────────────────────────────────┐
│              M11 DAM Trading                    │
│  - Order book management                        │
│  - Curve generation                             │
│  - Result processing                            │
└─────────────────────────────────────────────────┘
```

### FR-2: Order Types
| Order Type | Description | Support |
|------------|-------------|---------|
| Single hour | Bid/offer for one hour | Must |
| Block | Linked hours (all-or-nothing) | Should |
| Profile block | Variable quantities per hour | Could |
| Curtailable block | Partial fill allowed | Could |

### FR-3: Trading Workflow
1. **Morning**: Receive forecasts from M05, positions from M02
2. **Pre-auction**: Portfolio optimization (M12) recommends trades
3. **Order entry**: Trader enters/approves orders
4. **Submission**: Orders sent to HUPX before 12:00
5. **Results**: Market clears ~12:45, results processed
6. **Post-trade**: Executed trades recorded in M02, feed to M03 for scheduling

---

## Interfaces

### Inputs
| Source | Data | Format |
|--------|------|--------|
| M12 Portfolio Optimization | Trade recommendations | Internal API |
| M04 Market Data | Price forecasts, curves | Internal API |
| M02 Trade Register | Current positions, limits | Internal API |
| HUPX | Market data, auction status | HUPX API |

### Outputs
| Destination | Data | Format |
|-------------|------|--------|
| HUPX | Order submission | HUPX API |
| M02 Trade Register | Executed trades | Internal API |
| M03 Scheduling | DAM positions for schedule | Internal API |
| M10 Reporting | Trading activity | Internal API |

---

## Non-Functional Requirements

| Requirement | Specification |
|-------------|---------------|
| Availability | 99.5% during trading hours (08:00-12:00 D-1) |
| Response time | Order submission < 2 seconds |
| Audit | Complete audit trail with timestamps |
| Security | Role-based access, trade authorization |

---

## Dependencies

| Module | Dependency Type | Notes |
|--------|-----------------|-------|
| M02 Trade Register | Required | Positions, limits, trade recording |
| M04 Market Data | Required | Price data, market status |
| M05 Forecasting | Recommended | Demand/generation forecasts |
| M12 Portfolio Optimization | Required | Trade recommendations |
| M03 Scheduling | Downstream | Feed DAM results to scheduling |

---

## Open Questions

| # | Question | Impact | Status |
|---|----------|--------|--------|
| 1 | What is HUPX API access status? | Cannot develop without API | ⏳ Pending |
| 2 | What trading limits apply? | Validation rules | ⏳ Pending |
| 3 | Block order requirements? | Feature scope | ⏳ Pending |
| 4 | Integration with M12 optimization algorithm? | Interface design | ⏳ Pending |

---

## Related Documents

- [M02 Trade Register](../M02_trading_registry/requirements.md)
- [M04 Market Data](../M04_market_data/requirements.md)
- [M08 Intraday Trading](../M08_intraday_trading/requirements.md)
- [M12 Portfolio Optimization](../M12_portfolio_optimization/requirements.md)
- [HUPX Trading Rules](../../02_knowledge_base/02_markets/hupx_trading.md)


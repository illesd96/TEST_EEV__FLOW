# M08 Intraday Trading - Requirements Specification

**Module ID**: M08  
**Priority**: P3  
**Phase**: 3  
**Status**: 📋 Requirements

---

## 1. Overview

### 1.1 Purpose
Enable automated and manual trading on HUPX intraday market (ID15). Optimize position management in real-time based on updated forecasts, asset availability, and market opportunities.

### 1.2 Scope
- HUPX ID15 API integration
- Order management (submit, modify, cancel)
- Position monitoring and auto-adjustment
- Trading strategies and automation
- Risk limits and controls

### 1.3 Success Criteria
- [ ] HUPX API integration operational
- [ ] Order latency < 2 seconds
- [ ] Automated position balancing
- [ ] Full audit trail of all trades

---

## 2. Market Context

### 2.1 HUPX Intraday Market

| Feature | Value |
|---------|-------|
| Product | ID15 (15-minute contracts) |
| Trading | Continuous, order book |
| Gate Closure | 15 minutes before delivery |
| Trading Window | D-1 15:00 to delivery - 15min |
| Min Order | 0.1 MW |

### 2.2 Trading Sessions

| Market | Opens | Closes |
|--------|-------|--------|
| ID15 for D | D-1 15:00 | D H-15min |
| Cross-border | Subject to capacity | Same |

---

## 3. Business Requirements

### 3.1 API Integration

| ID | Requirement | Priority | Notes |
|----|-------------|----------|-------|
| BR-01 | System SHALL connect to HUPX trading API | Must | REST/FIX |
| BR-02 | System SHALL authenticate securely | Must | API keys |
| BR-03 | System SHALL receive real-time market data | Must | Order book |
| BR-04 | System SHALL submit orders | Must | Limit, market |
| BR-05 | System SHALL receive trade confirmations | Must | Execution reports |

### 3.2 Order Management

| ID | Requirement | Priority | Notes |
|----|-------------|----------|-------|
| BR-06 | System SHALL support limit orders | Must | Price-specified |
| BR-07 | System SHALL support market orders | Should | Best available |
| BR-08 | System SHALL modify open orders | Must | Price, volume |
| BR-09 | System SHALL cancel orders | Must | Before execution |
| BR-10 | System SHALL track order status | Must | Lifecycle |

### 3.3 Position Management

| ID | Requirement | Priority | Notes |
|----|-------------|----------|-------|
| BR-11 | System SHALL calculate real-time position | Must | From M02 + ID trades |
| BR-12 | System SHALL compare position to forecast | Must | Deviation detection |
| BR-13 | System SHALL suggest trades to balance | Should | Decision support |
| BR-14 | System SHALL auto-trade within limits | Could | Automation |

### 3.4 Risk Controls

| ID | Requirement | Priority | Notes |
|----|-------------|----------|-------|
| BR-15 | System SHALL enforce position limits | Must | Max exposure |
| BR-16 | System SHALL enforce price limits | Must | Sanity check |
| BR-17 | System SHALL require approval for large trades | Should | Workflow |
| BR-18 | System SHALL log all trading activity | Must | Audit |

---

## 4. Functional Requirements

### 4.1 HUPX Connection

```
FR-01: API Integration
├── Authentication:
│   ├── API key management
│   ├── Session handling
│   └── Reconnection logic
├── Market Data:
│   ├── Order book subscription
│   ├── Trade feed
│   ├── Index prices
│   └── Market status
├── Trading:
│   ├── Order submission
│   ├── Order modification
│   ├── Order cancellation
│   └── Execution reports
└── Error Handling:
    ├── Connection failures
    ├── Rejection handling
    └── Timeout management
```

### 4.2 Order Workflow

```
FR-02: Order Management
├── Order Creation:
│   ├── Select product (delivery period)
│   ├── Enter direction (buy/sell)
│   ├── Enter volume (MW)
│   ├── Enter price (EUR/MWh)
│   └── Validate against limits
├── Order States:
│   ├── PENDING → submitted to HUPX
│   ├── OPEN → in order book
│   ├── PARTIAL → partially filled
│   ├── FILLED → fully executed
│   ├── CANCELLED → withdrawn
│   └── REJECTED → validation failed
├── Trade Creation:
│   ├── On fill, create M02 trade record
│   ├── Update position
│   └── Log execution details
└── Monitoring:
    ├── Open orders dashboard
    ├── Execution notifications
    └── P&L tracking
```

### 4.3 Position Balancing

```
FR-03: Auto-Balance Engine
├── Input:
│   ├── Current position from M02
│   ├── Latest forecast from M05
│   ├── Current market prices
│   └── Risk parameters
├── Analysis:
│   ├── Calculate deviation (forecast vs position)
│   ├── Evaluate market liquidity
│   ├── Calculate expected cost/benefit
│   └── Compare to trading threshold
├── Recommendation:
│   ├── Suggested order (direction, volume, price)
│   ├── Reasoning
│   └── Risk assessment
├── Execution (if auto-trading enabled):
│   ├── Submit order within pre-set limits
│   ├── Track execution
│   └── Alert on issues
└── Logging: All decisions and actions
```

---

## 5. Integration Points

### 5.1 Inbound

| Source | Data | Frequency |
|--------|------|-----------|
| HUPX API | Market data, executions | Real-time |
| M02 Trading | Current position | Real-time |
| M05 Forecasting | Updated forecasts | Hourly |
| M04 Market Data | Reference prices | Real-time |

### 5.2 Outbound

| Target | Data | Frequency |
|--------|------|-----------|
| HUPX API | Orders | On-demand |
| M02 Trading | Executed trades | On execution |
| M03 Scheduling | Position updates | On trade |
| M10 Reporting | Trading activity | On-demand |

---

## 6. Data Model (Summary)

```
IntraOrder
├── id: UUID
├── entity_id: FK → Entity
├── hupx_order_id: String
├── product: String (delivery period)
├── direction: Enum (buy, sell)
├── volume_mw: Decimal
├── price: Decimal
├── order_type: Enum (limit, market)
├── status: Enum (pending, open, partial, filled, cancelled, rejected)
├── filled_volume: Decimal
├── average_price: Decimal
├── created_by: FK → User
├── created_at: DateTime
├── updated_at: DateTime
└── hupx_messages: JSON

IntraExecution
├── id: UUID
├── order_id: FK → IntraOrder
├── trade_id: FK → Trade (M02)
├── execution_id: String (HUPX)
├── volume_mw: Decimal
├── price: Decimal
├── executed_at: DateTime
└── counterparty: String (if disclosed)
```

---

## 7. Open Questions

1. [ ] What is the HUPX API specification?
2. [ ] What trading participant status does EEV have?
3. [ ] What are the current intraday trading limits?
4. [ ] Is algorithmic/automated trading approved?
5. [ ] What is the latency requirement for order submission?


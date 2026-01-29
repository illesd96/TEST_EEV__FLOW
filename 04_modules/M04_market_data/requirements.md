# M04 Market Data - Requirements Specification

**Module ID**: M04  
**Priority**: P2  
**Phase**: 1  
**Status**: 📋 Requirements

---

## 1. Overview

### 1.1 Purpose
Collect, store, and distribute market data including energy prices, capacity prices, and market indices. This data supports trading decisions, position valuation (MTM), and reporting.

### 1.2 Scope
- HUPX DAM and Intraday prices
- Cross-border capacity prices (SK, RO)
- Forward curve data (Montel, NAPSYS)
- Weather data (for forecasting correlation)
- Publication of internal price curves

### 1.3 Success Criteria
- [ ] Automated daily HUPX price import
- [ ] Real-time intraday price updates (when M08 active)
- [ ] Forward curve availability for M+1 to Y+3
- [ ] < 1 minute data latency for trading decisions

---

## 2. Data Sources

### 2.1 Price Sources

| Source | Data Type | Frequency | Protocol |
|--------|-----------|-----------|----------|
| HUPX | DAM prices | Daily (after auction) | API/Web scrape |
| HUPX | ID15 prices | Continuous | API (M08) |
| Montel | Forward curves | Daily | API |
| NAPSYS | Forward curves | Daily | API |
| JAO | Capacity prices | After auction | Web/API |
| TSOs | Imbalance prices | Hourly (post) | Web/API |

### 2.2 Weather Sources

| Source | Data Type | Frequency |
|--------|-----------|-----------|
| OMSZ | Temperature, irradiance | Hourly |
| Open-Meteo | Forecast | 6-hourly |
| Weather API | Historical | On-demand |

---

## 3. Business Requirements

### 3.1 Price Collection

| ID | Requirement | Priority | Notes |
|----|-------------|----------|-------|
| BR-01 | System SHALL import HUPX DAM prices daily | Must | After 12:00 |
| BR-02 | System SHALL import HUPX ID15 prices | Should | When M08 active |
| BR-03 | System SHALL import forward curves from Montel | Must | Monthly, quarterly, yearly |
| BR-04 | System SHALL import forward curves from NAPSYS | Should | Alternative source |
| BR-05 | System SHALL import cross-border capacity prices | Must | JAO auctions |
| BR-06 | System SHALL import imbalance prices | Should | Settlement support |

### 3.2 Data Management

| ID | Requirement | Priority | Notes |
|----|-------------|----------|-------|
| BR-07 | System SHALL store historical prices (7+ years) | Must | Regulatory |
| BR-08 | System SHALL support multiple currencies | Must | EUR, HUF |
| BR-09 | System SHALL support currency conversion | Must | ECB rates |
| BR-10 | System SHALL flag data quality issues | Must | Missing, outliers |
| BR-11 | System SHALL support manual price entry | Should | Fallback |

### 3.3 Price Curves

| ID | Requirement | Priority | Notes |
|----|-------------|----------|-------|
| BR-12 | System SHALL construct forward curves | Must | From traded products |
| BR-13 | System SHALL interpolate missing tenors | Should | Curve smoothing |
| BR-14 | System SHALL support hourly shaping | Should | DAM profile applied |
| BR-15 | System SHALL publish internal curves | Should | For M02, M10 |

### 3.4 Distribution

| ID | Requirement | Priority | Notes |
|----|-------------|----------|-------|
| BR-16 | System SHALL provide price API for other modules | Must | RESTful |
| BR-17 | System SHALL support price alerts | Should | Threshold-based |
| BR-18 | System SHALL export to Excel | Should | Analyst use |

---

## 4. Functional Requirements

### 4.1 HUPX Integration

```
FR-01: HUPX DAM Price Import
├── Trigger: Daily at 13:00 (after auction close)
├── Source: HUPX public results (API or web)
├── Data:
│   ├── Delivery date
│   ├── Hour (1-24)
│   ├── Price (EUR/MWh)
│   ├── Volume (MWh)
│   └── MCP (Market Clearing Price)
├── Process:
│   ├── Fetch data
│   ├── Parse and validate
│   ├── Convert to 15-min (replicate)
│   ├── Store in database
│   └── Notify subscribers
└── Retry: 3 attempts, 5 min intervals
```

### 4.2 Forward Curve Collection

```
FR-02: Forward Curve Import
├── Sources: Montel, NAPSYS
├── Products:
│   ├── Monthly (M+1, M+2, M+3, ...)
│   ├── Quarterly (Q+1, Q+2, ...)
│   ├── Yearly (Y+1, Y+2, Y+3)
│   └── Cal (calendar year)
├── Attributes:
│   ├── Product code
│   ├── Delivery period
│   ├── Bid/Ask/Mid
│   ├── Settlement price
│   └── Timestamp
├── Schedule: Daily EOD, optional intraday
└── Storage: Time series with full history
```

### 4.3 Curve Construction

```
FR-03: Internal Curve Building
├── Input: Forward products from FR-02
├── Process:
│   ├── Map products to delivery periods
│   ├── Calculate hourly prices:
│   │   ├── Apply shape factors (historical DAM profile)
│   │   └── Weekend/weekday differentiation
│   ├── Interpolate gaps (spline/linear)
│   └── Generate continuous curve
├── Output:
│   ├── Hourly prices for D+1 to Y+3
│   ├── Curve metadata (source, build time)
│   └── Quality indicators
└── Schedule: After each forward import
```

### 4.4 Currency Management

```
FR-04: FX Rate Management
├── Source: ECB (or HNB for HUF)
├── Rates needed:
│   ├── EUR/HUF
│   ├── EUR/USD (for reference)
│   └── EUR/RON (Romania)
├── Schedule: Daily at 16:00 CET
├── Fallback: Previous day rate
└── Usage:
    ├── Price conversion
    ├── P&L calculation
    └── Reporting
```

### 4.5 Price API

```
FR-05: Price Query API
├── Endpoints:
│   ├── GET /prices/spot/{date}
│   ├── GET /prices/forward/{product}
│   ├── GET /prices/curve/{date_range}
│   └── GET /prices/capacity/{border}/{date}
├── Parameters:
│   ├── date_range (from, to)
│   ├── currency (EUR, HUF)
│   ├── resolution (15min, hourly, daily)
│   └── source (hupx, montel, internal)
├── Response: JSON with prices array
└── Authentication: API key or OAuth
```

---

## 5. Non-Functional Requirements

### 5.1 Performance

| Metric | Target |
|--------|--------|
| Price query (1 month) | < 500 ms |
| Curve build time | < 10 seconds |
| Data import (DAM) | < 30 seconds |

### 5.2 Availability

| Metric | Target |
|--------|--------|
| Uptime | 99.5% |
| Data freshness | < 5 min after source publication |

### 5.3 Data Quality

| Metric | Target |
|--------|--------|
| Missing data rate | < 0.1% |
| Error detection | 100% of anomalies flagged |

---

## 6. Integration Points

### 6.1 Inbound

| Source | Protocol | Data | Frequency |
|--------|----------|------|-----------|
| HUPX | REST API | DAM/ID prices | Daily/Continuous |
| Montel | REST API | Forward curves | Daily |
| NAPSYS | REST API | Forward curves | Daily |
| JAO | Web scrape | Capacity prices | Per auction |
| ECB | REST API | FX rates | Daily |

### 6.2 Outbound

| Target | Protocol | Data | Frequency |
|--------|----------|------|-----------|
| M02 Trading | Internal API | MTM prices | On-demand |
| M05 Forecasting | Internal API | Price forecasts | On-demand |
| M08 Intraday | Internal API | Real-time prices | Continuous |
| M10 Reporting | Internal API | Historical prices | On-demand |

---

## 7. Data Model (Summary)

```
PriceSource
├── id: UUID
├── code: String (hupx_dam, montel, napsys, jao)
├── name: String
├── base_url: String
├── credentials: JSON (encrypted)
├── status: Enum (active, inactive)
└── last_import: DateTime

SpotPrice
├── id: UUID
├── source_id: FK → PriceSource
├── market: Enum (hupx_dam, hupx_id15)
├── delivery_start: DateTime
├── delivery_end: DateTime
├── price: Decimal
├── currency: Enum (EUR, HUF)
├── volume: Decimal (optional)
├── quality_flag: Enum (ok, estimated, missing)
└── imported_at: DateTime

ForwardPrice
├── id: UUID
├── source_id: FK → PriceSource
├── product_code: String (M-Jan-25, Q1-25, Cal-26)
├── product_type: Enum (monthly, quarterly, yearly)
├── delivery_start: Date
├── delivery_end: Date
├── price_bid: Decimal
├── price_ask: Decimal
├── price_mid: Decimal
├── price_settlement: Decimal
├── currency: Enum
├── price_date: Date
└── imported_at: DateTime

PriceCurve
├── id: UUID
├── curve_name: String
├── build_date: Date
├── source_products: [ForwardPrice]
├── methodology: String
└── status: Enum (active, superseded)

PriceCurvePoint
├── id: UUID
├── curve_id: FK → PriceCurve
├── hour: DateTime
├── price: Decimal
├── currency: Enum
└── is_interpolated: Boolean

FXRate
├── id: UUID
├── base_currency: Enum
├── quote_currency: Enum
├── rate: Decimal
├── rate_date: Date
├── source: String
└── imported_at: DateTime
```

---

## 8. User Stories

| ID | Story | Acceptance Criteria |
|----|-------|---------------------|
| US-01 | As a trader, I want to see today's DAM prices | Dashboard with hourly prices |
| US-02 | As a trader, I want to see forward curves | Chart with bid/ask/mid |
| US-03 | As an analyst, I want to export historical prices | Excel export, configurable range |
| US-04 | As a risk manager, I want MTM prices for positions | API returns appropriate curve |
| US-05 | As a scheduler, I want to see capacity prices | Cross-border price display |

---

## 9. API Credentials Required

| System | Credential Type | Status |
|--------|-----------------|--------|
| HUPX | API key | TBD |
| Montel | Username/password | TBD |
| NAPSYS | API key | TBD |
| JAO | Web login (for scraping) | TBD |
| ECB | Public (no auth) | Available |

---

## 10. Open Questions

1. [ ] What Montel/NAPSYS subscription is available?
2. [ ] Is HUPX API access available, or web scraping needed?
3. [ ] What forward products are traded/relevant?
4. [ ] How are shape factors currently calculated?
5. [ ] What capacity auction results are needed (daily, monthly, yearly)?


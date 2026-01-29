# M05 Forecasting - Requirements Specification

**Module ID**: M05  
**Priority**: P2  
**Phase**: 2  
**Status**: 📋 Requirements

---

## 1. Overview

### 1.1 Purpose
Provide energy forecasts for consumption, PV generation, and battery availability. Forecasts support schedule generation (M03), trading decisions (M02), and flexibility planning (M07, M09).

### 1.2 Scope
- Consumption forecasting (AFK communities, large consumers)
- PV generation forecasting (per plant, aggregated)
- Weather data integration
- Forecast accuracy tracking and improvement
- Multiple horizons (D-1, ID, week-ahead)

### 1.3 Success Criteria
- [ ] Consumption forecast MAPE < 5% (day-ahead)
- [ ] PV forecast MAPE < 15% (day-ahead)
- [ ] Automated daily forecast generation by 10:00

---

## 2. Forecast Types

| Type | Horizon | Resolution | Update |
|------|---------|------------|--------|
| Consumption DA | D+1 | 15-min | Daily 10:00 |
| Consumption ID | H+1 to H+4 | 15-min | Hourly |
| PV Generation DA | D+1 | 15-min | Daily 10:00 |
| PV Generation ID | H+1 to H+4 | 15-min | Hourly |
| Battery Availability | D+1 | 15-min | Daily |

---

## 3. Business Requirements

### 3.1 Consumption Forecasting

| ID | Requirement | Priority | Notes |
|----|-------------|----------|-------|
| BR-01 | System SHALL forecast consumption per POD | Must | Large consumers |
| BR-02 | System SHALL forecast aggregated AFK consumption | Must | Community level |
| BR-03 | System SHALL consider calendar effects | Must | Weekday, holiday |
| BR-04 | System SHALL consider temperature correlation | Should | Weather API |
| BR-05 | System SHALL support manual forecast override | Must | Expert input |

### 3.2 PV Forecasting

| ID | Requirement | Priority | Notes |
|----|-------------|----------|-------|
| BR-06 | System SHALL forecast per PV plant | Must | Site-level |
| BR-07 | System SHALL use weather forecasts (irradiance, cloud) | Must | API integration |
| BR-08 | System SHALL consider plant-specific characteristics | Should | Capacity, orientation |
| BR-09 | System SHALL provide confidence intervals | Should | Risk assessment |

### 3.3 Model Management

| ID | Requirement | Priority | Notes |
|----|-------------|----------|-------|
| BR-10 | System SHALL track forecast vs actual | Must | Accuracy KPI |
| BR-11 | System SHALL retrain models periodically | Should | ML ops |
| BR-12 | System SHALL support multiple model types | Should | Ensemble |
| BR-13 | System SHALL version forecasts | Must | Audit trail |

---

## 4. Functional Requirements

### 4.1 Consumption Forecast Engine

```
FR-01: Consumption Forecast
├── Input:
│   ├── Historical consumption (M01)
│   ├── Calendar (weekday, holiday, DST)
│   ├── Temperature forecast
│   └── Special events (known outages)
├── Models:
│   ├── Statistical (ARIMA, Holt-Winters)
│   ├── ML (Random Forest, XGBoost)
│   └── Ensemble (weighted average)
├── Output:
│   ├── Point forecast (MW per 15-min)
│   ├── Confidence interval (P10, P90)
│   └── Forecast metadata
└── Schedule: Daily at 09:30 for D+1
```

### 4.2 PV Forecast Engine

```
FR-02: PV Generation Forecast
├── Input:
│   ├── Weather forecast (irradiance, cloud, temp)
│   ├── Historical generation (M01)
│   ├── Plant specifications (capacity, azimuth, tilt)
│   └── Known curtailments
├── Models:
│   ├── Physical (irradiance → power conversion)
│   ├── Statistical (historical correlation)
│   └── ML (trained on actuals)
├── Output:
│   ├── Point forecast (MW per 15-min)
│   ├── Confidence interval
│   └── Clear-sky reference
└── Schedule: Daily at 09:30 for D+1
```

### 4.3 Weather Integration

```
FR-03: Weather Data Collection
├── Sources:
│   ├── Open-Meteo (free tier for testing)
│   ├── OMSZ (Hungarian met service)
│   └── Commercial provider (TBD)
├── Parameters:
│   ├── Temperature (°C)
│   ├── Global horizontal irradiance (W/m²)
│   ├── Cloud cover (%)
│   ├── Wind speed (for future wind assets)
│   └── Precipitation
├── Resolution: Hourly
└── Horizon: 7 days
```

### 4.4 Accuracy Tracking

```
FR-04: Forecast Performance
├── Metrics:
│   ├── MAPE (Mean Absolute Percentage Error)
│   ├── MAE (Mean Absolute Error)
│   ├── RMSE (Root Mean Square Error)
│   └── Bias (systematic over/under)
├── Aggregation:
│   ├── Per POD/plant
│   ├── Per entity
│   ├── Per forecast type
│   └── Per time horizon
├── Reporting:
│   ├── Daily accuracy dashboard
│   ├── Weekly summary report
│   └── Model comparison
└── Improvement: Feed metrics to model retraining
```

---

## 5. Integration Points

### 5.1 Inbound

| Source | Data | Frequency |
|--------|------|-----------|
| M01 Metering Data | Historical actuals | Daily |
| Weather API | Forecasts | 6-hourly |
| Calendar | Holidays, events | Static |

### 5.2 Outbound

| Target | Data | Frequency |
|--------|------|-----------|
| M02 Trading | Consumption/generation forecasts | On-demand |
| M03 Scheduling | Scheduled production/consumption | Daily |
| M07 Asset Control | Expected output | Daily |
| M10 Reporting | Accuracy metrics | Daily |

---

## 6. Data Model (Summary)

```
Forecast
├── id: UUID
├── forecast_type: Enum (consumption, pv_generation, battery)
├── entity_id: FK → Entity
├── pod_id: FK → POD (optional)
├── asset_id: FK → Asset (optional)
├── created_at: DateTime
├── target_date: Date
├── model_version: String
├── status: Enum (active, superseded)
└── periods: [ForecastPeriod]

ForecastPeriod
├── id: UUID
├── forecast_id: FK → Forecast
├── period_start: DateTime
├── period_end: DateTime
├── value_mw: Decimal (point forecast)
├── value_low: Decimal (P10)
├── value_high: Decimal (P90)
└── is_override: Boolean

ForecastAccuracy
├── id: UUID
├── forecast_id: FK → Forecast
├── period_start: DateTime
├── forecasted_mw: Decimal
├── actual_mw: Decimal
├── error_mw: Decimal
├── error_percent: Decimal
└── calculated_at: DateTime
```

---

## 7. Open Questions

1. [ ] What weather data provider will be used?
2. [ ] How many PV plants need individual forecasts?
3. [ ] What is the current forecasting method (if any)?
4. [ ] Are there existing consumption patterns documented?
5. [ ] What ML infrastructure is available (or planned)?


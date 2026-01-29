# M07 Asset Control - Requirements Specification

> **Module ID**: M07  
> **Priority**: P3  
> **Phase**: 3  
> **Status**: 📋 Requirements  
> **Updated**: December 29, 2025

---

## 1. Overview

### 1.1 Purpose
Control and monitor physical assets (PV plants, battery energy storage systems) to execute schedules, participate in flexibility markets, and maximize asset value. This module **REPLACES Solarity** (as per Dec 29, 2025 meeting) and interfaces directly with on-site hardware via ModBus.

> ⚠️ **Key Decision (Dec 29, 2025)**: Solarity will be **replaced**, not integrated. This is the "sweaty" (izzadós) part of the development.

### 1.1.1 Scale (from Dec 29 meeting)
- **Target**: 10-12 sites by system completion
- **Assets**: Not just owned assets - contracted assets too
- **Hardware diversity**: 6-8 different inverter manufacturers
- **Market context**: PV market saturated; BESS market booming for 2-3 years

### 1.2 Scope
- BESS control via ESI549/ModBus
- PV curtailment control via Solarity
- Schedule execution (charge/discharge)
- Real-time monitoring and state tracking
- Aggregated flexibility calculation
- Integration with M09 for balancing services

### 1.3 Success Criteria
- [ ] < 5 second command latency to ESI549
- [ ] 99% schedule execution accuracy
- [ ] Real-time SOC tracking (< 1 min delay)
- [ ] Support for 10+ assets initially

---

## 2. Asset Types

### 2.1 Battery Energy Storage (BESS)

| Parameter | Value | Source |
|-----------|-------|--------|
| Controller | ESI549 (SIPIRC) | EMOT-Sipirc docs |
| Inverter | Procon PR2DI-ES160 | 160 kW |
| Protocol | ModBus RTU | RS-485 |
| Control registers | 1-7 | Prequest, Qrequest |
| Status registers | 400-520 | SOC, P, Q, temps |

### 2.2 PV Plants

| Parameter | Value | Source |
|-----------|-------|--------|
| Controller | Solarity WAGO | PLC-based |
| Protocol | ModBus TCP | Ethernet |
| Control | Power profiles, curtailment | Mode 3 |
| Monitoring | Inverter-level data | Per-unit |

---

## 3. Business Requirements

### 3.1 BESS Control

| ID | Requirement | Priority | Notes |
|----|-------------|----------|-------|
| BR-01 | System SHALL send power setpoints to ESI549 | Must | Prequest register |
| BR-02 | System SHALL respect SOC-dependent power limits | Must | PavailableMax/Min |
| BR-03 | System SHALL maintain ModBus heartbeat (< 10s) | Must | Timeout protection |
| BR-04 | System SHALL read and store SOC continuously | Must | For planning |
| BR-05 | System SHALL handle grid protection events | Must | IFPflags monitoring |
| BR-06 | System SHALL log all commands and responses | Must | Audit trail |

### 3.2 PV Control

| ID | Requirement | Priority | Notes |
|----|-------------|----------|-------|
| BR-07 | System SHALL upload power profiles to Solarity | Should | Daily schedules |
| BR-08 | System SHALL curtail PV output on command | Should | Grid services |
| BR-09 | System SHALL monitor PV production | Must | Per-inverter |
| BR-10 | System SHALL track forecast vs actual | Should | M05 feedback |

### 3.3 Schedule Execution

| ID | Requirement | Priority | Notes |
|----|-------------|----------|-------|
| BR-11 | System SHALL execute schedules from M03 | Must | Time-based |
| BR-12 | System SHALL ramp between setpoints | Should | Smooth transitions |
| BR-13 | System SHALL report schedule deviations | Must | Alerting |
| BR-14 | System SHALL support manual override | Must | Operator control |

### 3.4 Flexibility Aggregation

| ID | Requirement | Priority | Notes |
|----|-------------|----------|-------|
| BR-15 | System SHALL calculate available up-regulation | Must | For M09 |
| BR-16 | System SHALL calculate available down-regulation | Must | For M09 |
| BR-17 | System SHALL consider SOC, limits, schedules | Must | Realistic capacity |
| BR-18 | System SHALL update flexibility in real-time | Must | Dynamic |

### 3.5 Monitoring

| ID | Requirement | Priority | Notes |
|----|-------------|----------|-------|
| BR-19 | System SHALL display real-time asset status | Must | Dashboard |
| BR-20 | System SHALL alert on communication failures | Must | Operations |
| BR-21 | System SHALL alert on protection trips | Must | Grid events |
| BR-22 | System SHALL store all measurements | Must | 1-min resolution |

---

## 4. Functional Requirements

### 4.1 ESI549 Communication

```
FR-01: ModBus RTU Communication
├── Connection:
│   ├── Via RS-485/USB or RUT956 gateway
│   ├── Baud: as per device config
│   ├── Address: 127 (default, configurable)
│   └── Timeout: 3 seconds
├── Polling Loop (every 1 second):
│   ├── Read status registers (400-413)
│   ├── Read inverter registers (500-520)
│   ├── Store measurements
│   └── Check protection flags
├── Control Commands:
│   ├── Write password (reg 100 = 14987)
│   ├── Write Prequest (reg 2)
│   ├── Write Qrequest (reg 3)
│   ├── Write ControlWord (reg 1)
│   └── Verify with read-back
└── Heartbeat: Any valid read resets 10s timeout
```

### 4.2 Power Setpoint Management

```
FR-02: Setpoint Engine
├── Input:
│   ├── Target power (MW) from schedule or command
│   ├── Current power (P register 508)
│   ├── Available limits (PavailableMax/Min)
│   └── Protection status (IFPflags)
├── Process:
│   ├── Check target within limits
│   ├── Apply ramp rate if configured
│   ├── Convert to kW (register unit)
│   ├── Handle sign (- = charge, + = discharge)
│   └── Two's complement for negative values
├── Output:
│   ├── Write to Prequest register
│   ├── Log command with timestamp
│   └── Track execution status
└── Fallback: On communication failure, system defaults to 0
```

### 4.3 Schedule Execution

```
FR-03: Schedule Executor
├── Input: Schedule from M03 (15-min resolution)
├── Pre-execution (T-5 min):
│   ├── Validate asset availability
│   ├── Check SOC compatibility
│   └── Calculate setpoint sequence
├── Execution (at period start):
│   ├── Send setpoint to asset
│   ├── Monitor response
│   ├── Log actual vs target
│   └── Alert on significant deviation (>10%)
├── Post-execution:
│   ├── Calculate delivered energy
│   ├── Compare to scheduled
│   └── Report to M10
└── Override: Manual setpoint takes priority
```

### 4.4 Flexibility Calculation

```
FR-04: Real-Time Flexibility
├── For each asset:
│   ├── Current power: P_current (from register)
│   ├── Max charge: PavailableMin (negative, from BMS)
│   ├── Max discharge: PavailableMax (from BMS)
│   ├── Up-regulation: PavailableMax - P_current
│   └── Down-regulation: P_current - PavailableMin
├── Aggregation:
│   ├── Sum across all assets
│   ├── Apply portfolio constraints
│   └── Reserve for schedule commitments
├── Output:
│   ├── Total up-regulation MW
│   ├── Total down-regulation MW
│   └── Duration (based on SOC)
└── Update: Every 15 seconds
```

### 4.5 Solarity Integration

```
FR-05: Solarity Control
├── Connection: ModBus TCP (WAGO controller IP)
├── Schedule Upload:
│   ├── Prepare power profile (Excel format)
│   ├── Upload via API or file transfer
│   ├── Confirm profile loaded
│   └── Monitor execution
├── Real-Time Control:
│   ├── Read current production (per inverter)
│   ├── Read grid meter values
│   ├── Override curtailment if needed
│   └── Track battery mode (charge/discharge)
├── Monitoring:
│   ├── Inverter status
│   ├── DC power/voltage per MPPT
│   ├── AC power per phase
│   └── Battery SOC (if available)
└── Limitations: No direct power setpoint (profile-based only)
```

---

## 5. ESI549 Register Quick Reference

### Control Registers

| Register | Name | Unit | Range | Purpose |
|----------|------|------|-------|---------|
| 1 | ControlWord | bits | 0-31 | Start, reset, trip |
| 2 | Prequest | kW | ±160,000 | Active power setpoint |
| 3 | Qrequest | kVAr | ±80,000 | Reactive power setpoint |
| 4 | PavailableMax | kW | RO | Max discharge |
| 5 | PavailableMin | kW | RO | Max charge |
| 6 | SOC | % | RO | State of charge |
| 7 | SOH | % | RO | State of health |

### Key Status Registers

| Register | Name | Purpose |
|----------|------|---------|
| 407 | InterfaceSwitch | Protection status |
| 411 | Status2DI | Inverter state (0-3) |
| 508 | P | Actual active power (×100 W) |
| 509 | Q | Actual reactive power (×100 VAr) |
| 520 | Ubatt | Battery voltage |

---

## 6. Non-Functional Requirements

### 6.1 Performance

| Metric | Target |
|--------|--------|
| Command latency | < 5 seconds end-to-end |
| Polling frequency | 1 Hz (ESI549) |
| Dashboard update | < 3 seconds |
| Historical query | < 2 seconds (1 day) |

### 6.2 Reliability

| Metric | Target |
|--------|--------|
| Communication uptime | 99.5% |
| Command success rate | 99.9% |
| Failsafe activation | 100% on comm loss |

### 6.3 Safety

- All commands validated against limits
- Watchdog timeout (10s) enforced
- Protection flags cause immediate response
- Manual override always available

---

## 7. Integration Points

### 7.1 Inbound

| Source | Protocol | Data | Frequency |
|--------|----------|------|-----------|
| M03 Scheduling | Internal API | Asset schedules | Per period |
| M09 Balancing | Internal API | Activation commands | Real-time |
| Operator | Web UI | Manual setpoints | On-demand |

### 7.2 Outbound

| Target | Protocol | Data | Frequency |
|--------|----------|------|-----------|
| ESI549 | ModBus RTU | Setpoints, commands | 1 Hz |
| Solarity | ModBus TCP | Profiles, queries | On-demand |
| M01 Metering Data | Internal API | Meter data | 1-min |
| M09 Balancing | Internal API | Flexibility | 15 sec |
| M10 Reporting | Internal API | Performance data | On-demand |

---

## 8. Data Model (Summary)

```
Asset
├── id: UUID
├── name: String
├── type: Enum (bess, pv, hybrid)
├── location: String
├── entity_id: FK → Entity
├── pod_id: FK → POD
├── capacity_mw: Decimal
├── storage_mwh: Decimal (for BESS)
├── controller_type: Enum (esi549, solarity, other)
├── connection_config: JSON (IP, port, address)
├── status: Enum (online, offline, fault, maintenance)
└── created_at, updated_at

AssetState (time-series)
├── id: UUID
├── asset_id: FK → Asset
├── timestamp: DateTime
├── power_mw: Decimal
├── reactive_mvar: Decimal
├── soc_percent: Decimal
├── status_flags: Integer
├── error_code: Integer
├── temperatures: JSON
└── raw_registers: JSON

AssetCommand
├── id: UUID
├── asset_id: FK → Asset
├── command_type: Enum (setpoint, start, stop, reset)
├── target_power_mw: Decimal
├── source: Enum (schedule, manual, balancing)
├── source_id: UUID
├── sent_at: DateTime
├── acknowledged_at: DateTime
├── result: Enum (success, failed, timeout)
└── error_message: String

AssetSchedule
├── id: UUID
├── asset_id: FK → Asset
├── schedule_id: FK → Schedule
├── period_start: DateTime
├── period_end: DateTime
├── target_power_mw: Decimal
├── executed_power_mw: Decimal
├── deviation_mw: Decimal
└── status: Enum (pending, executing, completed, failed)
```

---

## 9. User Stories

| ID | Story | Acceptance Criteria |
|----|-------|---------------------|
| US-01 | As an operator, I want to see real-time status of all BESS | Dashboard with P, SOC, status |
| US-02 | As an operator, I want to manually set BESS power | Override form with limits |
| US-03 | As an operator, I want to see schedule vs actual | Comparison chart |
| US-04 | As an operator, I want alerts on communication failures | Notification within 1 min |
| US-05 | As a scheduler, I want to see available flexibility | Aggregated up/down capacity |

---

## 10. Safety & Compliance

### 10.1 Grid Protection (MSZ 50549)

The ESI549 handles grid protection independently:
- Voltage protection (under/over)
- Frequency protection (under/over)
- Island detection

Module must:
- Monitor IFPflags for trip conditions
- Stop sending setpoints during trip
- Log all protection events
- Allow only compliant restart (after observation period)

### 10.2 Battery Protection

BMS-enforced limits:
- SOC-dependent power limits
- Temperature limits
- Cell voltage limits

Module must:
- Never exceed PavailableMax/Min
- Monitor BMS error flags
- Stop on BMS fault

---

## 11. Open Questions

1. [ ] How many BESS units will be controlled initially?
2. [ ] What is the network topology (RUT956 gateway config)?
3. [ ] Are there existing ModBus polling systems to integrate with?
4. [ ] What is the required schedule resolution (15-min or less)?
5. [ ] Will Solarity be replaced or integrated?
6. [ ] What are the ramping requirements for grid services?


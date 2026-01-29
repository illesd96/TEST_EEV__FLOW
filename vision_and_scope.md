# Project Vision & Scope

**Project Name**: EEV Energy Trading & Risk Management Platform  
**Document Version**: 1.1  
**Last Updated**: December 29, 2025  
**Status**: Draft - Updated with Dec 29 meeting decisions

---

## Executive Summary

EEV is building an integrated **Energy Trading and Risk Management (ETRM)** platform to replace manual Excel-based workflows and 3rd-party systems at CYEB with an automated system. The platform will manage the full lifecycle of energy trading operations, from data collection through settlement, while preparing CYEB for participation in the **MAVIR balancing market** by 2027.

---

## Business Context

### Current State

| Area | Current Approach | Problems |
|------|------------------|----------|
| **Trade Management** | Excel spreadsheets | Manual errors, no audit trail |
| **Scheduling** | Manual MAVIR uploads | Time-consuming, error-prone |
| **Measurements** | FT manual downloads | Delayed data, reconciliation issues |
| **Forecasting** | Ad-hoc calculations | Inconsistent methodology |
| **Reporting** | VBA/SQL scripts | Hard to maintain, slow |
| **Balancing** | DM Lab (external) | No direct control, limited insight |

### Strategic Drivers

1. **Operational Efficiency** - Reduce manual work, minimize errors
2. **Market Participation** - Enable direct MAVIR balancing market access
3. **Scalability** - Support growing portfolio (AFK, new assets)
4. **Compliance** - Meet regulatory requirements, audit readiness
5. **Competitive Advantage** - Faster decisions, better optimization

---

## Project Vision

> *"To build an integrated energy trading platform that automates operations, provides real-time visibility, and enables CYEB to participate directly in Hungarian balancing markets."*

### Vision Statement

By December 2026, EEV will operate a modern ETRM platform for CYEB that:

- **Automates** data collection, trade management, and MAVIR submissions
- **Integrates** with external systems (FT, HUPX, MAVIR, Solarity)
- **Provides** real-time visibility into positions, P&L, and risk
- **Enables** direct participation in aFRR/mFRR balancing markets
- **Scales** to support portfolio growth and new business lines

---

## Project Scope

### In Scope

| Module | Description | Priority |
|--------|-------------|----------|
| **M01** | Metering Data - Automated data collection | High |
| **M02** | Trade Register - Deal management & positions | High |
| **M03** | Scheduling - MAVIR schedule generation | High |
| **M04** | Market Data - Price & forecast data | High |
| **M05** | Forecasting - Consumption/generation forecasts | Medium |
| **M06** | AFK Management - Community portfolio | Medium |
| **M07** | Asset Control - BESS/PV control (**replaces Solarity**) | Medium |
| **M08** | Intraday Trading - HUPX ID15 automation | Medium |
| **M09** | Balancing Aggregator - MAVIR aFRR/mFRR | High |
| **M10** | Reporting - Operational & financial reports | Medium |
| **M11** | DAM Trading - HUPX Day-Ahead trading | Medium |
| **M12** | Portfolio Optimization - Central decision engine | Medium |

### Out of Scope (Initial Release)

| Item | Reason | Future Consideration |
|------|--------|---------------------|
| **ERP Integration** | Separate project | Phase 5+ (Számláz.hu integration exists) |
| **Customer Billing** | CSPE handles | Future API |
| **Quoting Module** | Competitive advantage | v3.0 - **NOT shared** with other clients |
| **Gas Trading** | Different market | v3.0 - Similar structure, daily resolution |
| **Cross-Commodity** | Requires gas module | v3.0+ - After gas implemented |
| **Border Capacity** | Via intermediaries now | When direct JAO access achieved |
| **Mobile App** | Web-first approach | After Phase 4 |

### Boundaries

```
                    IN SCOPE
    ┌───────────────────────────────────────────┐
    │                                           │
    │   Trading ─► Scheduling ─► Settlement     │
    │      │                          │         │
    │      ▼                          ▼         │
    │   Positions      Reports     Payments     │
    │                                           │
    └───────────────────────────────────────────┘
                        │
                        ▼
              ┌─────────────────┐
              │  External APIs  │
              │ MAVIR, HUPX,    │
              │ FT, ModBus      │
              └─────────────────┘
```

---

## Delivery Model (Dec 29, 2025)

### Software as a Service (SaaS)

Based on Dec 29 meeting, the system will be delivered as **SaaS**:

| Aspect | Decision | Rationale |
|--------|----------|-----------|
| **Delivery** | SaaS, not boxed product | Industry standard (Navit, DM Lab, Techno Control) |
| **Architecture** | Modular | Some clients may not need all modules |
| **Multi-tenant** | Yes | Support multiple companies per client |
| **Quoting module** | NOT shared | Competitive advantage - never deployed to other clients |

### Multi-Company Support

> ⚠️ **Critical**: System must support multiple companies from day one.

| Requirement | Details |
|-------------|---------|
| **Companies per client** | At least 2-3 (e.g., Feljébb group) |
| **User access** | Different views/permissions per company |
| **Balance groups** | Multiple balance groups per client |
| **Reporting** | Company-specific P&L and reports |

---

## Success Criteria

### Quantitative Metrics

| Metric | Current | Target | Measurement |
|--------|---------|--------|-------------|
| **Manual data entry time** | 4 hrs/day | < 30 min/day | Time tracking |
| **Schedule submission errors** | 5%/month | < 0.5%/month | MAVIR rejections |
| **Data availability delay** | D+2 | D+1 08:00 | System logs |
| **Position calculation time** | 2 hours | < 5 minutes | System metrics |
| **Report generation time** | 1 day | < 1 hour | System metrics |

### Qualitative Goals

| Goal | Success Indicator |
|------|-------------------|
| **User Adoption** | Trading team uses system daily |
| **Data Trust** | No manual reconciliation needed |
| **Audit Ready** | Complete trade history with timestamps |
| **MAVIR Qualification** | Passed balancing market tests |

### Critical Milestones

| Date | Milestone | Success Criteria |
|------|-----------|------------------|
| **Jun 2026** | Phase 1 Complete | Core ETRM operational, daily use |
| **Dec 2026** | Phase 2 Complete | Forecasting + AFK + Reporting live |
| **Jun 2027** | Phase 3 Complete | Asset control + Intraday trading |
| **Dec 2027** | Phase 4 Complete | MAVIR certified, tender ready |

---

## Assumptions

### Business Assumptions

| # | Assumption | Risk if False |
|---|------------|---------------|
| A1 | EEV has valid trading licenses | Cannot operate |
| A2 | Balance group membership continues | Core function blocked |
| A3 | Domain expert (Kornél) available | Knowledge gaps |
| A4 | Current Excel workflows documented | Requirements incomplete |
| A5 | Portfolio size grows moderately | Scaling issues |

### Technical Assumptions

| # | Assumption | Risk if False |
|---|------------|---------------|
| T1 | FT API access obtainable | M01 blocked |
| T2 | MAVIR allows API schedule submission | Manual fallback needed |
| T3 | Solarity can be extended/replaced | Asset control limited |
| T4 | Azure cloud acceptable | On-premise redesign |
| T5 | Montel/NAPSYS APIs available | Manual data entry |

---

## Constraints

### Time Constraints

| Constraint | Impact |
|------------|--------|
| **Dec 2026 MAVIR deadline** | Cannot extend balancing timeline |
| **Annual tender cycle** | Miss 2027 = wait until 2028 |
| **Regulatory deadlines** | D-1 11:00 schedule submissions |

### Resource Constraints

| Constraint | Impact |
|------------|--------|
| **Small development team** | Phased delivery essential |
| **Limited domain experts** | Kornél is critical resource |
| **No dedicated QA** | Developers must test |

### Technical Constraints

| Constraint | Impact |
|------------|--------|
| **DM Lab dependency** | Must integrate or replace |
| **ESI549 protocol** | Fixed MAVIR requirement |
| **15-min data resolution** | Storage and processing volume |

### Regulatory Constraints

| Constraint | Source |
|------------|--------|
| **VET compliance** | 2007. évi LXXXVI. törvény |
| **KSZ rules** | Commercial operating rules |
| **MAVIR qualification** | Technical requirements |
| **Data retention** | 5 years minimum |

---

## Dependencies

### External Dependencies

| Dependency | Owner | Risk Level |
|------------|-------|------------|
| FT API access | MAVIR/DSO | High |
| HUPX membership | HUPX | Medium |
| MAVIR portal access | MAVIR | Medium |
| Montel subscription | Montel | Low |
| Solarity documentation | Solarity | Medium |
| DM Lab cooperation | DM Lab | High |

### Internal Dependencies

| Dependency | Owner | Risk Level |
|------------|-------|------------|
| Domain knowledge transfer | Kornél | High |
| Current workflow documentation | Trading team | Medium |
| Infrastructure setup | IT | Medium |
| User acceptance testing | Trading team | Medium |

---

## Stakeholders

See [stakeholders.md](./stakeholders.md) for detailed stakeholder analysis.

### Key Stakeholders

| Role | Interest | Influence |
|------|----------|-----------|
| **Owner (Marci)** | Strategic success | High |
| **Domain Expert (Kornél)** | Business accuracy | High |
| **Trading Team** | Daily usability | High |
| **IT/Operations** | Supportability | Medium |
| **MAVIR** | Compliance | External |

---

## Related Documents

- [Stakeholders](./stakeholders.md)
- [Non-Functional Requirements](./non_functional_requirements.md)
- [Risk Register](./risk_register.md)
- [Architecture Decisions](./architecture_decisions.md)
- [Timeline](../_meta/timeline.md)


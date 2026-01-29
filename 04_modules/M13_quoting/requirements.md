# M13 - Quoting (Consumer Pricing)

> **Module ID**: M13  
> **Name**: Quoting / Consumer Pricing  
> **Priority**: P4 (v3.0)  
> **Phase**: Future  
> **Status**: 📋 Requirements (Placeholder)  
> **Created**: December 29, 2025

---

## ⚠️ CRITICAL: Confidential Module

> **This module will NEVER be shared with other clients.**  
> Quoting/pricing is a key competitive advantage for EEV.

From Dec 29, 2025 meeting (Kornél):
> "Na ez az a modul modul lesz, amit nem adunk ki."  
> (This is the module we won't give out.)

---

## Overview

### Purpose
Calculate and generate consumer pricing/quotes for potential and existing customers. This module determines energy costs, margins, and final pricing for different customer segments and contract types.

### Scope
| In Scope | Out of Scope |
|----------|--------------|
| Consumer price calculation | Contract management |
| Cost component analysis | Invoice generation |
| Quote generation | Payment processing |
| Margin calculation | Customer CRM |
| Standard product pricing | Retail operations |
| Custom pricing (via Excel) | |

---

## Business Requirements (Preliminary)

### BR-1: Standard Products
| ID | Requirement | Priority |
|----|-------------|----------|
| BR-1.1 | Support 6-8 standard product types | Must |
| BR-1.2 | Calculate pricing for each product type | Must |
| BR-1.3 | Include all cost components | Must |
| BR-1.4 | Apply appropriate margins | Must |

### BR-2: Cost Components
| ID | Requirement | Priority |
|----|-------------|----------|
| BR-2.1 | Include wholesale energy cost | Must |
| BR-2.2 | Include network/system fees | Must |
| BR-2.3 | Include regulatory charges | Must |
| BR-2.4 | Include margin/markup | Must |
| BR-2.5 | Support different tariff structures | Should |

### BR-3: Custom Pricing
| ID | Requirement | Priority |
|----|-------------|----------|
| BR-3.1 | Support custom pricing via Excel export | Must |
| BR-3.2 | Allow manual adjustments | Must |
| BR-3.3 | Track pricing history | Should |

---

## Key Inputs

| Source | Data | Purpose |
|--------|------|---------|
| M04 Market Data | Forward curves, prices | Base cost |
| M05 Forecasting | Load profiles | Volume estimation |
| M01 Metering Data | Historical consumption | Profile analysis |
| Regulatory | System fees, taxes | Cost components |

---

## Integration with Excel

From Dec 29 meeting:
> "Mert mert hogy azt nem fogod dekódolni a hónapokon keresztül, mert az egyedi dolgokat nem fogod tudni benne megcsinálni."

Excel will remain essential for custom/unique pricing scenarios that cannot be coded into standard product templates.

---

## Open Questions

| # | Question | Status |
|---|----------|--------|
| 1 | What are the 6-8 standard product types? | ⏳ Pending |
| 2 | What cost components are included? | ⏳ Pending |
| 3 | How are margins determined? | ⏳ Pending |
| 4 | What regulatory fees apply? | ⏳ Pending |

---

## Timeline

**Target**: v3.0 (2027+)

This module is explicitly listed as future scope and will be developed after core trading/balancing modules are complete.

---

## Related Documents

- [M04 Market Data](../M04_market_data/requirements.md)
- [M05 Forecasting](../M05_forecasting/requirements.md)
- [Vision & Scope - Future Modules](../../01_project/vision_and_scope.md)


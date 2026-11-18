# 🗺️ Roadmap

[![Status](https://img.shields.io/badge/Status-proposed_direction-6E7781?style=flat-square)](#-what-this-is)
[![Dates](https://img.shields.io/badge/Dates-none_committed-B60205?style=flat-square)](#-what-this-is)
[![Planning snapshot](https://img.shields.io/badge/Planning_snapshot-4_Nov_2026-483698?style=flat-square)](https://github.com/danielep71/K-Risk-Engines/blob/main/docs/ROADMAP.md)

## 📌 What this is

A **proposed direction**, not a delivery schedule. Candidate names are working names; they are not statements that repositories or implementations exist. Nothing here authorises an engine release or claims regulatory compliance, and each engine's own repository keeps its own roadmap.

## 📍 Starting point

The portfolio covers nine engines in four areas.

| Area | Existing engines | Complementary direction |
| --- | --- | --- |
| 🏦 Counterparty credit risk | K-SACCR · K-SFTs | Collateral and margin analysis |
| 📉 Market and CVA risk | K-FRTB-SA · K-FRTB-SSA · K-CVA | Management risk measures and valuation uncertainty |
| 🧮 Banking book | K-IRRBB NMDs · K-IRRBB Prepayment Models | Portfolio EVE/NII measurement and CSRBB |
| 💧 Liquidity | K-LCR · K-NSFR | Dynamic cash-flow stress and survival horizon |

These are scope descriptions, not implementation-status claims; see [status and evidence](Status-and-Evidence).

## 🎯 Recommended sequence

| # | Candidate | Idea |
| --- | --- | --- |
| 1️⃣ | **K-IRRBB-EVE-NII** | Connect contractual and behavioural cash flows to portfolio economic-value and earnings measures |
| 2️⃣ | **K-Prudent-Valuation** | Transparent IPV and AVA calculations with traceable assumptions and reconciliation |
| 3️⃣ | **K-Liquidity-Stress** | A dynamic view of cash shortages and buffer exhaustion alongside LCR and NSFR |
| 4️⃣ | **Further candidates** | Chosen by user demand, input-data availability, reuse potential and access to independent validation evidence |

- 🧱 Build a small **shared reconciliation capability** alongside the first engine.
- 🚦 Avoid starting every candidate at once.
- 🎓 **K-PD-Calibration** is a narrower alternative starting point when credit modelling and education take priority.
- 🔬 Each activated project needs a scoped specification and its own milestones.

## 🧭 Before a candidate starts

Decide whether it belongs in an **existing engine**, a **shared module** or a **new repository**, after reviewing the existing roadmaps. That decision, and any new listing in the portfolio, follows the [governance rules](Governance-and-Releases) for inclusion and status.

📎 Full text: [`docs/ROADMAP.md`](https://github.com/danielep71/K-Risk-Engines/blob/main/docs/ROADMAP.md)

➡️ Next: [portfolio](Portfolio) · [contributing and reporting](Contributing-and-Reporting)

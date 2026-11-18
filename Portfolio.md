# 🗂️ Portfolio

[![Engines](https://img.shields.io/badge/Engines-9-1f3a5f?style=flat-square)](#-all-engines)
[![Areas](https://img.shields.io/badge/Risk_areas-4-483698?style=flat-square)](#-all-engines)
[![Status](https://img.shields.io/badge/Status-snapshots_not_certification-B60205?style=flat-square)](Status-and-Evidence)
[![Refresh](https://img.shields.io/github/actions/workflow/status/danielep71/K-Risk-Engines/portfolio-refresh.yml?branch=main&style=flat-square&label=portfolio%20refresh)](https://github.com/danielep71/K-Risk-Engines/actions/workflows/portfolio-refresh.yml)

The hub lists nine independent engines in four risk areas. Each one lives in its own repository with its own licence, methodology, tests, issues and releases. The hub contains presentation and portfolio documentation, not calculation code.

> 📌 Status is deliberately **not** repeated on this page, because it changes. The generated [status evidence report](https://github.com/danielep71/K-Risk-Engines/blob/main/docs/PORTFOLIO_STATUS.md) and each engine's own repository are the places to read it.

## 🏦 Counterparty credit risk

| Engine | Purpose | Links |
| --- | --- | --- |
| 🧩 **K-SACCR** | SA-CCR calculation and reconciliation | [Repository](https://github.com/danielep71/K-SACCR) · [Website](https://danielep71.github.io/K-SACCR/) · [Status](https://github.com/danielep71/K-Risk-Engines/blob/main/docs/PORTFOLIO_STATUS.md#saccr) |
| 🧩 **K-SFTs** | Counterparty credit risk for securities financing transactions | [Repository](https://github.com/danielep71/K-SFTs) · [Website](https://danielep71.github.io/K-SFTs/) · [Status](https://github.com/danielep71/K-Risk-Engines/blob/main/docs/PORTFOLIO_STATUS.md#sfts) |

## 📉 Market and CVA risk

| Engine | Purpose | Links |
| --- | --- | --- |
| 🧩 **K-FRTB-SA** | Standardised market-risk aggregation | [Repository](https://github.com/danielep71/K-FRTB-ASA) · [Website](https://danielep71.github.io/K-FRTB-ASA/) · [Status](https://github.com/danielep71/K-Risk-Engines/blob/main/docs/PORTFOLIO_STATUS.md#frtb) |
| 🧩 **K-FRTB-SSA** | Simplified standardised market-risk capital (MAR40) | [Repository](https://github.com/danielep71/K-FRTB-SSA) · [Website](https://danielep71.github.io/K-FRTB-SSA/) · [Status](https://github.com/danielep71/K-Risk-Engines/blob/main/docs/PORTFOLIO_STATUS.md#ssa) |
| 🧩 **K-CVA** | Regulatory CVA risk capital (BA-CVA, then SA-CVA) | [Repository](https://github.com/danielep71/K-CVA) · [Status](https://github.com/danielep71/K-Risk-Engines/blob/main/docs/PORTFOLIO_STATUS.md#cva) |

> ℹ️ The K-FRTB-SA engine's repository is named `K-FRTB-ASA`; the portfolio displays it as K-FRTB-SA.

## 🧮 Interest rate risk in the banking book

| Engine | Purpose | Links |
| --- | --- | --- |
| 🧩 **K-IRRBB NMDs** | Non-maturity deposit behavioural modelling | [Repository](https://github.com/danielep71/K-IRRBB-NMDs) · [Status](https://github.com/danielep71/K-Risk-Engines/blob/main/docs/PORTFOLIO_STATUS.md#nmd) |
| 🧩 **K-IRRBB Prepayment Models** | Behavioural loan prepayment modelling | [Repository](https://github.com/danielep71/K-IRRBB-Prepayment_Models) · [Status](https://github.com/danielep71/K-Risk-Engines/blob/main/docs/PORTFOLIO_STATUS.md#prepayment) |

## 💧 Liquidity risk

| Engine | Purpose | Links |
| --- | --- | --- |
| 🧩 **K-LCR** | Liquidity Coverage Ratio (EU and Basel profiles) | [Repository](https://github.com/danielep71/K-LCR) · [Website](https://danielep71.github.io/K-LCR/) · [Status](https://github.com/danielep71/K-Risk-Engines/blob/main/docs/PORTFOLIO_STATUS.md#lcr) |
| 🧩 **K-NSFR** | Net Stable Funding Ratio (EU CRR standard profile) | [Repository](https://github.com/danielep71/K-NSFR) · [Status](https://github.com/danielep71/K-Risk-Engines/blob/main/docs/PORTFOLIO_STATUS.md#nsfr) |

## 📌 How the portfolio is built

- 🎯 **One purpose each.** An engine is listed when its risk-management purpose fits the portfolio, its scope and ownership are clear, and its status can be stated honestly.
- 🔗 **One source of truth.** The engine repository is authoritative; the hub only quotes it, with pinned source links.
- 📜 **Separate licences.** Each linked engine is licensed in its own repository; the hub's code and documentation are under MPL-2.0.

➡️ Next: [how the engines fit together](Risk-Frameworks) · [how to read status](Status-and-Evidence)

# 🏛️ Risk frameworks

[![Type](https://img.shields.io/badge/Type-method_maps-483698?style=flat-square)](#-reading-the-diagrams)
[![Areas](https://img.shields.io/badge/Risk_areas-4-1f3a5f?style=flat-square)](Portfolio)
[![Claim](https://img.shields.io/badge/Certifies-nothing-B60205?style=flat-square)](#-reading-the-diagrams)

Each risk area has a method map showing how the portfolio's engines fit the regulatory framework around them. The diagrams are the hub's own; the editable SVG and a high-resolution PNG are in the repository's [`assets/`](https://github.com/danielep71/K-Risk-Engines/tree/main/assets) folder.

## ⚠️ Reading the diagrams

These are **architecture and method maps**. They do not certify implemented functionality, and they do not state the scope of any engine. An engine's own repository is the source for its scope and status.

---

## 🏦 Counterparty credit risk

K-SACCR produces the exposure value of derivatives and K-SFTs that of securities financing transactions (step 1). The ordinary and CCP capital branches and their aggregation follow (steps 2 to 4). K-CVA covers CVA risk, a separate market-risk requirement, shown as a memo item.

[![Counterparty credit risk from exposures to capital requirements](https://raw.githubusercontent.com/danielep71/K-Risk-Engines/main/assets/CCR_framework.png)](https://raw.githubusercontent.com/danielep71/K-Risk-Engines/main/assets/CCR_framework.png)

🧩 Engines: [K-SACCR](https://github.com/danielep71/K-SACCR) · [K-SFTs](https://github.com/danielep71/K-SFTs)

## 📉 Market risk and CVA risk

Market risk and CVA risk are two separate capital requirements, each with its own approaches. K-FRTB-SA addresses the standardised approach and K-FRTB-SSA its simplified standardised approach (MAR40) for eligible banks; K-CVA addresses CVA risk. The map shows both frameworks and the earlier Basel rules they replace, without project names; it does not draw the simplified standardised approach.

[![Market risk and CVA risk as two separate capital requirements](https://raw.githubusercontent.com/danielep71/K-Risk-Engines/main/assets/Market_risk_framework.png)](https://raw.githubusercontent.com/danielep71/K-Risk-Engines/main/assets/Market_risk_framework.png)

🧩 Engines: [K-FRTB-SA](https://github.com/danielep71/K-FRTB-ASA) · [K-FRTB-SSA](https://github.com/danielep71/K-FRTB-SSA) · [K-CVA](https://github.com/danielep71/K-CVA)

## 🧮 Interest rate risk in the banking book

IRRBB is a Pillar 2 risk, without a Pillar 1 capital requirement. The two engines address the behavioural assumptions, non-maturity deposits and loan prepayments, that feed the economic value and earnings measures and the supervisory outlier tests.

[![Interest rate risk in the banking book from behavioural cash flows to supervisory measures](https://raw.githubusercontent.com/danielep71/K-Risk-Engines/main/assets/IRRBB_framework.png)](https://raw.githubusercontent.com/danielep71/K-Risk-Engines/main/assets/IRRBB_framework.png)

🧩 Engines: [K-IRRBB NMDs](https://github.com/danielep71/K-IRRBB-NMDs) · [K-IRRBB Prepayment Models](https://github.com/danielep71/K-IRRBB-Prepayment_Models)

## 💧 Liquidity risk

Liquidity risk is the risk that a bank cannot meet its obligations as they fall due. The Liquidity Coverage Ratio compares the stock of high-quality liquid assets with the net cash outflows of a 30-day stress period, under separate EU and Basel profiles. The Net Stable Funding Ratio compares available with required stable funding over a one-year horizon, starting with the EU CRR standard profile.

[![Liquidity risk as two minimum ratios: the LCR over a 30-day stress and the NSFR over one year](https://raw.githubusercontent.com/danielep71/K-Risk-Engines/main/assets/Liquidity_framework.png)](https://raw.githubusercontent.com/danielep71/K-Risk-Engines/main/assets/Liquidity_framework.png)

🧩 Engines: [K-LCR](https://github.com/danielep71/K-LCR) · [K-NSFR](https://github.com/danielep71/K-NSFR)

---

## 📎 Reference poster

The counterparty credit risk reference poster, *Counterparty credit risk at a glance* (A0, status 30 October 2026), is in the [documentation portal](https://danielep71.github.io/K-Risk-Engines/documentation/).

➡️ Next: [portfolio](Portfolio) · [review approach](Review-Approach)

# 📖 Documentation portal

[![Portal](https://img.shields.io/badge/Portal-live-2ea44f?style=flat-square&logo=github&logoColor=white)](https://danielep71.github.io/K-Risk-Engines/documentation/)
[![Built with](https://img.shields.io/badge/Built_with-Zensical-483698?style=flat-square)](https://zensical.org/)
[![Published by](https://img.shields.io/badge/Published_by-GitHub_Actions-0078D6?style=flat-square&logo=githubactions&logoColor=white)](https://github.com/danielep71/K-Risk-Engines/actions/workflows/document-portal.yml)
[![Search](https://img.shields.io/badge/Search-internal-1f3a5f?style=flat-square)](https://danielep71.github.io/K-Risk-Engines/documentation/)

The documentation portal is a single searchable place for the methodology, validation, Excel evidence and limitations documents of the portfolio's engines, plus the counterparty credit risk reference poster.

👉 **[Open the portal](https://danielep71.github.io/K-Risk-Engines/documentation/)**

## 🗂️ What is in it

| | Section | Content |
| --- | --- | --- |
| 🏦 | Counterparty credit risk | K-SACCR and K-SFTs documents, and the CCR reference poster |
| 📉 | Market risk | K-FRTB-SA, K-FRTB-SSA and K-CVA documents |
| 🧮 | Banking book | K-IRRBB NMDs and K-IRRBB Prepayment Models documents |
| 💧 | Liquidity | K-LCR and K-NSFR documents |

Each engine has a gateway page that points to its documents with their provenance.

## 🔒 How trust is kept

- 📍 **Source-owned.** Every document is the engine repository's own Markdown. The hub copies nothing by hand and writes none of the methodology.
- 📌 **Audited commits.** Documents are taken at pinned commits, each with a content digest recorded in the portal's source map.
- 🧪 **Checked.** Automated checks cover links and stale references, and the source digests can be verified online against the engine repositories.
- ♻️ **Rebuilt, not edited.** The portal is generated at deployment from the hub's sources; a manual run can publish a Material for MkDocs candidate instead of the Zensical one.

## 🛠️ How it is published

The `Document portal` workflow compares the candidate builds on every pull request. Its `deploy` job publishes the complete site, the unchanged website plus the portal under `/documentation/`, from `main` only, with GitHub Pages set to publish through GitHub Actions. After each deployment it checks the live pages.

## ⚠️ Limits

- 📜 The portal presents documents; it does not review, endorse or validate them.
- 🧭 A document is as current as the commit it was taken at. The engine repository is authoritative for newer changes.

📎 Technical detail: [portal document](https://github.com/danielep71/K-Risk-Engines/blob/main/docs/DOCUMENT_PORTAL_PILOT.md).

➡️ Next: [review approach](Review-Approach) · [status and evidence](Status-and-Evidence)

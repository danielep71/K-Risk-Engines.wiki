# 📊 Status and evidence

[![Refresh](https://img.shields.io/github/actions/workflow/status/danielep71/K-Risk-Engines/portfolio-refresh.yml?branch=main&style=flat-square&label=portfolio%20refresh)](https://github.com/danielep71/K-Risk-Engines/actions/workflows/portfolio-refresh.yml)
[![Schedule](https://img.shields.io/badge/Schedule-07:00_Europe%2FRome-1f3a5f?style=flat-square)](https://github.com/danielep71/K-Risk-Engines/blob/main/docs/PORTFOLIO_AUTOMATION.md)
[![Kind](https://img.shields.io/badge/Kind-snapshot,_not_live-6E7781?style=flat-square)](#-a-snapshot-not-a-dashboard)
[![Meaning](https://img.shields.io/badge/Status-availability,_not_certification-B60205?style=flat-square)](#-what-a-status-means)

The hub shows, for each engine, what the engine's **own** sources say about its state: its status passage, its latest published release and its last closed milestone. This page explains how to read that.

## 🏷️ What a status means

| Status | Meaning |
| --- | --- |
| 🗓️ **Planned** | Intended scope only; no implementation is represented as available |
| 🛠️ **In development** | Implementation work is underway; the repository is linked and what exists and what remains is described |
| 🧪 **Prototype** | An exploratory implementation exists with a documented scope and limitations; material gaps in execution or validation evidence are stated |
| 📦 **Released** | A published release or distributed artifact is identifiable in the engine's own repository |

> ⚠️ These labels describe **availability and development state, not a certification scale**. A released engine can still have significant limitations, and release availability does not establish independent validation, regulatory compliance or production readiness. Status is never inferred from a roadmap, a milestone closure, a badge or a passing static check.

## 📸 A snapshot, not a dashboard

- 🕖 A daily workflow reads each engine repository's default-branch README, selected evidence documents, published stable releases and milestones, and **proposes** the update as a pull request.
- 👀 It is reviewed and merged by hand; the proposal is never merged automatically.
- 🔗 Every quoted passage links to the **pinned commit** it came from, with a content SHA-256, so the captured evidence can be re-checked.
- 📝 Status passages are quoted in full (formatting removed), not generated or paraphrased by a language model.
- 🧭 The last closed milestone is chosen by its closing date, not by version number, issue count or last modification.
- 🕰️ If a snapshot is stale, **the engine repository is authoritative**.

## 🔎 Where to read it

| | Resource |
| --- | --- |
| 📋 | [Portfolio table](https://github.com/danielep71/K-Risk-Engines#explore-the-portfolio) in the README |
| 🧾 | [Full status evidence report](https://github.com/danielep71/K-Risk-Engines/blob/main/docs/PORTFOLIO_STATUS.md) with sources and milestones |
| 🌐 | [Website](https://danielep71.github.io/K-Risk-Engines/) status cards |
| ⚙️ | [How the refresh works](https://github.com/danielep71/K-Risk-Engines/blob/main/docs/PORTFOLIO_AUTOMATION.md) |

## 🧐 Reading a milestone

Milestones are shown for **tracking only**. A closed milestone means its issues were closed; it does not mean the delivered work was validated. A milestone that an engine repository later deletes stays in the report as a dated historical snapshot, without a link.

➡️ Next: [review approach](Review-Approach) · [automation and quality](Automation-and-Quality)

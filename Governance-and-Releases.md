# 🏷️ Governance and releases

[![Governance](https://img.shields.io/badge/Governance-GOVERNANCE.md-1f3a5f?style=flat-square)](https://github.com/danielep71/K-Risk-Engines/blob/main/GOVERNANCE.md)
[![Release](https://img.shields.io/github/v/release/danielep71/K-Risk-Engines?style=flat-square&label=latest%20release&color=2ea44f)](https://github.com/danielep71/K-Risk-Engines/releases/latest)
[![Changelog](https://img.shields.io/badge/Changelog-Keep_a_Changelog-E05735?style=flat-square)](https://github.com/danielep71/K-Risk-Engines/blob/main/CHANGELOG.md)
[![SemVer](https://img.shields.io/badge/Versioning-SemVer_2.0.0-3F4551?style=flat-square)](https://semver.org/spec/v2.0.0.html)
[![Priorities](https://img.shields.io/badge/Priorities-P1_·_P2_·_P3-D93F0B?style=flat-square)](https://github.com/danielep71/K-Risk-Engines/labels)

How the hub is run: who owns what, how a change travels from an issue to the published website, and how a release is made. [`GOVERNANCE.md`](https://github.com/danielep71/K-Risk-Engines/blob/main/GOVERNANCE.md) is the authoritative text; this page is a guided tour.

## 👤 Ownership and scope

| | Owner of | Where |
| --- | --- | --- |
| 🧭 **The hub** | Presentation, navigation, portfolio documentation, automation | This repository |
| 🧩 **Each engine** | Methodology, implementation, validation evidence, issues, licences and releases | Its own repository |

A hub change never authorises a change or a release in an engine repository.

## 🌿 Branches

| Branch | Role |
| --- | --- |
| 🟢 `main` | Published hub source; GitHub Pages deploys from it. Changes arrive only through pull requests merged with a merge commit |
| 🔵 `release/1.2.0` (active) | The active release branch: base for task branches and task pull requests, with the **v1.2.0 - Hub maintenance and security** milestone. [`GOVERNANCE.md`](https://github.com/danielep71/K-Risk-Engines/blob/main/GOVERNANCE.md#-branches-and-publication) names which one is active |
| 🏷️ `vX.Y.Z` tags | A published release is identified by its tag (`v1.0.0`, `v1.1.0`); its release branch is deleted after publication |
| 🟡 `fix/…` `docs/…` `ci/…` `test/…` | Short-lived task branches, deleted after merge |
| 🟣 `traffic-history` | Generated repository analytics; never merged anywhere |

## 🔄 How a change travels

1. 📝 An **issue** states the problem, the objective and the acceptance criteria.
2. 🌱 A **task branch** is created from the active release branch.
3. 🔀 A **pull request** targets the active release branch; the checks run on every pull request.
4. 🔎 Every review finding is fixed or answered, and the **final head** is reviewed after the last push.
5. 🧱 It is **squash-merged** into the release branch.
6. 🚀 The release branch is **integrated into `main`** with a merge commit, after explicit approval.
7. 🌐 `main` deploys the website and the documentation portal, and the live pages are checked.

## 🎫 Issues, milestones and priorities

| | Rule |
| --- | --- |
| 🎯 **Milestone** | Every issue has one; release work uses `vX.Y.Z - <title>`. Pull requests carry none, a workflow removes them |
| 🚦 **Priority** | Exactly one of the labels below |
| 📅 **Dates** | A start date and a target end date (Europe/Rome): the start is not after the target, and the target is before the milestone's due date |
| 🔗 **Dependencies** | Each prerequisite named as an issue link or `External condition:`, or `None`; `blocked` applies exactly while one holds |
| ✅ **Closing** | An issue closes only with a Resolution section recording what was done and how it was checked |

| Priority | Meaning |
| --- | --- |
| 🟥 **P1** | Critical release blocker or serious correctness or data risk |
| 🟧 **P2** | Material correctness, robustness or maintainability defect |
| 🟨 **P3** | Non-blocking quality, testing, documentation, setup or technical-debt work |

A read-only workflow, **Issue triage**, checks these rules on every issue and milestone event, and reports circular dependencies between open issues.

## 📦 Releases

Each release is dated by a release commit on its release branch, integrated into `main`, and published as a GitHub Release whose tag sits on the integration commit. Interim integrations leave the changelog under *Unreleased*.

| Version | Date | What it is |
| --- | --- | --- |
| 🛠️ **v1.2.0** · Hub maintenance and security | In progress, due 31 Jan 2027 | The active maintenance queue on `release/1.2.0`; unreleased, and published only if explicitly requested |
| 🏷️ [**v1.1.0**](https://github.com/danielep71/K-Risk-Engines/releases/tag/v1.1.0) · Document Portal | 18 Nov 2026 | The documentation portal, K-FRTB-SSA as ninth engine, stricter quality, security and settings controls, and the daily automation |
| 🏷️ [**v1.0.0**](https://github.com/danielep71/K-Risk-Engines/releases/tag/v1.0.0) · Hub governance | 22 Oct 2026 | First hub release: the website, its documentation and the automation that keeps them current |

> ℹ️ v1.0.1 was never published separately; its work is part of v1.1.0.

Each release's notes record what was **validated** and what was **not validated**.

## 🛡️ Review before merging

- 🤖 An automated code review runs on each pull request; findings are fixed or answered before merge.
- 🧑‍⚖️ Explicit approval is required before anything is integrated into `main`.
- 📋 Each pull request states what was and was not validated.

➡️ Next: [automation and quality](Automation-and-Quality) · [contributing and reporting](Contributing-and-Reporting)

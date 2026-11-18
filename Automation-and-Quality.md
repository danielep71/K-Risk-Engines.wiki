# ⚙️ Automation and quality

[![Website checks](https://img.shields.io/github/actions/workflow/status/danielep71/K-Risk-Engines/website-checks.yml?branch=main&style=flat-square&label=website%20checks)](https://github.com/danielep71/K-Risk-Engines/actions/workflows/website-checks.yml)
[![Document portal](https://img.shields.io/github/actions/workflow/status/danielep71/K-Risk-Engines/document-portal.yml?branch=main&style=flat-square&label=document%20portal)](https://github.com/danielep71/K-Risk-Engines/actions/workflows/document-portal.yml)
[![CodeQL](https://img.shields.io/github/actions/workflow/status/danielep71/K-Risk-Engines/codeql.yml?branch=main&style=flat-square&label=CodeQL)](https://github.com/danielep71/K-Risk-Engines/actions/workflows/codeql.yml)
[![portfolio refresh](https://img.shields.io/github/actions/workflow/status/danielep71/K-Risk-Engines/portfolio-refresh.yml?branch=main&style=flat-square&label=portfolio%20refresh)](https://github.com/danielep71/K-Risk-Engines/actions/workflows/portfolio-refresh.yml)
[![daily traffic export](https://img.shields.io/github/actions/workflow/status/danielep71/K-Risk-Engines/daily-traffic.yml?branch=main&style=flat-square&label=daily%20traffic%20export)](https://github.com/danielep71/K-Risk-Engines/actions/workflows/daily-traffic.yml)

The hub has no calculation code, so its automation is about **keeping presentation honest**: checking links and structure, refreshing status from the sources, publishing the site, and watching security and settings.

## 🧰 What runs

| | Automation | What it does | When |
| --- | --- | --- | --- |
| ✅ | **Website checks** | HTML structure, assets, anchors, Markdown links, optional external links, with tests, plus Ruff, strict mypy and actionlint over the scripts and workflows | Every pull request; pushes to `main` and `release/**`; weekly for external links |
| 📖 | **Document portal** | Builds the portal candidates, compares them, and from `main` only deploys the website plus the portal, then checks the live pages | Every pull request; pushes to `main` |
| 🔬 | **CodeQL** | Security analysis of the workflows, the label scripts and the Python scripts | Pushes, pull requests and weekly |
| 🕖 | **Daily portfolio refresh** | Proposes source-attributed status updates as a pull request opened by a GitHub App | Daily, 07:00 Europe/Rome nominal |
| 📈 | **Daily traffic export** | Stores repository traffic on the `traffic-history` branch and opens an alert issue when views or clones surge, or on a new star, fork or referrer | Daily, 06:17 UTC nominal |
| 🎫 | **Issue triage** | Read-only check of assignee, priority, milestone, start and target dates, dependencies (including cycles between open issues) and labels | Every issue and milestone event |
| 🧾 | **Settings drift** | Read-only check of the documented repository settings with the limited workflow token. A value it cannot read is reported as *not checked*, never as a match, so a partial result is not a verification | Daily, 04:41 UTC, and on demand |
| 🏷️ | **Label sync and drift check** | Keeps the label catalogue in the repository and on GitHub identical; a prune that would remove a label still in use is refused, naming the issues and pull requests that use it | On changes to the catalogue, and scheduled |
| 🧹 | **Keep milestones issue-only** | Removes any milestone set on a pull request | Every pull request |
| 📦 | **Dependabot** | Weekly updates of pinned actions and Python tools, as pull requests to the active release branch; each update is proposed 14 days after its release, and security updates are not delayed | Weekly |

## 🔄 The daily portfolio refresh

The refresh reads each engine's public repository and proposes the changes to the README table, the website status blocks and the status evidence report. It does not write to `main` directly, uses a short-lived GitHub App token so its own checks run without manual approval, and is reviewed before merging. See [status and evidence](Status-and-Evidence).

## 📈 Traffic history

The daily export records GitHub repository traffic: views, visitors and clones. The traffic alert checks out **exactly the history commit** that its collection wrote, so it cannot read a moving branch.

> ℹ️ This tracks repository traffic, **not** visitors to the website. Clone counts include the hub's own CI checkouts and clones made while maintaining it, so they do not measure outside interest.

## 🔐 Security posture

| | Control |
| --- | --- |
| 🔒 | Actions are pinned to full commit SHAs, with explicit permissions and timeouts, and tested for it |
| 🔑 | No long-lived tokens: the export uses a GitHub App installation token that expires within an hour, in a protected environment |
| 🧱 | Rulesets protect `main`, release branches, release tags and `traffic-history` |
| 🛡️ | Secret scanning and CodeQL are enabled; vulnerabilities are reported privately |
| 🧾 | Repository settings are documented as data and verified by a local tool that observes, plans and checks, and never writes Actions settings; a daily read-only workflow checks what its limited token can read |

## 🧪 Quality gates

Before a script or workflow change merges, the required `HTML and links` check runs the hash-locked tools: `ruff check`, `mypy` in strict mode, `actionlint` and the unit tests. The workflow tests require SHA-pinned actions, explicit permissions and timeouts, and one exact version of Node.js and of Python.

📎 Details: [`docs/PORTFOLIO_AUTOMATION.md`](https://github.com/danielep71/K-Risk-Engines/blob/main/docs/PORTFOLIO_AUTOMATION.md) · [`docs/TRAFFIC.md`](https://github.com/danielep71/K-Risk-Engines/blob/main/docs/TRAFFIC.md) · [`docs/REPOSITORY_SETTINGS.md`](https://github.com/danielep71/K-Risk-Engines/blob/main/docs/REPOSITORY_SETTINGS.md)

➡️ Next: [governance and releases](Governance-and-Releases) · [contributing and reporting](Contributing-and-Reporting)

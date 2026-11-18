# 🔍 Review approach

[![Use](https://img.shields.io/badge/Use-benchmarking_·_model_challenge_·_audit-1f3a5f?style=flat-square)](#-where-the-portfolio-helps)
[![Steps](https://img.shields.io/badge/Steps-3-483698?style=flat-square)](#-the-three-steps)
[![Agreement](https://img.shields.io/badge/Agreement-is_not_validation-B60205?style=flat-square)](#-what-agreement-does-and-does-not-show)

The portfolio is built for people who need to **check** a calculation, not just run it: benchmarking against another implementation, challenging a model, supporting an audit, advising, or teaching.

## 🎯 Where the portfolio helps

| | Use | How an engine supports it |
| --- | --- | --- |
| ⚖️ | **Benchmarking** | An independent implementation to compare results against |
| 🛡️ | **Model challenge** | Documented methodology and assumptions to question |
| 🧾 | **Audit** | Versions, reference results and traceable evidence |
| 💬 | **Advisory** | Transparent method steps that can be explained to a client |
| 🎓 | **Education** | Worked calculations and reconciliations |

## 🪜 The three steps

### 1️⃣ Align

Agree data, scope, conventions and assumptions **before** comparing numbers: the as-of date, the regulatory profile (for example EU or Basel), the treatment of netting sets, currencies, rounding, and any input an engine does not support.

### 2️⃣ Compare

Compare **intermediate** calculations, not only the final figure, and investigate each difference down to its cause. A matching total can hide offsetting errors; a small difference can come from a convention rather than a defect.

### 3️⃣ Record

Write down the engine and tool versions, the reference results, the explanation of every difference, and the limitations that remain unresolved. A review that cannot be repeated is not evidence.

## ✅ What agreement does and does not show

| Agreement with a benchmark… | |
| --- | --- |
| ✔️ supports a review | It is one piece of evidence about an implementation |
| ✔️ shows two implementations agree on the cases tested | Within the aligned scope and data |
| ❌ does not establish model validity | Both sides can share the same wrong assumption |
| ❌ does not establish regulatory compliance | Compliance is a supervisory judgement, not a test result |
| ❌ does not establish production readiness | Controls, data quality and operations are separate questions |

## 📚 Where to look first

1. The engine's **methodology** and **limitations** documents, collected in the [documentation portal](Documentation-Portal).
2. The engine's own **validation** or **Excel evidence** documents, where it has them.
3. The [status snapshot](Status-and-Evidence) for what the engine currently claims about itself.
4. The engine repository's issues and releases for known problems.

> ⚠️ Consult each project's source documentation for its current limitations. The hub quotes them; it does not replace them.

➡️ Next: [status and evidence](Status-and-Evidence) · [FAQ and limitations](FAQ-and-Limitations)

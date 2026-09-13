<div align="center">

<code>AVAILABLE FOR Q3/Q4 2026 DATA SYSTEMS ENGAGEMENTS</code>

# Data Systems & AI Risk Architect

I build validated data dashboards, risk engines, and automated reporting systems for B2B teams.

<code>Polars</code> · <code>DuckDB</code> · <code>Pydantic v2</code> · <code>Gemini 3.5 Flash</code> · <code>Streamlit</code>

<br>

<strong><a href="mailto:rjptmhmmd@gmail.com?subject=Data%20Systems%20Audit%20Request">📧 Request a Data Systems Audit</a></strong>

<br><br>

<a href="https://github.com/user-attachments/assets/2c5fe4c4-2282-4dc2-afbf-910ad79e8a28">
  <img src="assets/projects/demo-video-cover.jpg" width="760" alt="Supply Chain Risk Engine demo video cover">
</a>

<br>

<em>Watch: Supply Chain Risk Engine — supplier risk scoring, disruption simulation, and executive PDF reporting.</em>

</div>

---

## What I Build

<table>
<tr>
<td width="50%" valign="top">

**🌐 Risk Intelligence Dashboards**

Supply chain, infrastructure, and operational risk systems that fuse multiple signals into decision-ready risk views.

</td>
<td width="50%" valign="top">

**🛡️ Data Quality & Governance Tools**

Automated data profiling, anomaly detection, quality scoring, and one-click remediation workflows.

</td>
</tr>

<tr>
<td width="50%" valign="top">

**🤖 AI-Validated Reporting Systems**

Gemini-powered structured output validated with Pydantic contracts before it reaches users, dashboards, or reports.

</td>
<td width="50%" valign="top">

**⚡ High-Performance Data Pipelines**

Polars and DuckDB pipelines that clean, normalize, aggregate, and prepare operational data for reliable analytics.

</td>
</tr>
</table>

---

## Flagship B2B Systems

> Selected production-oriented systems demonstrating risk intelligence, data governance, revenue analytics, and infrastructure monitoring.

---

### 1️⃣ Supply Chain Risk Engine

[<img src="assets/projects/supply-chain-dashboard.png" width="100%" alt="Supply Chain Risk Engine dashboard">](https://github.com/Ali-datasmith/SupplyChain-Risk-Engine)

**Business Problem**  
Procurement and operations teams often cannot see which suppliers create geographic, delay, or financial exposure until a disruption has already happened.

**Business Outcome**  
Weighted supplier risk scoring, disruption scenario simulation, intelligence feed, weather monitoring, and one-click executive PDF reporting.

**Technical Proof**  
`Polars` · `DuckDB` · `Streamlit` · `Plotly` · `FPDF2` · 20 passing tests · CI on Python 3.12 / 3.13

[Repository](https://github.com/Ali-datasmith/SupplyChain-Risk-Engine) · [Demo Video](https://github.com/user-attachments/assets/2c5fe4c4-2282-4dc2-afbf-910ad79e8a28) · [Live Demo](https://supplychain-risk-engine-hkgbn3bguljkjbrdxhnkyl.streamlit.app/)

---

### 2️⃣ Data Quality Auditor

[<img src="assets/projects/data-quality-score.png" width="100%" alt="Data Quality Auditor dashboard">](https://github.com/Ali-datasmith/Data-Quality-Auditor)

**Business Problem**  
Teams often accept dirty data until dashboards break, reports become unreliable, or downstream analytics produce misleading results.

**Business Outcome**  
Automated data quality scoring, anomaly detection, issue severity ranking, and one-click remediation for completeness, uniqueness, consistency, and outlier issues.

**Technical Proof**  
`Streamlit` · `Polars` · `DuckDB` · `Plotly` · Weighted 4-dimension quality scoring · Glassmorphic enterprise UI

[Repository](https://github.com/Ali-datasmith/Data-Quality-Auditor) · [Demo Video](https://github.com/user-attachments/assets/8a2eda4f-cd14-456d-868e-8458246a1a5c)· [Live Demo](https://data-quality-auditor-8wqy6ey8aokiekvndprybb.streamlit.app/)

---

### 3️⃣ Sales Intel Dashboard

[<img src="assets/projects/sales-intel-overview.png" width="100%" alt="Sales Intel Dashboard overview">](https://github.com/Ali-datasmith/Sales-Intel-Dashboard)

**Business Problem**  
Sales leaders often depend on spreadsheets or expensive BI subscriptions to understand revenue, pipeline, regional coverage, and rep performance.

**Business Outcome**  
CRM CSV upload becomes a secure analytics terminal with revenue KPIs, regional heatmap, pipeline funnel, and rep performance leaderboard.

**Technical Proof**  
`Polars` · `DuckDB` · `Streamlit` · `Plotly` · 200K-row performance benchmark · SHA-256 login gate

[Repository](https://github.com/Ali-datasmith/Sales-Intel-Dashboard) · [Demo Video](https://github.com/user-attachments/assets/45a1a82c-d42c-4f21-b5f7-0b727321255f) · [Live Demo](https://sales-intel-dashboard-56kzx3cgrz23fdtbizputa.streamlit.app/)

---

### 4️⃣ Subsea Infrastructure & Cloud Risk Engine

[<img src="assets/projects/subsea-risk-map.png" width="100%" alt="Subsea Infrastructure and Cloud Risk Engine map">](https://github.com/Ali-datasmith/subsea-infrastructure-and-cloud-risk-engine)

**Business Problem**  
Cloud and infrastructure teams rarely have one unified view connecting subsea cable health, marine weather, conflict signals, and cloud region risk.

**Business Outcome**  
Multi-signal risk fusion with a dark command-center map, external intelligence monitoring, and Gemini-generated structured risk briefs.

**Technical Proof**  
`DuckDB GEOMETRY` · `H3` · `Polars` · `Pydantic v2` · `Gemini 3.5 Flash` · `Folium` · 37 passing tests · CI

[Repository](https://github.com/Ali-datasmith/subsea-infrastructure-and-cloud-risk-engine) · [Demo Video](https://github.com/user-attachments/assets/041994cd-3658-4ca6-86b7-540aca5f0137) · [Live Demo](https://subsea-infrastructure-and-cloud-risk-engine-nshncut8nzayor62wd.streamlit.app/)

---

## Engineering Standards

> These systems are built to production standards — not prototype standards.

| 🧪 Tested | ⚙️ Continuous Integration | 🔒 Schema-First Validation | 🧱 Resilient by Design |
|---|---|---|---|
| 75+ automated tests across production-oriented repositories | GitHub Actions runs on every push | `Pydantic v2` contracts on every data boundary | Quarantine — not crash — on malformed data |
| `pytest` · `pytest-mock` · `pytest-cov` | Python 3.12 / 3.13 matrix builds | No raw LLM output reaches the UI | Classified errors, never raw stack traces |

---

## Core Architecture Pattern

Every flagship system follows the same validated pipeline:

    Raw Input
       |
       v
    Edge Validation — Pydantic v2
       |
       v
    High-Performance Processing — Polars + DuckDB
       |
       v
    Structured AI Enrichment — Gemini 3.5 Flash
       |
       v
    Decision-Ready Dashboard — Streamlit

**Why this matters for your business:**

- Data is validated before it is trusted
- AI output is schema-checked before it is displayed
- Failures are classified and contained, not catastrophic
- Every system is testable, maintainable, and auditable

---

## Work With Me

I build custom data systems for B2B teams that need reliability, validation, and clear architecture — not throwaway scripts.

### Engagement Model

| 1. Audit | 2. Build | 3. Retainer |
|---|---|---|
| **Data Systems Diagnostic** | **Fixed-Scope Delivery** | **Ongoing Evolution** |
| Scope, risks, and architecture recommendation | Custom dashboard, risk engine, or reporting system | New features, monitoring, and maintenance |

### Typical Project Range

**$4,000 – $12,000** per fixed-scope build  
**$1,500 – $5,000** per month retainer

### What I Build

- ✅ Risk Intelligence Dashboards
- ✅ Data Quality & Governance Tools
- ✅ AI-Validated Reporting Systems
- ✅ Automated Data Pipelines

### Not a Fit If

- ❌ You need a one-off script with no testing
- ❌ You want the cheapest option available
- ❌ You need a full-time embedded hire

---

<div align="center">

### Ready to build a reliable data system?

<strong><a href="mailto:rjptmhmmd@gmail.com?subject=Data%20Systems%20Audit%20Request">📧 Request a Data Systems Audit</a></strong>

I will review your current data workflow and recommend the right architecture.

</div>

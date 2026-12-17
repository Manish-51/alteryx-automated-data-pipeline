<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0EA5E9,50:6366F1,100:8B5CF6&height=190&section=header&text=Alteryx%20Automated%20Data%20Pipeline&fontSize=40&fontAlignY=32&desc=Zero-Touch%20ETL%20%C2%B7%20Data%20Quality%20Guardrails%20%C2%B7%20Business-Ready%20Insights&descSize=16&descAlignY=55&descColor=E2E8F0" width="100%"/>

[![Typing SVG](https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=600&size=22&pause=1200&color=6366F1&center=true&vCenter=true&width=650&lines=Drop+a+CSV+in+%F0%9F%93%A5+inbox...;...get+clean%2C+validated%2C+pivoted+tables+%F0%9F%93%8A+out;No+code.+No+manual+work.+Just+run+%E2%96%B6%EF%B8%8F)](https://github.com/Manish-51)

[![Alteryx](https://img.shields.io/badge/Built_with-Alteryx_Designer-20A5DA?style=for-the-badge&logo=alteryx&logoColor=white)](https://www.alteryx.com)
[![Power BI](https://img.shields.io/badge/Feeds-Power_BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)](https://powerbi.microsoft.com)
[![License](https://img.shields.io/badge/License-MIT-8B5CF6?style=for-the-badge)](LICENSE)

**Engineered by [Manish](https://github.com/Manish-51)** · Data & Automation Engineer

</div>

---

## 🎯 The Problem → My Solution

> [!IMPORTANT]
> **Manual data prep is dead.** Teams waste hours every week cleaning, joining, and formatting sales data by hand — and still ship errors to dashboards.

| ❌ The Old Way | ✅ This Pipeline |
| :--- | :--- |
| Copy-paste CSVs into Excel | Drop files into `data/inbox` — picked up **automatically** via wildcard input |
| Manual dedup & format fixes | One-click profiling, dedup, standardisation, renaming |
| Broken joins & missing customers | Auto-join on `CustomerID` + **exception routing** for unmatched records |
| Rebuild reports every week | 7 output tables generated **every single run**, with timestamped logs |
| Silent failures | Run log + exception reports make every issue visible |

<div align="center">

<br>

| ⏱️ | 🧹 | 📦 | 🚀 |
| :---: | :---: | :---: | :---: |
| **0 touch** | **100%** | **7 tables** | **1 click** |
| manual prep after setup | files profiled & deduped | generated per run | to full ETL run |

</div>

---

## 🏗️ Architecture

<div align="center">

<img src="agent_architecture.png" alt="Alteryx Automated Data Pipeline - 10 Agent Architecture" width="820"/>

*The full agent stack - from raw file drop to live Power BI dashboard.*

</div>

```mermaid
flowchart LR
    A[📥 INPUT AGENT<br/>inbox/*.csv · customers · settings] --> B[🔌 CONNECTION<br/>Databases · Cloud · APIs]
    B --> C[🔍 PROFILING<br/>nulls · dupes · types]
    C --> D[🧼 CLEANSING<br/>standardise · rename]
    D --> E[⚙️ TRANSFORMATION<br/>filter · sort · formula · pivot]
    E --> F[🔗 JOIN & MERGE<br/>join · union · append]
    F --> G[✅ VALIDATION<br/>business rules · exceptions]
    G --> H[🤖 AUTOMATION<br/>schedule · log · alert]
    H --> I[📤 OUTPUT<br/>SQL · Snowflake · CSV]
    I --> J((📊 POWER BI<br/>LIVE DASHBOARD))
```

---

## 🛠️ Inside the Workflow — Every Stage, Every Tool

No black boxes. Here is exactly what each agent does inside `Alteryx_Agent_Pipeline.yxmd`, mapped to the real Alteryx tools used:

| Stage | Agent | Alteryx Tools in Action | Output |
| :---: | :--- | :--- | :--- |
| 📥 | **Input** | Input Data — wildcard `inbox\*.csv` + `customers.csv` + `settings.csv`, Union | staged raw data |
| 🔍 | **Profiling** | Summarize — null counts, quality counts | `data_profile.csv` |
| 🧼 | **Cleansing** | Unique, Formula *(fill blanks, standardise formats)*, Select *(rename)* | clean core records |
| ⚙️ | **Transformation** | Filter *(drop cancelled)*, Formula *(totals)*, Sort *(by date)*, Text to Columns | enriched rows |
| 🔗 | **Join & Merge** | Join *(on CustomerID)*, Append Fields, Union | single golden record set |
| ✅ | **Validation** | Filter *(Passed?)*, Formula *(unmatched customers)* | `exceptions.csv` |
| 📊 | **Analytics** | Summarize *(region × category)*, CrossTab, Transpose | `sales_summary.csv` · `sales_pivot.csv` · `sales_unpivot.csv` |
| 🤖 | **Automation** | Summarize *(run totals)*, Formula *(timestamp)* | `run_log.csv` |
| 📤 | **Output** | Output Data — clean, validated tables | `clean_sales.csv` → Power BI |

---

## 🚀 Quick Start

```bash
git clone https://github.com/Manish-51/alteryx-automated-data-pipeline.git
```

<details>
<summary><b>▶️ Run it in 3 steps (click to expand)</b></summary>

<br>

1. **Drop your files** — put your CSVs into `data/inbox` (columns: `OrderID, CustomerID, OrderDate, Category, Quantity, UnitPrice, Status`).
2. **Open & run** — open `Alteryx_Agent_Pipeline.yxmd` in Alteryx Designer and press `Ctrl + R`.
3. **Done** — all 7 output tables appear in `output/`, ready for Power BI.

> [!TIP]
> **No Alteryx on your machine?** Schedule it headless with the Alteryx Engine CLI in Windows Task Scheduler, or publish to **Alteryx Server / Cloud** for a one-click web form (Analytic App).

</details>

<details>
<summary><b>📂 Project structure</b></summary>

```text
alteryx-automated-data-pipeline/
├── Alteryx_Agent_Pipeline.yxmd     # ⭐ the full workflow (39 tools)
├── agent_architecture.png          # 🖼️ 10-agent architecture poster
├── SETUP.md                        # scheduling & analytic-app guide
├── data/
│   ├── inbox/                      # 📥 drop new CSVs here
│   ├── customers.csv               # customer master
│   └── settings.csv                # business-rule config
└── output/
    ├── clean_sales.csv             # ✅ production-ready fact table
    ├── sales_summary.csv           # region × category aggregates
    ├── sales_pivot.csv             # pivoted report view
    ├── sales_unpivot.csv           # unpivoted (Power BI friendly)
    ├── exceptions.csv              # ⚠️ records needing review
    ├── data_profile.csv            # quality metrics
    └── run_log.csv                 # timestamped execution log
```

</details>

---

## 💻 Tech Stack

<div align="center">

![Alteryx](https://img.shields.io/badge/Alteryx-20A5DA?style=flat-square&logo=alteryx&logoColor=white)
![Power BI](https://img.shields.io/badge/Power%20BI-F2C811?style=flat-square&logo=powerbi&logoColor=black)
![SQL Server](https://img.shields.io/badge/SQL%20Server-CC2927?style=flat-square&logo=microsoftsqlserver&logoColor=white)
![Snowflake](https://img.shields.io/badge/Snowflake-29B5E8?style=flat-square&logo=snowflake&logoColor=white)
![ETL](https://img.shields.io/badge/ETL%20Pipelines-6366F1?style=flat-square)
![Data Quality](https://img.shields.io/badge/Data%20Quality-10B981?style=flat-square)
![Automation](https://img.shields.io/badge/Task%20Automation-8B5CF6?style=flat-square)
![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)

</div>

---

## 🤝 Why Hire Me?

<div align="center">

<table>
<tr><td width="50%" valign="top">

### 🧠 What this repo proves
- **End-to-end thinking** — from raw file drop to dashboard-ready tables, nothing is left to chance
- **Production discipline** — exception routing, run logging, and profiling are *built in*, not bolted on
- **Tool fluency** — 39 orchestrated tools across Union, Join, CrossTab, Transpose, Summarize & Formula logic
- **Business empathy** — the workflow is shaped around how analysts and stakeholders actually consume data

</td><td width="50%" valign="top">

### 🌟 What I bring to your team
- **Automation mindset** — if a task repeats, I build a pipeline that erases it
- **Data quality advocacy** — clean data is the cheapest insurance a company can buy
- **Fast, self-driven delivery** — this entire system is open-source proof, not a claim
- **Clear communication** — I turn messy requirements into clean, documented systems

</td></tr>
</table>

<br>

### 📬 Let's talk

[![GitHub](https://img.shields.io/badge/GitHub-@Manish--51-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/Manish-51)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/Manish-Maiti)
[![Email](https://img.shields.io/badge/Email-Reach%20Out-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:your-maitimanish1924.com)

**⭐ Star this repo if it inspired your next automation — and let's build yours together.**

</div>

---

<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:8B5CF6,50:6366F1,100:0EA5E9&height=110&section=footer&text=Built%20with%20passion%20for%20clean%2C%20automated%20data&fontSize=18&fontAlignY=65&fontColor=E2E8F0" width="100%"/>

</div>

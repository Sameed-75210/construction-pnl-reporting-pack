# 🏗️ Construction Projects P&L Reporting Pack — Microsoft Fabric & Power BI

![Microsoft Fabric](https://img.shields.io/badge/Microsoft_Fabric-117865?style=flat-square&logo=microsoft&logoColor=white)
![Power BI](https://img.shields.io/badge/Power_BI-F2C811?style=flat-square&logo=powerbi&logoColor=black)
![Dataflow Gen2](https://img.shields.io/badge/Dataflow_Gen2-0078D4?style=flat-square&logo=microsoft&logoColor=white)
![Direct Lake](https://img.shields.io/badge/Direct_Lake-117865?style=flat-square&logo=microsoft&logoColor=white)
![DAX](https://img.shields.io/badge/DAX-F2C811?style=flat-square&logo=powerbi&logoColor=black)

A Power BI reporting pack that gives a construction business real-time visibility of project financials: revenue, direct costs, overheads, profit, forecast vs actual variance and milestone progress, in one interactive report.

> **Note:** this is a portfolio project built on synthetic (fake) data.

---

## 📋 Project overview

Construction businesses running several projects at once often rely on manual Excel reports, which makes it hard to see forecast vs actual, project profitability, milestone progress and cost overruns in time to act. This reporting pack replaces that with one dynamic dashboard, with project-level drill-downs and clear variance analysis.

The pack was first built in Power BI with Power Query, SharePoint and Power Automate, and later **re-platformed to Microsoft Fabric**: data now lands in a Lakehouse through Fabric Data Pipelines and Dataflow Gen2, and Power BI reads it through a **Direct Lake** semantic model.

---

## 🏗️ Architecture

```mermaid
flowchart LR
    A[Project financials<br/>& forecast files] -->|Fabric Data Pipeline| B[(Lakehouse<br/>raw tables)]
    B -->|Dataflow Gen2<br/>clean & shape| C[(Lakehouse<br/>star schema)]
    C -->|Direct Lake| D[Semantic model<br/>DAX measures]
    D --> E[Power BI reporting pack<br/>4 pages]
```

---

## 📑 Report pages

| Page | What it shows |
|---|---|
| **Key Summary** | Total revenue, costs, overheads, gross profit and net profit % across projects, with a revenue tracker |
| **Project Tracker** | Gantt-style milestone and task tracking (completed, in progress, not started), "money in vs money out" and what-if forecasting by date, across 5 projects, 20 milestones and 170 tasks |
| **Profit & Loss** | Monthly revenue, direct costs, overheads and net profit, with a P&L matrix by project, milestone and account type |
| **Forecast vs Actual** | Budgeted forecasts against actuals for revenue, direct costs and overheads, with variances highlighted |

### Screenshots

| Key Summary | Project Tracker |
|---|---|
| ![Key Summary](images/01-key-summary.png) | ![Project Tracker](images/02-project-tracker.png) |
| **Profit & Loss** | **Forecast vs Actual** |
| ![Profit & Loss](images/03-profit-and-loss.png) | ![Forecast vs Actual](images/04-forecast-vs-actual.png) |

---

## 🧮 Data model and measures

- **Star schema** with financial transaction and milestone fact tables, and dimensions for project, milestone, account and date
- **DAX measures** for gross profit, net profit, forecasted revenue and costs, and forecast vs actual variance
- Dynamic filters by project, period and account type

---

## 🛠️ Tech stack

| Layer | Tools |
|---|---|
| Ingestion | Fabric Data Pipelines |
| Transformation | Dataflow Gen2 (Power Query) |
| Storage | Fabric Lakehouse (Delta tables) |
| Semantic model | Direct Lake, DAX |
| Reporting | Power BI |
| Original build | Power Query, SharePoint, Power Automate |

---

## 👤 Author

**Muhammad Sameed** · Data Engineer · Microsoft Certified DP-700 & DP-600
[LinkedIn](https://www.linkedin.com/in/muhammadsameed75210) · [GitHub](https://github.com/Sameed-75210)

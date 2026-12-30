# Nordic Warehouse & Inventory Analytics (Odoo 20) 📦

<p align="center">
  <img src="https://img.shields.io/badge/Odoo-20.0%20Community-714B67?logo=odoo&logoColor=white" />
  <img src="https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white" />
  <img src="https://img.shields.io/badge/PostgreSQL-316192?logo=postgresql&logoColor=white" />
  <img src="https://img.shields.io/badge/QWeb%20%26%20wkhtmltopdf-PDF%20Reports-B31B1B?logo=adobeacrobatreader&logoColor=white" />
  <img src="https://img.shields.io/badge/Currency-NOK%20(Norway)-00205B?logo=googleanalytics&logoColor=white" />
  <img src="https://img.shields.io/badge/License-LGPL--3.0-2E8B57" />
</p>

---

Custom **Odoo 20 Community** reporting module built for interactive warehouse analytics, real-time stock valuation, inventory ageing, and automated PDF/CSV/Excel reporting. Configured and validated for Norwegian warehouse operations (`NOK` currency) at **Erasmus Mundus META4.O (Norway)** in Gjøvik, Innlandet.

## 1. Introduction

Effective warehouse management requires instant visibility into stock levels, replenishment risks, and tied-up capital. Rather than relying solely on static backend lists, **Nordic Warehouse & Inventory Analytics** delivers a centralized, visual dashboard that turns raw inventory moves into actionable insights.

By combining real-time KPI cards with one-click exportable reports, warehouse managers can quickly audit:
1. Current stock availability and reservations
2. Replenishment and stock-out risks
3. Overstock value and dead-stock exposure
4. Ageing, transfers, and inventory adjustments

## 🎯 2. Objectives

- Provide a unified **visual overview** of warehouse health through real-time KPI cards.
- Detect **negative stock**, **overstock**, and **slow-moving/dead stock** before they impact operations.
- Automate **reorder forecasting** across a 90-day planning horizon.
- Enable **one-click multi-format exports** (PDF and CSV/Excel) with dynamic date, warehouse, and product filters.

## 📊 3. System Overview & Visual Dashboards

The visual overview below is the core of the module, organizing every critical inventory metric into interactive summary cards. Clicking any card opens its corresponding detailed analytical view and export options.

### Figure 1: Core Stock Health, Risk & Replenishment Dashboard

![Odoo Inventory Overview Dashboard - Figure 1](https://github.com/wisemansg/odoo/raw/main/assets/01.png)

**Figure 1: Core Stock Health, Risk & Replenishment Overview.** Highlights **Stock on Hand** (19 products, 3,926.00 units, 397.00 reserved, 0 mismatches), **Negative Stock** (0 negative lines), **Reorder Report** (1 rule below minimum, 225.00 units to order), **Stock-out Forecast** (90.0-day horizon), **Overstock** (`kr 1,502,620.50` excess value), and **Slow-Moving & Dead Stock** (19 unused SKUs).

---

### Figure 2: Stock Ageing, Transfers & Adjustments Dashboard

![Odoo Inventory Overview Dashboard - Figure 2](https://github.com/wisemansg/odoo/raw/main/assets/02.png)

**Figure 2: Stock Ageing, Transfers & Adjustments Overview.** Tracks **Stock Ageing** (3,926.00 units on hand, 0.1-day average age, 0.00 units older than 90 days), **Transfers** (23 scheduled, 23 to do, 23 late), and **Adjustments & Scrap** (3,926.00 found, 0.00 lost/scrapped, +3,926.00 net change).

### Snapshot of Live Metrics (`As of 12/30/2026`)

| Module Card | Key Metric | Value | Status |
| :--- | :--- | :--- | :--- |
| **Stock on Hand** | Products / Units / Reserved | `19` / `3,926.00` / `397.00` | `0` mismatches |
| **Negative Stock** | Negative Lines / Missing Units | `0` / `0.00` | Healthy |
| **Reorder Report** | Below Minimum / Units to Order | `1` / `225.00` | Action needed |
| **Stock-out Forecast** | Out of Stock / 30-Day Run-out | `0` / `0` | Stable (90-day horizon) |
| **Overstock** | Excess Value / Share | `kr 1,502,620.50` / `100.0%` | `19` unused items |
| **Slow-Moving & Dead Stock** | Dead Stock Products / Units | `19` / `3,926.00` | Review required |
| **Stock Ageing** | Average Age / > 90 Days | `0.1 days` / `0.00` | Fresh stock |
| **Transfers** | Total / To Do / Late | `23` / `23` / `23` | Backlog alert |
| **Adjustments & Scrap** | Found / Lost / Scrapped | `3,926.00` / `0.00` / `0.00` | `+3,926.00` net change |

## 📥 4. Full Documentation Downloads (Stock on Hand)

Below is an example of the **full generated documentation** for the **Stock on Hand** overview report (`As of 12/30/2026`), grouped by **Category → Product** (`Furniture/Office`: 19 products totaling **3,926.00 on hand**, **397.00 reserved**, and **3,529.00 available units**). Click either button below to download the file directly:

<p align="center">
  <a href="https://github.com/wisemansg/odoo/raw/main/assets/Stock%20on%20Hand%20-%20As%20of%2012-30-2026.pdf" download>
    <img src="https://img.shields.io/badge/Download%20PDF%20Report-Stock%20on%20Hand-B31B1B?style=for-the-badge&logo=adobeacrobatreader&logoColor=white" alt="Download PDF Report" />
  </a>
  &nbsp;&nbsp;&nbsp;
  <a href="https://github.com/wisemansg/odoo/raw/main/assets/Stock%20on%20Hand%20-%20As%20of%2012-30-2026.xlsx" download>
    <img src="https://img.shields.io/badge/Download%20CSV%20%2F%20Excel%20Data-Stock%20on%20Hand-217346?style=for-the-badge&logo=microsoftexcel&logoColor=white" alt="Download Excel Report" />
  </a>
</p>

## 🚀 5. Key Features & Real-World Applications

- **Real-Time Stock Dashboards:** Interactive KPI cards and collapsible category/warehouse tables for Stock on Hand, Stock by Warehouse, and Inventory Summary.
- **Inventory Optimization & Risk Audits:** Built-in reporting for Slow-Moving & Dead Stock, Stock Ageing, Negative Stock alerts, Overstock, and Reorder Forecasting.
- **ABC & FSN Classification:** Automated inventory categorization to prioritize high-value and fast-moving SKUs.
- **Multi-Format Export:** One-click export to formatted PDF (via `wkhtmltopdf` QWeb templates) and spreadsheet-ready `.csv`/`.xlsx` files with dynamic date, warehouse, and product filters.
- **Localized Nordic Configuration:** Configured and validated for Norwegian warehouse operations (`NOK` currency, Gjøvik, Innlandet regional setup).

## 🛠️ 6. Tech Stack

- **Framework:** Odoo 20.0 (Community Edition)
- **Backend:** Python 3, Odoo ORM
- **Frontend & Reporting:** XML (QWeb templates & menu views), `wkhtmltopdf`, CSV/XLSX export engine
- **Database:** PostgreSQL

## ⚙️ 7. Installation

1. Clone or download this repository into your Odoo `custom_addons` (or `server/odoo/addons`) directory.
2. Ensure the dependency module `om_report_engine` and core `stock` module are available in your addons path.
3. Restart your Odoo server service (`odoo-server-20.0`).
4. Activate **Developer Mode** in Odoo (`Settings -> Activate the developer mode`).
5. Navigate to **Apps -> Update Apps List**, search for **Nordic Warehouse & Inventory Analytics** (`om_inventory_reports`), and click **Activate**.

## 📌 8. Credits & License

- **Author & Maintainer:** Wiseman Siriro.
- **License:** LGPL-3.0
```

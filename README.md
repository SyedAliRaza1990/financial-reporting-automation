# 📊 AI-Powered Financial Reporting Automation (P&L, Balance Sheet & Cash Flow)

![n8n](https://img.shields.io/badge/n8n-workflow-EA4B71?style=flat-square&logo=n8n&logoColor=white)
![Google Sheets](https://img.shields.io/badge/Google%20Sheets-Data%20Source-34A853?style=flat-square&logo=googlesheets&logoColor=white)
![Gemini](https://img.shields.io/badge/Google%20Gemini-AI%20Analyst-4285F4?style=flat-square&logo=googlegemini&logoColor=white)
![Google Docs](https://img.shields.io/badge/Google%20Docs-Report%20Generation-4285F4?style=flat-square&logo=googledocs&logoColor=white)
![Gmail](https://img.shields.io/badge/Gmail-Report%20Delivery-EA4335?style=flat-square&logo=gmail&logoColor=white)
![Status](https://img.shields.io/badge/status-active-success?style=flat-square)

An end-to-end automated financial reporting system that transforms raw General Ledger entries into a complete set of financial statements — **Profit & Loss, Balance Sheet, and Cash Flow Statement** — with AI-generated CFO-level executive commentary, delivered directly to management as a formatted report.

Built as part of a Finance Automation portfolio, combining 10+ years of Treasury, FP&A, and Accounting domain expertise with modern AI/automation tooling.

---

## 🎯 Overview

Monthly financial reporting is one of the most recurring, time-intensive tasks in finance operations — pulling ledger data, calculating three separate statements, then writing analysis for leadership. This workflow compresses that entire cycle into a single automated pipeline: it reads the General Ledger, computes all three core financial statements, generates an AI-written executive report, saves it as a Google Doc, and emails it to management — all on a monthly schedule with zero manual effort.

**Runs automatically every month — fully unattended, from raw ledger to delivered report.**

---

## 🏗️ Architecture

```mermaid
flowchart LR
    A[⏱️ Schedule Trigger<br/>Monthly] --> B[📥 Google Sheets<br/>Get General Ledger]
    B --> C[🧮 Code Node - JavaScript<br/>Calculate P&L, Balance Sheet, Cash Flow]
    C --> D[🤖 Google Gemini<br/>Generate CFO Executive Report]
    D --> E[📄 Google Docs<br/>Create & Populate Report]
    E --> F[📧 Gmail<br/>Deliver Report to Management]
```

---

## ⚙️ How It Works

| Step | Node | Function |
|------|------|----------|
| 1 | **Schedule Trigger** | Runs automatically on the 1st of every month |
| 2 | **Google Sheets** | Fetches all General Ledger entries (Date, Account, Category, Type, Amount) |
| 3 | **Code Node (JavaScript)** | Classifies every ledger entry by category and computes P&L, Balance Sheet, and Cash Flow figures |
| 4 | **Google Gemini** | Acts as an "expert CFO" — analyzes the structured financial data and writes a 4-section executive report |
| 5 | **Google Docs** | Creates a new document and writes the AI-generated report into it (2-step create + append process) |
| 6 | **Gmail** | Sends the complete report to management, with a live Google Doc link attached |

---

## 🧮 Financial Statement Calculation Logic

The Code node parses every ledger row and classifies it into the correct statement:

**Profit & Loss**
- `Revenue` → Total Revenue
- `COGS` → Cost of Goods Sold
- `Operating Expense` → Total Operating Expenses
- **Gross Profit** = Revenue − COGS
- **Net Profit** = Gross Profit − Operating Expenses

**Balance Sheet**
- `Asset`, `Liability`, `Equity` categories aggregated independently, with per-account breakdowns for Cash, Accounts Receivable, Inventory, Equipment, Accounts Payable, Bank Loan, and Owner Capital

**Cash Flow Statement**
- **Operating Cash Flow** = Revenue − COGS − Operating Expenses
- **Investing Cash Flow** = −(Equipment Purchases)
- **Financing Cash Flow** = Bank Loan + Owner Capital contributions
- **Net Cash Flow** = Operating + Investing + Financing

---

## 🤖 AI Prompt Design

The Gemini node is prompted to act as an **expert CFO and Senior Financial Analyst**, producing a structured report with exactly four sections:

1. **Executive Summary** — revenue, net profit margin, cash position
2. **Profitability Analysis** — P&L breakdown, gross margin insights, top expense drivers
3. **Balance Sheet & Liquidity** — asset composition, working capital, leverage (debt vs. equity)
4. **Strategic CFO Recommendations** — 3 actionable steps for the following month

This structured-prompting approach turns raw JSON figures into genuine boardroom-ready narrative analysis, not just a data dump.

---

## 📊 Sample Output (Report Excerpt)

```
Executive Financial Performance Report – July 2026

1. Executive Summary
   • Total Revenue: $55,000 | Net Profit: $34,630 (Net Margin: 62.9%)
   • Strong cash position with $69,630 net cash flow for the period

2. Profitability Analysis
   • Gross Margin: 83.6% — indicates a low-variable-cost, high-value model
   • Largest OpEx driver: Salaries, followed by Office Rent

3. Balance Sheet & Liquidity
   • Total Assets: $61,000 | Current Ratio: ~12.75:1 (exceptionally liquid)
   • Debt-to-Equity Ratio: 0.50 — conservative, well-covered leverage

4. Strategic CFO Recommendations
   • Scale marketing spend given high gross margins and low current CAC
   • Evaluate early loan repayment vs. reinvestment given excess liquidity
   • Optimize inventory holding relative to monthly COGS
```

---

## 🛠️ Tech Stack

- **n8n** — Workflow orchestration
- **Google Sheets** — General Ledger data source
- **JavaScript (Code Node)** — Financial statement calculation engine
- **Google Gemini** — AI-generated executive financial analysis
- **Google Docs API** — Automated report document generation
- **Gmail API** — Automated report delivery

---

## 💡 Key Skills Demonstrated

- Multi-statement financial modeling (P&L, Balance Sheet, Cash Flow) from raw ledger data
- Programmatic accounting logic in JavaScript (debit/credit classification, margin & ratio calculations)
- AI prompt engineering for structured, board-ready financial narrative
- Multi-step document generation (Google Docs create + append pattern)
- End-to-end reporting pipeline: data → calculation → analysis → document → delivery

---

## 🔗 Part of a Finance Automation Portfolio

This project integrates and builds on a series of automation workflows demonstrating practical **Finance Automation, FP&A, and Accounting Systems** capability:

- ✅ Bank Reconciliation Automation
- ✅ AI-Powered Accounts Payable Invoice Processing
- ✅ Accounts Receivable Reminder Automation
- ✅ Financial Dashboard & Executive Reporting
- ✅ Cash Flow Forecasting Automation
- ✅ **Financial Reporting Automation (P&L, Balance Sheet & Cash Flow)** (this project)

---

## 👤 About Me

Finance & Accounts professional with 10+ years of experience across Treasury Operations, Tax Compliance (US/UK/Pakistan), FP&A, and Bookkeeping — now building AI-powered automation solutions to modernize finance workflows.

*Open to remote opportunities in Finance Automation, FP&A, and Accounting Systems.*

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/syed-ali-raza1990/)
[![Email](https://img.shields.io/badge/Email-Contact%20Me-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:Alisherazi51215@yahoo.com)

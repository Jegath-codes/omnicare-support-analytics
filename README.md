# OmniCare Hub — Retail Sales & Customer Operations (Voice/Non-Voice) Analytics CRM

🔗 **Live Interactive Web App:** https://jegath-codes.github.io/omnicare-support-analytics/

## 📌 Project Overview
OmniCare Hub is an end-to-end **Retail Customer Support Operations CRM & Live Data Analytics Portal** built to bridge **Data Analytics**, **Voice/Non-Voice Support Operations**, and **Full-Stack Web Development**. It connects a responsive web application directly to a live **Supabase (PostgreSQL)** cloud database containing 1,200+ omni-channel retail support records.

## 🛠️ Tech Stack
- **Data Cleaning & EDA:** Python (Pandas, NumPy)
- **Database & Analytics Queries:** PostgreSQL (Supabase), SQL (CTEs, Window Functions `RANK()`, Aggregations)
- **Frontend & Visualization:** HTML5, Tailwind CSS, JavaScript (ES6+), Chart.js, Supabase JS SDK
- **Deployment:** GitHub Pages

## 📊 Key Metrics & Insights Discovered
- **Overall Operations Baseline:** Avg Handle Time (AHT): `8.7 mins` | SLA Breach Rate: `25.6%` | First Contact Resolution (FCR): `68.7%` | Avg CSAT: `3.89 / 5.0`
- **Weekend Non-Voice Bottleneck:** Weekend Email SLA breach spikes to **87.5%** (vs. **23.6%** on weekdays), creating a major service backlog.
- **Retail Delivery Impact:** Orders delayed by **4+ days** cause CSAT to drop sharply, increasing repeat-order churn risk.
- **Actionable Recommendations:** Automate order-tracking email/chat templates, shift 20% chat bandwidth to weekend email triage, and empower L1 agents with instant micro-refund authority up to ₹1,000.

## ✨ Key Application Features
1. **Analytics Dashboard:** Live PostgreSQL KPI cards, dynamic Process (Voice/Non-Voice) & Region filters, 3 interactive Chart.js visualizations, and an Agent Performance Leaderboard.
2. **Voice & Non-Voice Agent Workspace:** Searchable ticket queue with SLA breach alerts, auto-generated **Voice Call Empathy Scripts**, **Non-Voice Email/Chat Templates**, and 1-click live database FCR resolution updates.
3. **Live Ticket Logging (CRUD):** Create new omni-channel support tickets that insert directly into Supabase PostgreSQL and refresh dashboard KPIs in real time.

## 📁 Repository Structure
- `index.html` — Live responsive Web App + Chart.js + Supabase integration
- `omnicare_cleaned_data.csv` — Cleaned dataset (1,200 retail support records)
- `sql_analysis_queries.sql` — Business KPI, CTE & Window Function SQL queries

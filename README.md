# 💰 Personal Finance Tracker

A command-line personal finance tracker built with Python and SQLite.
Features color-coded reports, budget tracking, and analytics.

---

## 📁 Project Structure

```
personal-finance-tracker/
│
├── data/
│   ├── schema.sql          ← Database schema
│   └── seed_data.csv       ← Sample transaction data
│
├── src/
│   ├── __init__.py
│   ├── database.py         ← SQLite connection handler
│   ├── models.py           ← Transaction & Budget models
│   ├── services.py         ← Business logic & report queries
│   ├── cli.py              ← Command-line interface
│   ├── utils.py            ← ID generator, validators, formatters
│   └── reports.py          ← Color-coded CLI reports
│
├── main.py                 ← Entry point
├── requirements.txt
└── README.md
```

---

## 🚀 Getting Started

```bash
python main.py --help
```

---

## 🔑 Transaction ID Format

```
EXP-20230106-FOOD-82-GROC-A314
│    │         │    │   │    │
│    │         │    │   │    └── MD5 hash (2) + microsecond (2)
│    │         │    │   └─────── First 4 letters of description
│    │         │    └─────────── Integer amount
│    │         └──────────────── First 4 letters of category
│    └────────────────────────── Date (YYYYMMDD)
└─────────────────────────────── INC = income / EXP = expense
```

---

## 📋 All Commands

### 💳 Transactions
```bash
python main.py add-transaction \
    --date 2023-01-05 --desc "Monthly Salary" \
    --amount 3500 --type income --category Salary

python main.py list-transactions
python main.py list-transactions --type expense
python main.py list-transactions --category Food
python main.py get-transaction  --id EXP-20230106-FOOD-82-GROC-A314
python main.py delete-transaction --id EXP-20230106-FOOD-82-GROC-A314
```

### 💰 Budgets
```bash
python main.py add-budget \
    --amount 1500 --start-date 2023-01-01 --end-date 2023-01-31

python main.py list-budgets
python main.py delete-budget --id 1
python main.py check-budgets
```

### 📊 Analytics
```bash
python main.py summary
python main.py spending-by-category
```

### 📈 Reports (Color-Coded)
```bash
python main.py report-overview           # 📊 Income vs Expense visual
python main.py report-monthly            # 📅 Month-by-month breakdown
python main.py report-categories         # 📂 Category spending + bar chart
python main.py report-budget             # 💰 Budget vs actual with status
python main.py report-transactions       # 🧾 Full color-coded transaction list
python main.py report-transactions --type expense
python main.py report-transactions --category Food
python main.py report-top-days           # 📆 Top 10 highest spending days
python main.py report-top-days --top 5
python main.py report-all                # 🗂️  All reports at once
```

---

## 🎨 Color Guide

| Color | Meaning |
|---|---|
| 🟢 Green | Income / Positive balance / Within budget |
| 🔴 Red | Expense / Negative balance / Over budget |
| 🟡 Yellow | Category shares / Rankings |
| 🔵 Cyan | Transaction IDs / Headers |
| ⚪ White | Neutral data / Dates |
# Ledger — Finance Dashboard

A clean, dark-themed single-page finance dashboard built with **vanilla HTML, CSS, and JavaScript** — no build tools, no dependencies beyond Chart.js and Google Fonts.

## Quick Start

```bash
# Just open the file in any browser
open index.html
# or serve it locally
npx serve .
python -m http.server 8080
```

No installs, no build steps. It works offline after the first load (fonts/Chart.js are CDN).

---

## Features

### 1. Dashboard Overview
- **Summary cards** — Net Balance, Total Income, Total Expenses with month-over-month change indicators
- **Balance Trend line chart** — plots running balance, income, and expenses per month
- **Spending Breakdown donut chart** — category-colored with total in the center
- **Recent Transactions** — latest 5 transactions at a glance

### 2. Transactions
- Full table with Date, Description, Category, Type, and Amount
- **Search** — free-text filter across description and category
- **Filters** — by Type (Income/Expense), Category, and Month
- **Sortable columns** — click any header to sort ascending/descending
- **Pagination** — 8 rows per page
- **CSV Export** — exports the currently filtered view

### 3. Role-Based UI
Switch roles from the sidebar footer dropdown:

| Role | Capabilities |
|---|---|
| **Viewer** | Read-only access — sees all data, no edit controls |
| **Admin** | Full access — can Add, Edit, and Delete transactions |

Role is persisted in `localStorage` across sessions.

### 4. Insights
- **Top Spending Category** — with share of total expenses
- **Savings Rate** — percentage of income saved, with contextual advice
- **Monthly Comparison** — side-by-side income, expenses, and net for the last 2 months
- **Category Bars** — visual breakdown of spending by category
- **Average Monthly Income & Expenses** — with best/worst month callout

### 5. State Management
All state lives in a single `STATE` object:
```js
const STATE = {
  transactions, role, sortKey, sortDir,
  filter: { search, type, category, month },
  page, perPage, editId, nextId,
  lineChart, donutChart  // Chart.js instances
}
```
Persisted to `localStorage` on every mutation. Loaded on init.

---

## Technical Choices

| Concern | Choice | Reason |
|---|---|---|
| Framework | Vanilla JS | Zero build friction, easy to review |
| Charts | Chart.js 4 via CDN | Lightweight, great API |
| Fonts | DM Serif Display + DM Mono + Instrument Sans | Distinctive pairing — serif for display, mono for numbers |
| Styling | Custom CSS with variables | Full control, no class-name conflicts |
| Persistence | localStorage | No backend needed, data survives reload |

---

## Design Decisions

- **Dark luxury terminal aesthetic** — amber/gold accents on deep charcoal, inspired by financial terminals
- **Monospaced numbers** — all amounts use `DM Mono` for perfect alignment
- **Color-coded categories** — each spending category has a consistent color across charts and badges
- **Responsive** — sidebar collapses to a slide-over on mobile; cards stack to single column
- **Empty states** — handled gracefully on all pages with a ⊘ icon and message

---

## File Structure

```
finance-dashboard/
└── index.html    # Everything — HTML, CSS, JS in one file
```

One file keeps the project dead-simple to submit, review, and run anywhere.

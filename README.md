# FinTrack – Finance Dashboard UI

A clean, interactive finance dashboard built with React (via CDN, no build step required).

## 🚀 Live Demo

> Deploy `index.html` on Netlify or GitHub Pages — see deployment section below.

## 📦 Setup & Running Locally

No installation needed. Just open `index.html` in any modern browser:

```bash
# Option 1: Open directly
open index.html

# Option 2: Simple local server
npx serve .
# or
python -m http.server 8080
```

## 🌐 Deploying to Netlify (Fastest — 2 minutes)

1. Go to [netlify.com/drop](https://app.netlify.com/drop)
2. Drag and drop the `index.html` file
3. Get a live URL instantly — no account needed

## 🛠️ Tech Stack

| Layer | Choice | Reason |
|---|---|---|
| Framework | React 18 (CDN) | No build tooling needed; fast to set up |
| Language | JavaScript (JSX via Babel standalone) | Rapid prototyping |
| Styling | Plain CSS with CSS custom properties | Full control, dark mode support |
| State | `useReducer` + `localStorage` | Sufficient for this scope; persists data across sessions |
| Charts | Native Canvas API (donut) + CSS bars | Zero dependencies, lightweight |

## ✅ Features Implemented

### Dashboard Overview
- Summary cards: Total Balance, March Income, March Expenses, Savings Rate
- Monthly bar chart (income vs expense for Jan, Feb, Mar)
- Donut chart for spending breakdown by category

### Transactions Section
- Full transaction list with Date, Description, Category, Type, Amount
- **Search** by description or category
- **Filter** by type (income/expense) and category
- **Sort** by any column (click headers) — ascending/descending toggle
- **Export to CSV** button

### Role-Based UI
- **Admin**: Can add, edit, and delete transactions
- **Viewer**: Read-only — add/edit/delete controls are hidden
- Switch roles via dropdown in the top bar — simulated frontend-only RBAC

### Insights Section
- Top spending category with total amount
- Month-over-month expense comparison (Feb → Mar % change)
- March savings rate with goal indicator (20% target)
- Average expense per transaction (based on current filter)
- Bar chart comparing monthly expenses

### State Management
- `useReducer` for all transaction operations (add, edit, delete)
- `localStorage` for data persistence across sessions
- Filters (search, type, category), sort state, role, dark mode all in `useState`

### UX / UI
- Fully responsive (mobile, tablet, desktop)
- Dark mode toggle
- Empty state handling for filtered results
- Inline editing via modal with form validation
- Sticky top navigation

## 🗂️ Project Structure

```
index.html       ← Entire application (self-contained, single file)
README.md        ← This file
```

## 💡 Assumptions & Trade-offs

- **Single file** approach chosen for simplicity and portability — no build step, no npm install, works offline.
- Used React via CDN + Babel standalone to avoid setup overhead while still writing idiomatic React with hooks.
- Mock data covers Jan–Mar 2026; data is persisted to `localStorage` so additions/edits survive page refresh.
- Charts are built with CSS bars and Canvas API to avoid adding a chart library dependency.
- Role switching is simulated on the frontend only (no auth/backend).

## 📸 Screenshots

Open the app and you'll see:
- **Dashboard tab**: Summary cards + bar chart + donut chart
- **Transactions tab**: Filterable, sortable table with admin actions
- **Insights tab**: KPI cards + MoM comparison chart

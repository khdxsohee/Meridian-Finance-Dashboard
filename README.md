# Meridian-Finance-Dashboard

> A single-file, zero-build company finance dashboard - payroll, expenses, employees,
> vendors, compliance & reports. 100% vanilla JS. Runs entirely in your browser.

![Vanilla JS](https://img.shields.io/badge/vanilla-JS-f2b33d?style=flat-square)
![Chart.js](https://img.shields.io/badge/charts-Chart.js_4-6e9bc5?style=flat-square)
![License](https://img.shields.io/badge/license-MIT-53b987?style=flat-square)
![Size](https://img.shields.io/badge/size-1_file-8a93a6?style=flat-square)

No frameworks. No build step. No backend. One HTML file that opens like a real
internal finance tool - dense, dark, and fully interactive.

---

## ✨ What's inside

Every module is **functional**, not a static mockup. Data persists in `localStorage`.
<img width="1366" height="725" alt="image" src="https://github.com/user-attachments/assets/dccff3dd-8c88-4c3f-9b00-81926234e5df" />

### 📊 Overview
- 6 live KPI cards with gradient sparklines (payroll, OpEx, revenue, net cash flow, avg salary, headcount)
- Payroll vs OpEx vs Revenue chart with **3M / 6M / 12M** toggle and event markers (increment cycle, bonus, hiring)
- OpEx donut computed from the live ledger, with clickable legend
- Department salary run-rate, salary band distribution, cash position - all derived from state
- **Approvals queue**: approving an expense actually posts it to the ledger; approving a hire adds the employee

### 💰 Payroll
- Run a payroll cycle → gross-to-net computed with **FBR FY25 salary tax slabs + EOBI (1%) + group insurance**
- Printable **payslips** per employee (opens a clean print document)
- **Bank advice CSV** export with account numbers
- Full register CSV export, cycle history, payroll trend chart

### 🧾 Expenses
- Add / approve / delete ledger entries with validation
- Month, category & status filters, vendor search, pagination
- Category mix chart + trend - new entries update the Overview instantly

### 👥 Employees
- **214 seeded employees** (deterministic generator) + 16 handcrafted profiles
- Full CRUD: add, edit, remove (with confirmation), profile drawer
- Live search, department/status filters, sortable columns, pagination
- Register is the payroll source of truth - totals reconcile with charts

### 🏢 Vendors
- 26 seeded vendors, spend auto-computed from the ledger
- Add/remove vendors, top-vendor spend chart

### 📈 Reports
- 4 report types: **P&L (trailing 12M)**, payroll register, expense by category, headcount & salary
- Preview, **real CSV export**, and print-ready output

### 🛡 Compliance
- FBR / EOBI / SESSI / SECP / SRB filing tracker with statuses (Paid / Pending / Overdue)
- Mark filed / reopen, downloadable challans, progress bar

### ⚙️ Settings
- **Currency switch PKR ⇄ USD** (whole dashboard converts, configurable rate)
- Editable company name & fiscal year label
- 4 accent color themes (charts re-render)
- JSON backup export · reset demo data (Danger Zone)

---

## 🚀 Quick start

**Option A - just open it**
```
download index.html → double-click it
```
(Internet needed once, for the Chart.js + fonts CDN.)

**Option B - clone**
```bash
git clone https://github.com/khdxsohee/Meridian-Finance-Dashboard.git
cd Meridian-Finance-Dashboard
# any static server works, or just open index.html
npx serve            # or: python -m http.server 8000
```

Live demo: enable GitHub Pages → `Settings → Pages → main branch` → done.

---

## ⌨️ Keyboard shortcuts

| Key | Action |
|---|---|
| `/` | Focus global search |
| `Enter` (in search) | Jump to Employees with filter applied |
| `Esc` | Close modal |

---

## 💾 Data & persistence

- All state is saved to `localStorage` under the key `meridian.v3`
- Seed dataset: 214 employees · 29 ledger entries · 26 vendors · 11 payroll runs · 8 compliance items
- Reset anytime: **Settings → Danger Zone → Reset demo data** (or clear site data in devtools)
- Backup: **Settings → Export JSON backup**

> Numbers are illustrative demo data. Employee salaries are generated deterministically
> so the register always reconciles with the charts.

---

## 🔧 Customization

All seed data lives in clearly-marked arrays at the top of the `<script>` block:

```js
HIST_PAY, HIST_OPEX, HIST_REV   // 11-month history (Sep is computed live)
seedEmployees()                 // handcrafted + generated register
seedTxns()                      // expense ledger
seedVendors(), seedCompliance() // vendors & filings
```

Swap these with real figures and every KPI, chart and report updates automatically.

---

## 🧱 Tech stack

| Layer | Choice |
|---|---|
| UI | Vanilla HTML/CSS/JS - no framework, no build |
| Charts | [Chart.js 4](https://www.chartjs.org/) via CDN |
| Fonts | Instrument Sans + JetBrains Mono (Google Fonts) |
| State | `localStorage` |
| Deps | **0** npm packages |

---

## 🗺 Roadmap

- [ ] Import real CSV bank statements
- [ ] Light theme toggle
- [ ] Invoice / receivables module
- [ ] Optional backend (multi-user, auth)
- [ ] Print pack (monthly board report, one click)

---

## 📄 License

MIT © [khdxsohee](https://github.com/khdxsohee)

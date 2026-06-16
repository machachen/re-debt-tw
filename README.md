# Taiwan Developer Debt Intelligence

> 不動產上市建商 · 借款成本 · 槓桿 · 擔保品

An interactive dashboard on the **cost of borrowing, leverage, and pledged collateral** of
Taiwan‑listed real‑estate developers, built from TWSE consolidated annual‑report filings.

**Live demo:** enable GitHub Pages (see below) — your URL will be
`https://<your-username>.github.io/<repo-name>/`

---

## What it shows

Four views, switched from the top‑bar tabs:

| View | 中文 | Contents |
| --- | --- | --- |
| **Cost of borrowing** | 借款成本 | Disclosed bank‑loan / commercial‑paper / bond rates per company, ranked low→high; cost‑vs‑leverage scatter; rate trend vs sector median |
| **Leverage & maturity** | 槓桿與到期 | D/E ranking, short‑ vs long‑term debt maturity profile, leverage map |
| **Collateral** | 擔保品 | Pledged‑asset carrying value and % of the balance sheet encumbered |
| **Data** | 資料表 | The full, sortable dataset |

Filter by fiscal year (2021–2025), market (上市 / 上櫃), and a company focus in the left
sidebar. EN / 繁中 toggle in the top bar.

---

## Coverage & scope

- **62 listed / OTC builders · 224 company‑years · FY2021–2025.**
- Figures are **auto‑extracted** from TWSE consolidated annual reports and **reconciled**
  against the accounting identity (assets = liabilities + equity).
- Of the 224 company‑years: **210** have disclosed borrowing rates, **96** have
  pledged‑collateral totals, **117** have full balance‑sheet leverage.
- **Not included (yet):** REITs and pre‑2020 filings (scanned images — pending OCR), and a
  minority of builder filings whose page layout resisted clean extraction.

## Reading the numbers

- **Disclosed note rates are the true cost of borrowing.** The income‑statement "effective
  rate" runs low (sector median ~0.8%) because developers **capitalize interest into
  construction inventory** — so use the disclosed rate ranges from the notes.
- **Pledged collateral is disclosed by asset category and carrying value only.** Financial
  statements do **not** contain street / parcel addresses — those live in land‑registry and
  loan documents.
- This is an analytical tool built from public filings — **not investment advice.**
  Auto‑extracted figures should be verified against the source filings before any decision.

## Data sources

Taiwan Stock Exchange (TWSE) / 公開資訊觀測站 (MOPS) — consolidated annual reports
(合併財務報告). The dashboard embeds its own data; the raw extracts are in `data/`.

---

## View & host

**Locally** — open `index.html` in any modern browser. Desktop‑first (~1440px wide). Needs
internet access (Chart.js and fonts load from CDN).

**GitHub Pages** — push this folder to a repo, then:
`Settings → Pages → Source: Deploy from branch → main / (root) → Save`.
Because the dashboard is named `index.html`, it loads directly at the repo URL.

## Structure

```
.
├── index.html                 # the dashboard — self-contained, data embedded
├── data/
│   ├── borrowing_cost.csv      # disclosed rates, P&L effective rate, pledged totals
│   ├── leverage_metrics.csv    # identity-checked balance-sheet leverage
│   └── coverage.xlsx           # filing coverage by company / year
└── README.md
```

---

© 2026 · OOSGA Research. Data derived from public TWSE filings.

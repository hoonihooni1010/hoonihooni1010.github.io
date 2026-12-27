# Free 2027 Monthly Budget Calculator — Web Demo

A free, interactive English-language web demo of the **2027 Budget & Expense Tracker** Excel template. Enter your monthly income, budget, and expenses to see Total Income, Total Spending, Net Cash Flow, Savings Rate, Budget Left, an automatic status banner (On Track / Near Limit / Over Budget), and a spending-by-category donut chart — all calculated instantly in the browser.

## Live URL

https://hoonihooni1010.github.io/budget-2027-en/

## Features

1. **Summary dashboard** — Budget Left, status banner (On Track / Near Limit / Over Budget), budget usage bar, Total Income, Total Spending, Net Cash Flow, Savings Rate.
2. **Your Monthly Plan** — Monthly Income and Monthly Budget fields (auto-saved) plus a currency selector (`$ USD`, `€ EUR`, `£ GBP`). Switching currency changes the symbol only; amounts are not converted.
3. **Add Expense** — 10 preset categories + a custom category name option, amount, optional note, instant validation.
4. **Expense list** — edit any entry, delete single entries, `Reset Sample` (10 sample expenses) and `Clear` (with inline confirmation).
5. **Spending breakdown** — Income vs Spending bars and an SVG donut chart with a category legend (amount + share).
6. **Full-version CTA** — top link and bottom card linking to the Gumroad product page (`$9`).

## Full version

- 6 ready-made sheets · 2,000-row log · 12-month dashboard · Net worth & bill checklist · No macros · Sample + blank .xlsx files
- https://hoonihooni.gumroad.com/l/2027-budget-tracker

## Tech

A single static `index.html` (HTML + CSS + vanilla JavaScript, no build step, no external libraries, CDNs, or tracking scripts) hosted on GitHub Pages. Income, budget, currency, and expenses are stored only in the browser's `localStorage` (`budget2027en:v1`) and are never sent to a server.

## Notes

Sample data is illustrative only. This project is the English global demo; the Korean demo lives separately at `budget-2027`.

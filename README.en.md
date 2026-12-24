# Medical Expense Ledger

A browser-only ledger for recording and aggregating family medical expenses for Japan's medical expense tax deduction.
No sign-up, no server — records are stored only in your browser (localStorage).

**Use it: https://kurimob-cmd.github.io/MedicalExpenseLedger/**

[日本語 README](README.md)

## Features

- **Receipt records**: date paid, person treated, hospital/pharmacy, category (treatment / long-term care / medicine / other), amount, and reimbursed amount — with name suggestions from past entries
- **Threshold tracker**: yearly totals and a progress bar showing how far the net amount is from the threshold (¥100,000, or 5% of total income if under ¥2,000,000 — income entry is optional, under the expandable row in the totals card)
- **Paged record list**: page size adapts to your screen height so the list and totals fit without scrolling (Newer / Older pager); totals always cover every record for the year
- **Official-form aggregation**: totals grouped by person × hospital/pharmacy × category, matching Japan's medical expense deduction form — ready to copy into your filing
- **Deduction estimate**: total paid − reimbursed (capped per receipt at the amount paid) − threshold (capped at ¥2,000,000)
- **CSV export & import**: both the full record list and the summary table
- **Japanese / English UI**: toggle at the top right (your data stays untouched)

## How to use

1. Tap "＋" at the bottom right to add receipts one by one (as you go, or all at once at year-end)
2. Watch the progress toward ¥100,000 on the Records tab and page through records with the pager
3. At filing time, copy the Summary tab's table into the official deduction form

## Notes

- The deduction shown is an estimate. Please confirm with a tax office or accountant.
- Data lives in your browser's localStorage. In Safari it can be deleted after a period without interaction, so the app warns when your last CSV export is over 30 days old (or never). Export a CSV regularly.

## Tech note

- A single `index.html`. No build step; ready for GitHub Pages as-is.

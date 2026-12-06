# Medical Expense Ledger

A browser-only ledger for recording and aggregating family medical expenses for Japan's medical expense tax deduction.
No sign-up, no server — records are stored only in your browser (localStorage).

**Use it: https://kurimob-cmd.github.io/MedicalExpenseLedger/**

[日本語 README](README.md)

## Features

- **Receipt records**: date paid, person treated, hospital/pharmacy, category (treatment / long-term care / medicine / other), amount, and reimbursed amount — with name suggestions from past entries
- **¥100,000 threshold tracker**: yearly totals and a progress bar showing how far the net amount is from ¥100,000 (and the estimated deduction once over)
- **Official-form aggregation**: totals grouped by person × hospital/pharmacy × category, matching Japan's medical expense deduction form — ready to copy into your filing
- **Deduction estimate**: total paid − reimbursed − ¥100,000 (capped at ¥2,000,000)
- **CSV export & import**: both the full record list and the summary table
- **Japanese / English UI**: toggle at the top right (your data stays untouched)

## How to use

1. Tap "＋" at the bottom right to add receipts one by one (as you go, or all at once at year-end)
2. Watch the progress toward ¥100,000 on the Records tab
3. At filing time, copy the Summary tab's table into the official deduction form

## Notes

- The deduction shown is an estimate. The calculation differs if your total income is under ¥2,000,000. Please confirm with a tax office or accountant.
- Data lives in your browser's localStorage. Clearing browser data erases the records, so export a CSV from time to time.

## Tech note

- A single `index.html`. No build step; ready for GitHub Pages as-is.

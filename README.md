# FTP Decision Tree

A guided, keyboard-driven decision tree for treasury officers to look up **Funds Transfer Pricing (FTP)** rates across loan and deposit portfolios — built as a single self-contained HTML application with no backend, no build step, and no installation.

## Aim

Treasury officers price loans and deposits against an internal FTP curve that varies by business unit, customer segment, product type, currency, tenor, amount, and active campaigns. In practice, that curve lives in a spreadsheet and pricing decisions are made by manually cross-referencing it — a process that is slow, error-prone, and leaves no consistent record of what was decided or why.

FTP Decision Tree turns that spreadsheet into a structured, click-through (or keyboard-through) workflow: the officer answers a short sequence of questions about the deal, and the tool surfaces every FTP rate on file that matches — base rate and campaign overrides alike — so the officer can see all valid outcomes before deciding what to offer. Every confirmed decision is captured in an auditable, exportable log.

The goal is not to encode banking logic in software, but to make an existing spreadsheet-based process faster, less error-prone, and auditable — without requiring any infrastructure beyond a browser.

## Summary

- **Data-driven, not hardcoded.** The FTP rate table is maintained in Excel by the officer and uploaded into the tool. The tool contains no pricing logic of its own — it filters and displays whatever the uploaded sheet defines.
- **Guided decision tree.** Business Unit → Segment → Product Family → (Customer Type / Product Sub-Type or Loan Type / Repayment Method) → Currency → **results**. Each step only offers choices that actually lead to a defined rate, so dead ends are impossible.
- **Shows every matching outcome, not just one.** Rather than silently resolving to a single "best" rate, the results screen lists every rate on file for the chosen combination — base rate and every campaign override — with its own tenor, amount, and campaign conditions shown inline. The officer decides which to offer.
- **Fully keyboard-navigable.** Number keys select an option and auto-advance; Backspace steps back; Enter confirms. Built for speed at a trading desk.
- **Audit log.** Every confirmed decision is timestamped and recorded locally, viewable as a table, exportable to `.xlsx`, and clearable only behind a confirmation dialog.
- **Runs anywhere, offline.** A single `.html` file — double-click to open, no server, no install. The Excel engine ([SheetJS](https://sheetjs.com)) is bundled inline so upload/export work even with no network access, which matters on a locked-down bank workstation.
- **Corporate UI, dark/light, English/Turkish.** A navy-and-blue design system with a live clock, theme toggle, and full EN/TR localization of every label, business term, and message.

## Getting Started

1. Download `ftp-decision-tree.html` and open it in any modern browser (double-click works — no server required).
2. Go to the **Data** tab and upload an FTP rate workbook. A ready-to-use example, `ftp-sample-data.xlsx`, is included in this repo — try that first.
3. Switch to the **Decision Tree** tab and walk through the questions (click, or use number keys + Enter).
4. On the results screen, pick the rate that applies and select **Confirm & Log Decision**.
5. Review, export, or clear past decisions in the **Decision Log** tab.

No installation, build tooling, or account is required.

## Preparing the FTP rate workbook

Upload an `.xlsx` file containing a sheet named `FTP_Rates` (or the first sheet, if unnamed) with one row per rate definition:

| Column | Required | Values | Notes |
|---|---|---|---|
| `BusinessUnit` | Yes | `Retail`, `Private`, `Commercial`, `Corporate`, `SME` | |
| `Segment` | Yes | `Individual`, `NonIndividual` | |
| `ProductFamily` | Yes | `Loan`, `Deposit` | |
| `CustomerType` | Deposit rows only | `New`, `Existing` | Ignored for Loan rows |
| `SubType` | Deposit rows only | `DemandDeposit`, `TimeDepositON`, `TimeDepositNormal` | Ignored for Loan rows |
| `LoanType` | Loan rows only | `Mortgage`, `Auto`, `General`, `Overdraft`, `Revolving` | Ignored for Deposit rows |
| `RepaymentMethod` | Loan rows only, except Overdraft/Revolving | `Spot`, `EqualPrincipal`, `EqualInterest`, `EqualInstallments` | Overdraft/Revolving carry no repayment method |
| `ProductName` | No | free text | e.g. a named campaign product |
| `Currency` | Yes | `TRY`, `USD`, `EUR`, `GBP`, `JPY`, `CHF`, `XAU`, `XAG`, `Other` | |
| `MaturityMinDays` / `MaturityMaxDays` | No | number | Blank = open-ended |
| `AmountMin` / `AmountMax` | No | number | Blank = open-ended |
| `Campaign` | No | free text | Blank = base rate |
| `FTPRate` | Yes | number (percent) | e.g. `2.35` |
| `EffectiveFrom` / `EffectiveTo` | No | date | Row is hidden outside this window — lets a campaign expire on its own |
| `Notes` | No | free text | Shown alongside the rate |

Campaigns are simply additional rows sharing the same dimensions as a base rate, distinguished by the `Campaign` column — there is no separate override mechanism to maintain.

## Keyboard shortcuts

| Key | Action |
|---|---|
| `1`–`9` | Select the corresponding option and advance |
| `Enter` | Confirm the selected result |
| `Backspace` | Go back one step |
| `Esc` | Close a dialog |

## Data & privacy

Everything runs client-side in the browser. The uploaded rate table and the decision log are stored in the browser's `localStorage` — nothing is transmitted anywhere. This also means the log lives only on the machine/browser it was created in; export to `.xlsx` regularly if you need a durable or shareable copy.

## Tech stack

Vanilla HTML/CSS/JavaScript, no framework, no build step. Excel import/export via a bundled copy of [SheetJS](https://sheetjs.com) (Community Edition). Fonts via Google Fonts (Inter).

## License

Released under the [MIT License](LICENSE).

## Disclaimer

This tool is a workflow aid for reading and recording FTP pricing decisions from a rate table you provide. It performs no independent pricing calculation and should be validated against your institution's own controls before relying on it operationally.

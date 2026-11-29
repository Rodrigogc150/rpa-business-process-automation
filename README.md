# Business Process Automation with RPA (UiPath)

Final-year project of the BSc in Computer Engineering: the design, implementation and evaluation of **software robots that automate repetitive administrative tasks** in a small or medium-sized business, built with **UiPath**.

**Result:** in the measured process, execution time dropped from **8 to 1.5 minutes (−81%)** and errors from **6 per month to 0**. Overall, the automated processes showed an average reduction of **over 70%** in execution time.

<p align="center"><img src="assets/poster.png" width="60%" alt="Scientific poster of the project"></p>

## The robots

| Robot | What it automates | UiPath activities |
|---|---|---|
| **Invoice emailing** (`EnvioFaturasPorEmail`) | Reads the accounts-payable spreadsheet and sends a personalised email to each supplier through Outlook | Use Excel File, Read Range, For Each Row, Send Outlook Mail |
| **ERP data entry** (`InsercaoDadosERP`) | Reads customer records from Excel and fills in and submits the form of a (simulated) web ERP for each one, logging every insertion | Use Excel File, Use Application/Browser, Type Into, Click, Append Line |
| **PDF invoice extraction** (`LerPDF`) | Reads every invoice PDF in a folder with OCR, extracts customer, tax ID, product and amount, and writes them to a spreadsheet | For Each File, Read PDF With OCR (Tesseract), Build Data Table, Write Range |

All sample data (customers, suppliers, invoices) is **fictitious**.

## Methodology

1. **Requirements:** identifying the administrative processes best suited to automation (repetitive, rule-based, high volume).
2. **Tool comparison:** UiPath, Automation Anywhere and Blue Prism were compared, and UiPath was chosen for its versatility and integrations.
3. **Modelling and implementation** of the automation flows.
4. **Testing and validation:** 10 repeated runs per process, plus deliberately faulty input files.
5. **Impact evaluation** on execution time, errors and manual effort saved.

**Measured impact (report-sending process, 10 runs each):**

| Indicator | Manual | With RPA | Gain |
|---|---|---|---|
| Average time per run | 8 min | 1.5 min | −81% |
| Errors detected per month | 6 | 0 | −100% |
| Weekly effort | 4 h | 0.75 h | −81% |

## How to run

**Requirements:** UiPath Studio (2023.10 or later), Microsoft Excel, and Microsoft Outlook (for the email robot).

1. Open a robot folder in `robots/` (for example `robots/LerPDF`) in UiPath Studio and let it restore its dependencies.
2. The input files (`.xlsx` and `FaturasPDF/`) sit in `robots/`, and the workflows reference them with relative paths.
3. Run `Main.xaml`.

The ERP data-entry robot targets a simulated ERP page (`erp.html`), which is not included. Point the browser activity to your own form before running it.

## Repository structure

```
├── robots/
│   ├── EnvioFaturasPorEmail/   # invoice emailing robot
│   ├── InsercaoDadosERP/       # ERP data-entry robot
│   ├── LerPDF/                 # PDF invoice OCR extraction robot
│   ├── FaturasPDF/             # sample invoices (fictitious)
│   └── *.xlsx                  # sample input data (fictitious)
├── docs/
│   ├── report_pt.pdf           # full report (Portuguese)
│   ├── poster_pt.pdf           # scientific poster
│   └── user-guide_pt.txt       # user guide
└── assets/
```

## Tech stack

UiPath Studio · RPA · Excel and Outlook automation · OCR (Tesseract) · web UI automation

## Context

Final project (*Projeto em Engenharia Informática*), BSc in Computer Engineering, Universidade de Trás-os-Montes e Alto Douro (UTAD), 2024/2025.

**Authors:** Gonçalo Sousa and Rodrigo Cardoso

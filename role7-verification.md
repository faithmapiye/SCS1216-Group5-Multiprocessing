# Role 7 Verification: Candidate Datasets from Role #6

**Project:** SCS 1216 | Group 5 – ZIMRA (Topic 5: Multiprocessing)  
**Role:** 7 – Data Provenance, Licence & Privacy Checker  

## Candidate 1: World Bank WITS Data Download (Recommended Starting Point)
* **Page / Source URL:** https://wits.worldbank.org/datadownload.aspx?lang=en (associated WITS terms/database docs on `wits.worldbank.org`)
* **File / Year Check (2021+):** WITS provides bulk/query downloads across partner databases (such as UN COMTRADE, UNCTAD TRAINS, and WTO IDB/CTS), with recent post-2021 trade years depending on the specific dataset/year selected in the download/query interface. *(Note: `datadownload.aspx` lists bulk/query options rather than a single fixed post-2021 filename until a specific dataset and year are chosen.)*
* **Licence / Terms (As Stated):** The WITS data download page itself does not print a single standalone open-licence string inline on `datadownload.aspx?lang=en`; WITS links to `Usage Conditions` / `Legal` / `Data Providers` and terms of use that vary by underlying partner database (for example, UN COMTRADE terms note United Nations copyright and specific access/redistribution rules). Do **not** label WITS as Creative Commons unless the specific download/database page states that exact licence.
* **How Collection Is Documented:** WITS documents that it aggregates/queries international trade data from partner organisations (such as UNCTAD TRAINS, WTO IDB/CTS, and UNSD COMTRADE), rather than detailing primary customs data-collection procedures directly on the download landing page.
* **5 Candidate Non-Personal Columns (for tabular/CSV trade exports):** `Reporter`, `Partner`, `Product Code`, `Year`, `Trade Value` (verify exact column headers in the downloaded CSV file once generated).
* **What One "Return" Represents & Limitations for Zimbabwe / ZIMRA:**
  * One row represents an aggregated trade statistic/record (by reporter, partner, product, and period), **not** an individual ZIMRA tax return or taxpayer filing.
  * It cannot tell us about ZIMRA's internal IT systems, processing queues, customs clearance workflows, deadline-rush workloads, or Zimbabwean domestic tax compliance/administration.
  * **Privacy:** No personal identifiers (names, TINs, national IDs, addresses, or contact details); no organisations were contacted.

## Candidate 2: ZIMSTAT External Trade Statistics (March 2026 Report)
* **File / Source URL:** `EXTERNAL_TRADE_03_2026.pdf` — https://www.zimstat.co.zw/wp-content/uploads/Macro/Trade/2026/03/EXTERNAL_TRADE_03_2026.pdf
* **Year Check (2021+):** Published in **2026** (covering March 2026 trade figures with comparisons such as February 2026), which satisfies the **2021 or later** requirement.
* **Licence (As Stated):** No explicit open-licence or Creative Commons statement is printed inside the `EXTERNAL_TRADE_03_2026.pdf` excerpt. Do **not** assume it is open-licensed or label it Creative Commons.
* **How Collection Is Documented:** The report presents aggregated official trade statistics (exports, imports, trade balance, top products, and partner/bloc breakdowns in USD), but the report text itself does not spell out the step-by-step primary data-collection method on the face of the release. *(Per project rules, if how the data was collected is not explained on the source, treat that as a limitation or select a source that documents collection clearly.)*
* **5 Candidate Non-Personal Columns / Fields (from tabular/summary sections):** `Month`, `Value of Exports (USD Million)`, `Value of Imports (USD Million)`, `Trade Balance (USD Million)`, `Percent Change` (note: this is a PDF report rather than a raw bulk CSV, so rows/tables would need extraction or a machine-readable file if used in the benchmark).
* **What One "Return" Represents & Limitations for Zimbabwe / ZIMRA:**
  * Each row/entry in the report represents aggregated monthly trade totals or top product/partner summaries for Zimbabwe—**not** individual ZIMRA tax returns or individual importer declarations.
  * Even though it covers Zimbabwe's external trade, summary macro/trade tables do not reveal ZIMRA's internal system architecture, processing latency, staffing/queue dynamics, or internal deadline-rush bottlenecks.
  * **Privacy:** Contains macro-level country/product/partner aggregates with no personal identifiers; no organisations were contacted.

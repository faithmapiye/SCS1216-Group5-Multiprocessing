# Test plan: hand-check and consistency checks

_Author: Wynn T. Chimpaka (N02640373L), Role 9: Testing, Hand-check & Evaluation Lead_

## Hand-check plan
**Purpose:** prove the program's per-row result is correct by recalculating 15 rows by hand in a spreadsheet.

**Row selection rule (written down before checking):** from one month's file, take every [Nth] row starting at row [X] until we have 15. Rows are not picked by eye.

**Task being checked:** value per kg = value (£) ÷ net mass (kg), and commodity chapter = first 2 digits of the commodity code. Rows with zero or missing mass must be flagged, not divided.

| # | Source row no. | Month | Commodity code | Chapter (hand) | Partner country | Value (£) | Net mass (kg) | Value per kg (hand) | Value per kg (program) | Match? (Y/N) |
|---|---|---|---|---|---|---|---|---|---|---|
| 1 | | | | | | | | | | |
| 2 | | | | | | | | | | |
| 3 | | | | | | | | | | |
| 4 | | | | | | | | | | |
| 5 | | | | | | | | | | |
| 6 | | | | | | | | | | |
| 7 | | | | | | | | | | |
| 8 | | | | | | | | | | |
| 9 | | | | | | | | | | |
| 10 | | | | | | | | | | |
| 11 | | | | | | | | | | |
| 12 | | | | | | | | | | |
| 13 | | | | | | | | | | |
| 14 | | | | | | | | | | |
| 15 | | | | | | | | | | |

**Spreadsheet formulas** (column letters assume the table order above, so adjust if yours differ):
- Value per kg: `=IF(H2>0, G2/H2, "FLAG")`
- Chapter: `=LEFT(D2,2)`
- Match: `=IF(ABS(I2-J2)<0.0001,"Y","N")`

**Extra check:** add up the 15 rows' values by hand for one chapter and compare with the program's chapter total for those same rows.

**Pass rule:** 15/15 rows show Y and the chapter total matches. Any N is investigated (rounding, missing values or a bug) and the fix is recorded here.

## Baseline and consistency checks
1. Run with 1 worker first and keep that output as the baseline.
2. Compare the 2-worker and 4-worker outputs with the baseline using a checksum. They must be identical.

## Results log
| Date | Check | Result | Notes / fix |
|---|---|---|---|
| | | | |

Beating the Deadline Rush: Benchmark Protocol, Evidence and Pre-Run Prediction

SCS 1216 | Group 5 | Topic 5: Multiprocessing | Role 8: Benchmark Design & Prediction Lead

Research question: How can multiprocessing improve the speed of large amount of tax, customs or trade records at ZIMRA
Aim:  To investigate how multiprocessing can improve the speed of processing large amounts of records by comparing processing using 1, 2 and 4 workers
 Objectives:
1. To explain the concept of multiprocessing and how it allows multiple workers to process records at the same time
2. To develop a benchmark that processes the same batch of public records using 1, 2 and 4 workers to compare their processing speed
3. To develop the performance of the benchmark by measuring the processing time for 2 and 4 workers against the 1 worker baseline and checking whether the results are correct and processing time is reduced
4. Evaluate the results. Measure the median time for 1, 2 and 4 workers (5 runs each) and calculate speedup S = T1/Tp and efficiency S/p. Compare these against the 1-worker baseline T1 and our dated prediction. Success means identical output for 1, 2 and 4 workers, all 15 hand-checked rows matching, and honest reporting even if S is below 1.

2. Topic coverage (Part c)

Sub-topic

How the project covers it

What is parallel processing?

The same batch is split across worker processes and run at the same time (Section 5).

Taxonomy of parallel processors

The benchmark is data parallelism: the same operation on different records (SIMD-like in idea, but run as multiple processes on a multicore CPU, i.e. MIMD hardware).

Symmetric multiprocessors

A multicore laptop is a shared-memory multiprocessor; workers are scheduled across its cores by the OS.

Multiprocessor OS design

Process start-up, scheduling, and data copying between processes are the overheads the prediction accounts for (Section 6).

3. Data plan evidence (Part e)

3.1 Recommended dataset

World Bank, World Integrated Trade Solution (WITS), Data Download: trade statistics files and queries drawn from partner databases (dataset and year to be chosen, 2021 or later).

Page: https://wits.worldbank.org/datadownload.aspx?lang=en
Status: recommended starting point from Role 6, subject to the confirmations below. Role 7 found that the page lists bulk and query options across partner databases (such as UN COMTRADE, UNCTAD TRAINS, and WTO IDB/CTS), not one fixed post-2021 file. [Group: choose one dataset and year, 2021 or later, and record the exact file name.]
Licence: the download page does not print one standalone licence. WITS links to usage conditions and data-provider terms that vary by partner database (for example, UN COMTRADE terms note United Nations copyright and redistribution rules). Do not label WITS as Creative Commons unless the chosen database page states that exact licence. [Group: copy the exact wording for the chosen database into the scoping page.]
Columns to use (verify the exact headers in the downloaded CSV): Reporter, Partner, Product Code, Year, Trade Value.
Where it came from: WITS aggregates and queries trade data from partner organisations (UNCTAD TRAINS, WTO IDB/CTS, UNSD COMTRADE). The download page does not describe primary customs data collection, so collection is documented only at partner level. [Group: find the chosen database's own description of how its data was collected, or state this as a limitation.]
Why it suits the question: it offers downloadable trade tables, not only narrative or summary pages, and rows are independent, so a batch can be split across workers without changing the result. [Group: confirm the row count of the chosen file.]
Privacy: no personal identifiers (names, TINs, national IDs, addresses or contact details); no organisations were contacted (Role 7).
3.2 Options looked at and rejected (shows the comparison the lecturer asked for)

Option

Why rejected

Customs Import Declaration Datasets (Jeong et al., 2022; GitHub: seondong/customs-declaration-datasets)

Synthetic. The authors state the 54,000 trades with 22 attributes were generated with a conditional tabular GAN and are not real data. Generated data is not accepted.

Uganda Revenue Authority transaction-level trade data, 2013 to 2022 (UNU-WIDER Technical Note 4/2023)

Real and very close to the case (about 7.0 million import and 2.0 million export transactions), but access is through a secure research lab on URA premises, not a free public download. It also ends in 2022 and is not a file the group can open itself.

HMRC (UK) customs declaration volumes for international trade in goods, 2022

Real official data from 2022, but published as summary tables of declaration counts (by trade flow, partner, month and so on), so it has too few rows for a processing benchmark. [Check its licence line on the page before mentioning it.]

ZIMSTAT External Trade Statistics, March 2026 (EXTERNAL_TRADE_03_2026.pdf), Role 6 candidate 2, checked by Role 7

Official Zimbabwe data from 2026, but it is a PDF report of monthly aggregates (exports, imports, trade balance, top products and partners), not a bulk CSV, so it has too few rows for a benchmark on 1, 2 and 4 workers and would need extraction first. No open-licence statement appears in the report, and it does not explain how the data was collected, which is a limitation. Useful as local context only.

Note on the Role 6 and Role 7 handoff: Role 6 named WITS as the recommended starting point, subject to Role 7 confirming a 2021 or later file, the licence terms and the collection details on the page. Role 7's check found none of these confirmed on the download page, so the group must choose a specific dataset and year and confirm all three before the benchmark is run. ZIMSTAT is kept as Zimbabwe context only, because its report is a PDF with too few rows to benchmark.

3.3 What one "return" is (the lecturer's note for Group 5)

One record = one row of the chosen WITS export. Each row is an aggregated trade statistic by reporter, partner, product code and period, with a trade value. It is not one importer's tax return, one taxpayer filing or one individual ZIMRA declaration. For benchmarking purposes each row is treated as one "return" record, meaning one unit of processing work, which is what the lecturer asks: many rows is what matters.

3.4 Honest statement about the data

It is international trade statistics from partner databases, not ZIMRA data. It stands in for the records ZIMRA would process.
It has no duty column in the columns checked so far (Trade Value only, to be verified in the file). The duty estimate in the processing task is calculated by us from the trade value at a fixed assumed rate and is a simulated calculation, not real duty collected. This must be said openly.
It cannot tell us how ZIMRA's systems work, how long ZIMRA takes, or any Zimbabwean tariff, volume or deadline-rush pattern. It tells us only how a batch of this shape behaves on parallel workers.
Licence terms depend on the partner database chosen and are not yet confirmed. Until they are, the group should link to the source and not republish the downloaded files in GitHub.
4. Why it matters (Part d, support for Role 3 to 5)

Evidence still to be added by the group from a named public ZIMRA or ZIMSTAT source about deadline-period workloads. This was not researched here, so no claim is made. Do not invent a statistic.

5. Benchmark protocol

Task (identical every run). For each record in the fixed batch:

Validate: the Trade Value field is present, parses as a number and is not negative.
Compute estimated duty = Trade Value x a fixed assumed rate [state the rate and say it is an assumption, e.g. 10 percent].
Flag the record as high-value if Trade Value exceeds a fixed threshold [state it].
Combine results into totals (record count, valid count, total trade value, total duty, high-value count).
Fixed batch. [N] rows from the first rows of [chosen WITS file name, database and year], the same file for every run, unmodified. N is to be chosen after checking the file size, so that the 1-worker run takes long enough to time reliably. If rows are repeated to reach N, the report must say so. Record the file name, size and a SHA-256 checksum.

Configurations. 1 worker (baseline T1), 2 workers (T2), 4 workers (T4), using Python's multiprocessing.Pool with a fixed chunk size in all runs.

Machine. One laptop for all runs: [model, CPU, physical cores and logical threads, RAM, OS, Python version]. Plugged in, same power plan, other apps closed.

Measurement.

Timer: time.perf_counter() around the processing step only (pool creation included, file loading excluded; if loading is timed, report it separately).
1 warm-up run discarded, then 5 timed runs per configuration, run in a mixed order so that heat or background tasks do not favour one setting.
Summary: median of 5 runs, with the minimum and maximum reported.
Speedup S = T1 / Tp. Efficiency = S / p, where p is the worker count.
Output equivalence: the combined totals and a hash of the sorted per-record output must be identical for 1, 2 and 4 workers.
6. Pre-run speedup prediction (dated 4 December 2026)

Using Amdahl's law, S(p) = 1 / ((1 - f) + f / p), where f is the parallel fraction. I estimate f is about 0.88: the per-record validation and arithmetic can run in parallel, while splitting the batch, collecting results and merging totals stay serial. That gives a theoretical S(2) of about 1.8 and S(4) of about 2.9. On Windows and macOS, Python's multiprocessing starts workers with the "spawn" method by default, which the Python documentation describes as rather slow compared with fork. Together with copying records between processes, this should push real speedup below the theory.

Workers

Predicted speedup

Predicted range

Predicted efficiency

2

about 1.7

1.3 to 1.9

about 0.85

4

about 2.5

1.6 to 3.2

about 0.62

I expect efficiency to fall as workers increase. The prediction would be wrong in these cases: a batch too small (speedup could be below 1), a laptop with fewer than 4 physical cores (4 workers would gain little over 2), or a memory-bound task. The prediction is not changed after the runs.

7. Hand-check plan (with Role 9)

Take 15 fixed rows (the first 15 data rows after the header, or 15 rows picked by a rule written down before running). For each, compute estimated duty and the high-value flag by hand or calculator, put them in a table, and compare with the program output. All 15 must match.

8. Risk and Plan B

Risk: parallel runs show no speedup, or are slower, because overhead dominates. Plan B: report this honestly with an explanation based on start-up cost, chunk size and serial fraction, and repeat once with a larger batch to show where parallelism starts to pay off.
Risk: the file is too large for a student laptop. Plan B: use a fixed slice of the file (stated openly).
Lower-tech fallback: hand-calculate the expected time for a tiny batch using the 1-worker time per record and compare it with the measured result.
9. Dependencies on other roles

Roles 6 and 7: confirm the chosen WITS dataset, year, licence wording and columns.
Role 9: hand-check and success criteria.
Roles 2 to 5: theory (parallel processing, taxonomy, SMP, OS design) and the Part d evidence.
Role 1: build/test plan and Objective 3 in the one-page Group5_Scoping.docx.
Role 10: repository file placement (docs/benchmark-protocol.md) and the AI use log.
11. References

Amdahl, G.M. (1967). Validity of the single processor approach to achieving large scale computing capabilities. AFIPS Conference Proceedings (Spring Joint Computer Conference), 30, 483-485.
Gustafson, J.L. (1988). Reevaluating Amdahl's law. Communications of the ACM, 31(5), 532-533.
Jeong, C., Kim, S., Park, J. and Choi, Y. (2022). Customs Import Declaration Datasets. arXiv:2208.02484. https://arxiv.org/abs/2208.02484 (code and data: https://github.com/seondong/customs-declaration-datasets)
HM Revenue and Customs (2023). Customs declaration volumes for international trade in goods in 2022. https://www.gov.uk/government/statistics/customs-declaration-volumes-for-international-trade-in-goods-in-2022/customs-declaration-volumes-for-international-trade-in-goods-in-2022
Python Software Foundation. multiprocessing: Process-based parallelism (Python 3 documentation). https://docs.python.org/3/library/multiprocessing
Stallings, W. Computer Organization and Architecture (use the edition set for SCS 1216; chapter on parallel processing and multiprocessors).
Tieu, Q., Ayo, J.O. and Jouste, M. (2023). The Uganda Revenue Authority trade data. WIDER Technical Note 2023/4. Helsinki: UNU-WIDER. https://doi.org/10.35188/UNU-WIDER/WTN/2023-4
World Bank (n.d.). World Integrated Trade Solution (WITS): Data Download. https://wits.worldbank.org/datadownload.aspx?lang=en
Zimbabwe National Statistics Agency (ZIMSTAT) (2026). External Trade Statistics, March 2026 (EXTERNAL_TRADE_03_2026.pdf). https://www.zimstat.co.zw/wp-content/uploads/Macro/Trade/2026/03/EXTERNAL_TRADE_03_2026.pdf

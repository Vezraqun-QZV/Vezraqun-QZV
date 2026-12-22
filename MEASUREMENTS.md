[Overview](README.md) · [Testing](DEVELOPMENT_STATUS.md) · [Design](TECHNICAL_OVERVIEW.md) · [Integration](INTEGRATION.md)

# Performance and recovery measurements

**22 December 2026 · Private experiments on one host**

The three experiments cover **712 timing samples**. The first compares two ways of reading the same payment history. The other two measure the time taken by additional accounting and recovery checks. Each result applies to the operation tested on one computer.

## Checking the entire payment index

![The median for single reads was 368.4 ms. Batched reads took 193.5 ms. Each method examined 2,050 blocks per run.](assets/index.png)

Each method reopened the same payment index and examined all **2,050 blocks**. Switching from individual reads to bounded groups reduced repeated database work. The original index file remained byte-identical. Each method ran four times, with the order reversed in alternating pairs. Operating system file caches were left in place.

| Method | Fastest | Median | Slowest |
| --- | ---: | ---: | ---: |
| Single reads | 362.4 ms | 368.4 ms | 376.5 ms |
| Batched reads | 188.0 ms | 193.5 ms | 199.6 ms |

**Check the calculation.** Sort the four timings for each method and average the middle two. Divide the difference between medians by the single-read median. The result is a **47.5% reduction in elapsed time** for this operation. Replaying the full node separately took 65.08 seconds. The 47.5% figure applies specifically to reopening and checking the payment index.

[Inspect all eight runs](evidence/index-reopen.csv)

## Measuring accounting and recovery checks

![A dot plot of pool and history-repair latencies. Added checks increased pool p50 from 16.122 to 16.860 ms and repair p50 from 15.186 to 20.525 ms.](assets/cost.png)

| Local operation | Observations per version | Baseline p50 | Revised p50 | Baseline p95 | Revised p95 |
| --- | ---: | ---: | ---: | ---: | ---: |
| Pool work assignment | 256 | 16.122 ms | 16.860 ms | 18.617 ms | 18.949 ms |
| Empty-chain history repair | 96 | 15.186 ms | 20.525 ms | 18.999 ms | 25.429 ms |

- **Pool work assignment.** Four local workers exercised a change to share accounting. The difference between the two 50th percentile (p50) times for template handling was 0.738 ms.
- **Empty-chain history repair.** Keeping an additional recovery record used 8 KiB per test store and added about 5.34 ms at p50 for an empty chain. This gives us a baseline for larger histories.

Each experiment ran in the order baseline, revised, revised, baseline. For the chart, each dot marks one measured duration. Only horizontal position represents time. Vertical spacing separates overlapping dots.

**Check the percentiles.** In [the 704 timing samples](evidence/validation-cost.csv), group by experiment and variant, combine the two runs and sort each group by elapsed milliseconds. Use the nearest-rank rule, counting from one and rounding the desired fraction times the sample count up to the next whole position. For 256 observations, p50 is position 128 and p95 is position 244. This convention differs slightly from averaging the middle two values in the index experiment.

The samples describe the tested software versions on one computer. Storage hardware, workload and network traffic can affect timing. [See the planned scalability and storage comparisons](TECHNICAL_OVERVIEW.md#scalability-and-storage).

## Correctness under interrupted work

| Starting queue | Path | Reconciled in operation | Still waiting | Reconciled on final scan |
| ---: | --- | ---: | ---: | ---: |
| 0 | Submission | 0 | 0 | 0 |
| 1 | Worker | 1 | 0 | 0 |
| 16 | Submission | 16 | 0 | 0 |
| 17 | Submission | 17 | 0 | 0 |
| 17 | Worker | 17 | 0 | 0 |
| 33 | Worker | 33 | 0 | 0 |

Across these six runs, the two paths reconciled all **84 queued entries**. Each final scan confirmed an empty queue. The test kept financial release on hold throughout, so reconciling a record could never trigger a payout in these runs.

[Inspect the recovery records](evidence/pool-recovery.csv)

## Checking the results

The three CSV files provide the observations needed to recalculate these summaries. They contain timings, counts and test outcomes. Repeating the underlying experiments independently would also require the software, test inputs and a separate environment.

[Read the testing report](DEVELOPMENT_STATUS.md) · [Return to the project](README.md)

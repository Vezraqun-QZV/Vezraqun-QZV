[Overview](README.md) · [Design](TECHNICAL_OVERVIEW.md) · [Measurements](MEASUREMENTS.md) · [Integration](INTEGRATION.md) · [Safety](SECURITY.md)

# Payment recovery and synchronization

**Engineering update 02 · 22 December 2026 · Private testing**

Our first report covered how two signing roles approve the same payment. This update follows what happens after signing. Can a wallet recover every payment? Can two nodes agree on the chain when a batch arrives in pieces? Can a pool resume work without crediting the same submission twice?

The project has recorded **361 locally verified engineering assignments**. Each assignment can include several checks. The results below come from project-run tests with disposable data. Staged results describe candidate software. Independent review and release authorization are separate decisions.

## Payment history after a restart

The wallet history reader resumed from block 96 after an interrupted write. Even with just one result per page, it returned both payments in block 102. It tracked each payment’s position within the block, so it could resume between the two entries.

![One block containing payments A and B is replaced by two blocks containing A and B separately.](assets/history.png)

When the node switched branches, the reader found the payments at heights 102 and 103, with two confirmations and one confirmation respectively. It also rejected an incomplete backup.

In a separate staged recovery exercise, the reader restored both payments, preserved the original database and kept settlement on hold. The recovery and Windows display checks passed. A further isolated run completed two consecutive batches with four Windows worker processes. The second batch began after the first verification record was saved.

## Synchronizing eight blocks across a transfer limit

Each of the eight test blocks occupied 299,374 bytes. The blocks carried **64 signed test payments** in total. Seven fit within the 2 MiB transfer budget. The readers had to account for the eighth block separately.

The corrected readers continued from the last validated block across both the routed and separate-process paths. Both reached the expected chain tip at height 171. This exercise checked that the receiving node could account for every block even when the first batch was shorter than requested.

## Pool recovery and credit

A worker stopped with two results waiting for reconciliation. Recovery accounted for both, rejected a duplicate and excluded 17 stale submissions from credit. Six additional recovery runs covered queues from zero through 33 entries. The final scan found no work left in any of those runs.

[Inspect the six recovery runs](evidence/pool-recovery.csv) · [Read the operator implications](INTEGRATION.md)

## Keeping balances current

Staged checks covered delayed replies, missing spend records and interrupted recovery. The wallet withheld stale balances and kept uncertain transfers reserved. In two restore tests, the service recognized an older database even though the reported chain tip matched.

The scope of this protection matters. Detecting a rollback depends on retaining a trustworthy record of the newer state. Restoring all trusted copies together can remove that evidence.

## Platform results

| Environment | Private test results |
| --- | --- |
| Windows x64 | Wallet history, QR display, encrypted backup recovery and restart checks |
| Ubuntu 24.04 x86-64 under WSL2 | Offline node replay and command-line wallet checks on the same computer |
| Windows and Ubuntu | Each recovered the other environment’s disposable backup and checked both signing roles |
| NVIDIA | Local reference comparisons and light-mode checks |
| Private nodes and pools | Process isolation, chain changes, restarts and accounting checks |

Two builds of the offline kits were compared byte for byte. The local installation exercise covered 102 blocks, upgrade, rollback and data preservation.

## How we check corrections

A follow-up internal review examined the local evidence for three corrections covering pool pause controls, work admission and database recovery. A separate migration rehearsal replayed 31 transitions using 62 prior records and preserved all 361 existing verification records.

## Engineering priorities

The next comparisons will focus on larger payment indexes, storage growth and recovery when work moves between hosts. We plan to compare the reconstructed payment history with the original signed records, count the disk space used and time the return to a usable wallet view.

[Read the scalability and storage plan](TECHNICAL_OVERVIEW.md#scalability-and-storage) · [Check the timing data](MEASUREMENTS.md)

## Earlier evidence

[Update 01 · 21 December 2026](https://github.com/Vezraqun-QZV/Vezraqun-QZV/blob/e20478c2fbf464f89f85896089ce1113ccb7935a/DEVELOPMENT_STATUS.md) documented the local signing exercises. They included rejection of 60 invalid signed cases, 54 approval refusals and a separate 256-line payout exercise. Those historical figures are reported separately from this update.

[Return to VEZRAQUN](README.md) · [Check availability](SECURITY.md)

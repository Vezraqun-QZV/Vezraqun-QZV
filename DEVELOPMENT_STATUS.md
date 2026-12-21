# VEZRAQUN (QZV) — Development Status

[Project home](README.md) · [Technical overview](TECHNICAL_OVERVIEW.md)

**Evidence date: 21 December 2026 | Stage 10.14 local test report**

> **LOCAL CHECKS PASSED — STAGE INCOMPLETE. Public testnet: HOLD. Mainnet: HOLD.**

This is a public engineering summary of the supplied internal Stage 10.14 evidence, its retained Stage 10.13 regression and Master Blueprint v1.7. The underlying fixture runs and report were produced by the project; the figures are not independent assurance or a public network benchmark. The report identifies the blueprint and acceptance catalog by digest; both match the supplied files, and its prior report digest matches the supplied Stage 10.13 report. It retains the full 61-case original acceptance register and explicitly records zero formal approvals. The full internal test package, raw report and private blueprint are not distributed here.

## Current evidence

| Field | Stage 10.14 report |
| --- | --- |
| Recorded run | 2026-12-21 20:35:05 UTC |
| Environment | Windows x64; Node.js v26.12.1 |
| Scope | Local QCA change allocation and multi-owner Dual IntentSeal; separate synthetic fixtures |
| Local checks | Pass (`passed: true`, `localChecksPassed: true`) |
| Linux reference comparison | Matched (`linuxMatch: true`) |
| Previous Stage 10.13 regression | Matched, including its complete nested regression |
| Final integrity | Pass |
| Original acceptance cases retained | 61 |
| Formal approvals granted | 0 |
| Stage marked complete | No |
| Live transfers / public network / issuance / mining in this run | No |
| AMD validation | Deferred to testnet preparation |
| Public testnet stability / external operators verified | 0 days / 0 |
| Production approval | Not granted |

The reference to a fixed history is important: the reported block and payment figures are synthetic local ledger and custody evidence, not real mined balances, external exchange integration, or production settlement.

## Stage 10.14: QCA change allocation and multi-owner Dual IntentSeal

This verification concentrates on wallet address allocation and the transaction authorization boundary. It tests the authenticated change range, the persistent allocation state, multi-owner authorization, signer disagreement and protection of earlier held records.

| Verification | Reported local result |
| --- | --- |
| Authenticated finite change range | Four unique change indexes; stale backup refused and two changed signatures refused |
| Commit interruption / lost response | Two forced exit boundaries; reopened and resolved the interrupted allocation |
| Concurrent copies of same request | Four workers: one NEW allocation; three KNOWN results |
| Concurrent distinct requests for same index | Four workers: one NEW allocation; three STALE results |
| Request collisions and finite range | Two collision refusals; range exhaustion reached safely |
| Rolled-back restore | Stale restore held across restart; four damaged-record fixtures checked |
| Public derivation and reference payments | Eight public paths (four matching earlier paths); two Python payment fixtures; eight signatures total |
| Negative signed fixtures | 60 negative cases: 4 witness-count, 12 owner-order, 26 role-A signature, 12 role-B signature and 6 unknown-parent cases |
| Multi-owner payment | Three inputs, two owners, four required signatures; two local signing workers |
| Adversarial approval | 54 local refusals; signer disagreement blocked; missing/swapped approvals, owner errors, wrong payment signature and spent-after-approval cases exercised |
| Local admission | One workflow accepted; zero broadcasts |
| Prior record protection | Earlier deposit and outbox holds both preserved; no public issuance |

The local evidence exercises specific QCA and Dual IntentSeal requirements, including finite address allocation, conflicting requests, recovery protection, complete payment approval and multiple owners. It does not establish production-grade signers, independent display verification or external inventory reconciliation. No real transaction or public network operation is represented.

## Retained Stage 10.13 regression: transaction dispatch and recovery

The replayed Stage 10.13 scope exercises failures expected in a payment system, including tampering, crash recovery, contention and replies lost after a local recipient has committed work.

| Verification | Reported result |
| --- | --- |
| Prior ledger isolation | Held Stage 10.12 deposit ledger preserved read-only; separate payout inputs used |
| Signed payment preparation | 256 invoice lines in two plans (255 + 1); two change outputs; signed-byte and transaction-ID comparisons against Python |
| Plan and signed-byte mutation handling | 10 changed-plan cases and 5 changed-byte cases refused |
| Damaged persistence handling | 11 damaged-row cases refused |
| Interrupted reservation | Forced interruption after 101 invoice-line writes; rollback across five tables |
| Request identity collision | Review hold preserved across restart |
| Concurrent dispatch | Four local senders exercised |
| Lost reply handling | Recovery by transaction ID; two deliveries and zero automatic resends |
| Invoice reconciliation | 256 lines; distinct receipt output indexes checked |
| Conflict / detach / recovery | Two confirmations, two detaches, two restored locks and two review holds; prior deposit hold preserved |

The outbox and reconciliation behavior is intended to prevent unsafe blind retries or release of uncertain inputs. These results cover the named fixtures; real custody providers, external venues and live chain conflicts remain separate tests.

## Retained nested regression evidence

Stage 10.14 replays Stage 10.13 and the prior verification lineage. The following results are reported in nested regression records; they are not new independent network tests.

| Area | Reported fixture evidence |
| --- | --- |
| QCA address separation | Four valid derivation paths; 12 cross-lock refusals and 24 mixed-child refusals |
| Dual authorization | Two local workers; 16 local refusals; divergent approval blocked; missing or swapped approval blocked in three cases; one locally accepted workflow, zero broadcasts |
| Fixed-history synchronization | 2,048 blocks matched; final fixed state contains 4,095 UTXOs |
| Large transaction / block fixtures | 48 accepted and confirmed transactions; serialized signed block of 2,064,574 bytes |
| Witness / aggregate limits | Valid fixture with 1,024 outputs accepted; 1,025-output fixture refused by aggregate limit |
| Journal and recovery | Crash boundaries exercised; credits, reversals and reinstatements recorded; stale cursor and invalid archive cases refused |
| Network recovery | Local loopback synchronization, interrupted transfer, valid branch selection and recovery exercised; no multi-host production stability claimed |

## Release gates still open

| Workstream | Required evidence before the applicable release decision |
| --- | --- |
| Current stage review | Review Stage 10.14 Windows evidence and continue the required follow-on verification; retain unresolved cases |
| Signing and wallet production integration | Live change derivation, independent display, external inventory reconciliation, qualified production providers, independent signer behavior, device recovery and real wallet UI |
| Custody / payment operations | Production outbox, live conflict reconciliation, independent change feeds, external exchange withdrawal and recovery testing |
| Network robustness | Sustained multi-host synchronization, full-sized traffic, pruning, persistent cursors and independent archive recovery |
| Mining | Named independent miner and pool integration; AMD hardware validation in testnet; measured GPU efficiency and concentration review |
| Genesis | Public genesis rehearsal with a live pinned beacon; postpone on failure |
| Assurance | Independent implementations or reference validation, scoped review/audits, resolution and retesting of high/critical findings |
| Public stability | At least 30 stable public testnet days after final consensus change, including a seven-day mining distribution record |
| Operator independence | At least three independent node operators and three independently controlled mining operators across at least two providers or networks |
| Final release | Frozen launch materials and public notice at least 14 days before activation, independent evidence, recorded release decision |

The above requirements are distinct from the local test result. Reproduction of a fixture on two environments does not establish independent ownership of infrastructure, public stability, or audit approval. The development team does not count incomplete, deferred or unrun cases as passes.

## What's next

1. Continue the gated local verification work and document corrected runs and outstanding requirements.
2. Publish the official website and additional project repositories following successful completion of the relevant ongoing verification requirements and a recorded release decision.
3. Prepare and independently validate the public testnet, including custody, external interoperability, mining and recovery.
4. Announce mainnet only after the separate mainnet acceptance gates, security review and necessary public notice.

Neither a release date nor a claim of production readiness is made in this update. Later stages will be reported only once supporting evidence has been reviewed.

Official development announcements are published on [BitcoinTalk](https://bitcointalk.org/index.php?topic=5603575.0), [X](https://x.com/VEZRAQUN) and [Reddit](https://www.reddit.com/user/VEZRAQUN/).

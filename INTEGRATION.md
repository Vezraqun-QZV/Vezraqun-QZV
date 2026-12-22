[Overview](README.md) · [Testing](DEVELOPMENT_STATUS.md) · [Design](TECHNICAL_OVERVIEW.md) · [Safety](SECURITY.md)

# Payment and pool integration

**22 December 2026 · Private integration tests**

For a merchant, seeing a payment and deciding to release goods are two different steps. For an exchange, the same distinction applies to crediting deposits. The following examples use disposable test payments and describe expected behavior for future integrations. This brief provides no live endpoints or partner approvals.

## Exchanges and payment processors

A deposit appears on screen. Then the node disconnects. What can the receiving service safely conclude?

| Observation | Expected handling | Private evidence |
| --- | --- | --- |
| A payment first appears | Identify each output separately and retain its block context. | A local reader returned six payment outputs. |
| A block contains two payments | Page through both positions, including across a restart. | The reader found both payments from block 102 using one-row pages. |
| The verification source disconnects | Mark the current result unknown and hold any decision that depends on it. | A two-process test returned an unknown state on disconnect. |
| The chain changes | Recheck the inclusion block and confirmations. Reject stale results even if a displayed height looks familiar. | One payment moved to a different block. The two payments subsequently had different depths. |
| A withdrawal reply goes missing | Reconcile the existing request before any retry. Keep the affected amount reserved. | In an earlier dispatch exercise, four local senders produced two deliveries and no automatic resends. |

The staged wallet withheld delayed results when it could no longer confirm the current chain view.

### Reward maturity and deposit review

The candidate rules use **100 blocks for reward maturity**. Separately, private exchange exercises evaluate **100 confirmations as an initial deposit review threshold**. These checks answer different questions. Neither threshold guarantees finality or authorizes a financial transfer.

## Custody and commercial operations

Two signature algorithms on one device do not create two independent operators. Before considering custody, an institution would need to evaluate role separation, trusted displays, access control, transaction reconstruction, protected backups, independent reconciliation and incident response.

A useful review starts with three questions.

1. Can the operator independently verify the exact inputs, recipients, change and fee that each role approved?
2. Can a recovery process distinguish a current backup from a consistent but old one when all local copies agree?
3. Can operations keep an uncertain transfer on hold across a restart and a chain change without releasing or reserving it twice?

The rollback check depends on a trusted record of the latest state. An institution evaluating custody should account for the case where every local copy is restored together. This brief describes private tests and offers no custody service.

## Mining pools and node operators

| Operator concern | Observed in private testing |
| --- | --- |
| Duplicate credit | The pool reconciled interrupted work, rejected a repeated submission and excluded stale shares. |
| Pause controls | A staged correction preserved a pause across restart and stopped issuing new jobs when verification failed. |
| Chain selection | Local nodes retained the current chain on equal work, rejected invalid proofs and recovered after disconnection. |
| Mining verification | Local NVIDIA comparisons checked selected proofs against reference results. |

The mining design targets GPUs. These tests examine verification and accounting behavior. They do not estimate earnings or sustained mining performance.

## Questions we welcome

Which evidence does your deposit system require after a reorganization? How do you reconcile a lost withdrawal acknowledgment? Which recovery and hardware cases would your pool need to reproduce? General answers and public test methodology are useful. Please keep infrastructure details, credentials and customer records private.

[See the six recovery scenarios](MEASUREMENTS.md#correctness-under-interrupted-work) · [Review the platform results](DEVELOPMENT_STATUS.md#platform-results)

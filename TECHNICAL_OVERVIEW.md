[Overview](README.md) · [Testing](DEVELOPMENT_STATUS.md) · [Measurements](MEASUREMENTS.md) · [Integration](INTEGRATION.md) · [Safety](SECURITY.md)

# Technical overview

**VEZRAQUN (QZV) · Proposed protocol · 22 December 2026**

VEZRAQUN is an independent proof-of-work blockchain in development. It tracks value as unspent transaction outputs (UTXOs). A payment consumes earlier outputs and creates new ones. The design separates two questions. **Who authorized the payment?** And **which valid chain currently contains it?**

## One address with two signing roles

Quantum Compartmentalized Authorization (QCA) uses two separately generated secret root families on one device. For each address the wallet derives a different child key from each family. A network-bound SHA3-512 commitment identifies the composite public key. The intended result is one address for the recipient and two mandatory signing roles for spending.

| Property | Role A | Role B |
| --- | --- | --- |
| Algorithm | ML-DSA-87 | SLH-DSA-SHA2-256s |
| Mathematical basis | Module lattices | Stateless hash-based signatures |
| Specification | [NIST FIPS 204](https://csrc.nist.gov/pubs/fips/204/final) | [NIST FIPS 205](https://csrc.nist.gov/pubs/fips/205/final) |
| Public key | 2,592 bytes | 64 bytes |
| Signature | 4,627 bytes | 29,792 bytes |

Both parameter sets target NIST security category 5. This classification applies to each signature scheme separately. The combined wallet design and its implementation require their own assessment.

## Dual IntentSeal

Each role reconstructs the payment from the referenced outputs and checks the network, inputs, recipients, amounts, change and fee. Both roles must approve the same payment. The node checks both signatures for each distinct owner, verifies that the inputs remain spendable and applies the ledger rules.

![Both ML-DSA-87 and SLH-DSA-SHA2-256s sign the same payment for one owner. The node requires both signatures and checks ledger validity.](assets/authorization.png)

**Worked example.** Alice spends two outputs and Bo spends one in a joint payment. The three inputs have two distinct owners. Alice supplies one signature from each of her two roles. Bo does the same. That makes four required signatures. Changing the recipient or fee requires fresh approval.

The earlier local signing exercise used this three-input, two-owner arrangement. It accepted one workflow locally and broadcast nothing. [Review the original test scope](https://github.com/Vezraqun-QZV/Vezraqun-QZV/blob/e20478c2fbf464f89f85896089ce1113ccb7935a/DEVELOPMENT_STATUS.md).

### How key separation works

| Event | Intended effect or remaining exposure |
| --- | --- |
| One child key is exposed | The other role must still sign. This depends on correct binding and a secure companion key. |
| Both child keys for one address are exposed | Outputs for that address are at risk. Other addresses depend on their own children and root secrecy. |
| An entire root is exposed | All children in that family are exposed. The other family remains essential. |
| Both roots or the active device are compromised | The entire wallet may be exposed. A common display or software fault could also mislead both roles. |
| Required recovery secrets are lost | Access may be permanently lost. The proposal includes no administrator override. |

QCA and Dual IntentSeal are project design names. The security model depends on correct key separation, accurate transaction displays and protection of both root families.

## Scalability and storage

Our goal is to keep payment verification practical as the chain grows, while preserving both signature checks. Our plan separates transaction size, verification time and disk use because each affects users differently.

**A practical example.** For one owner, the two public keys and signatures occupy **37,075 bytes** before framing. A payment that spends several outputs belonging to that owner uses a single signature pair. Bringing a second owner into the same payment adds another pair. The number of recipients is a separate variable.

### Current design parameters

| Parameter | Proposed value |
| --- | --- |
| Block interval target | 60 seconds |
| Maximum serialized block, including witnesses | 2 MiB |
| Signature pairs per block / transaction | 48 / 16 |
| Inputs / outputs per transaction | 128 / 256 |
| Block reward maturity | 100 blocks |
| Difficulty adjustment | ASERT-family proposal, two-hour half-life |

At 48 signature pairs, the public keys and signatures occupy 1,779,600 bytes of a 2,097,152-byte block. That leaves 317,552 bytes for the rest of the block. The pair limit and 60-second target imply a design ceiling of 48 single-owner transactions per target minute before other limits. A single transaction can pay several recipients. Public throughput would need to be measured separately.

### What we plan to measure

| Engineering question | Proposed comparison | Accuracy check |
| --- | --- | --- |
| How does wallet startup change as history grows? | Time index reopening and full replay at increasing block counts | Match every indexed payment against the verified chain |
| How much storage does a node use? | Track bytes per block and per payment separately for chain data, indexes and recovery records | Rebuild the index and compare balances, spend records and block references |
| How does payment composition affect capacity? | Vary the number of owners, inputs and recipients. Measure serialized bytes, verification time and recipients served per block | Require both signatures per owner and preserve exact fee and change accounting |
| How well does recovery scale? | Compare time to resume after a restart or host change across increasing history sizes | Detect skipped or duplicate payments and preserve reservations |

The [2,050-block index comparison](MEASUREMENTS.md#checking-the-entire-payment-index) provides a starting point. Checking the same history in batches reduced median reopening time by 47.5% on the test host. That result measures read time. The storage comparisons will measure disk use directly.

## Chain selection and GPU mining

Nodes check the complete proof of work, transactions, ownership and permitted issuance before crediting a branch with work. The candidate rule favors the greatest valid cumulative work and retains the current tip on equal work. A reorganization can remove an earlier payment even if the payment carried valid signatures.

The proposed mining baseline is [KawPoW](https://github.com/RavenCommunity/kawpowminer), with a network-specific work commitment and full CPU verification. The GPU Resilience Framework (GRF) tracks hardware efficiency, memory, concentration and rental exposure. Nodes verify the work itself. A proof does not identify the hardware that produced it.

The project has run local NVIDIA reference comparisons. A separate private development history reached height 7,502.

## Issuance and treasury

| Parameter | Proposed rule |
| --- | --- |
| Genesis issuance | 0 QZV |
| Initial subsidy | 3 QZV per block |
| Miners | 92% of subsidy, initially 2.76 QZV, plus 100% of fees |
| Founder-managed development treasury | 8% of subsidy, initially 0.24 QZV |
| Treasury purposes, as shares of total subsidy | 4% infrastructure, 2% exchange integration, 2% bounties |
| Halving interval | 2,000,000 blocks |
| Decimal precision | 8 places |
| Supply ceiling | 12,000,000 QZV |
| Scheduled issuance if fully claimed | 11,999,995 QZV under the proposed integer schedule |
| Presale, ICO and airdrop | None planned |

**Why the five-coin difference?** Each halving rounds the subsidy down to a whole multiple of 25 atomic units so the 92/8 split stays exact. Across 24 eras of 2,000,000 blocks each, rounding leaves 5 QZV unissued. The scheduled subsidy reaches zero at block 48,000,001.

The development share comes from future block subsidies. The proposal includes a public treasury address and expense reporting. These figures describe the proposed rules. Private tests issue no public QZV.

## Further reading

- [SHA-3 standard, FIPS 202](https://csrc.nist.gov/pubs/fips/202/final) and [SP 800-185, including KMAC](https://csrc.nist.gov/pubs/sp/800/185/final)
- [Ravencoin upstream](https://github.com/RavenProject/Ravencoin) and [KawPoW reference miner](https://github.com/RavenCommunity/kawpowminer)
- [Recovery tests](DEVELOPMENT_STATUS.md) · [Integration questions](INTEGRATION.md) · [Timing samples](MEASUREMENTS.md)

# VEZRAQUN (QZV) — Technical Overview

[Project home](README.md) · [Development status](DEVELOPMENT_STATUS.md)

**Public design summary | 21 December 2026 | Master blueprint v1.7 | Local Stage 10.14 evidence**

VEZRAQUN aims to make mandatory dual post-quantum authorization a native property of an independent Proof-of-Work network. This document describes the current engineering baseline, not a frozen production specification or an independent audit. The names QCA, Dual IntentSeal and GRF describe project architecture and engineering frameworks, not new standardized cryptographic primitives.

## 1. Cryptographic identity and spending authority

| Property | Role A | Role B |
| --- | --- | --- |
| Signature scheme | ML-DSA-87 | SLH-DSA-SHA2-256s |
| Standard | NIST FIPS 204 | NIST FIPS 205 |
| Foundation | Module lattices | Stateless SHA-2 hash-based signatures |
| NIST security category | 5 | 5 |
| Public key size | 2,592 bytes | 64 bytes |
| Signature size | 4,627 bytes | 29,792 bytes |

The owner identity is a canonical composite of both public keys, committed with a full 64-byte SHA3-512 hash that includes network identity. The address is not a decryption key or password. Validation requires the correctly bound composite owner, both valid signatures, and all normal transaction and consensus checks.

The two schemes are not interchangeable. No single-signature or legacy elliptic-curve fallback is planned. Distinct assumptions can reduce exposure to a failure of only one underlying signature family; security depends on the correct composition, the integrity of both implementations and the uncompromised companion component. Security categories do not add together to produce a numerical security guarantee.

## 2. Quantum Compartmentalized Authorization (QCA)

QCA is a single-device wallet architecture using two separately generated secret root families and domain-separated per-address derivation. The design uses independent operating-system cryptographic random draws, KMAC256 derivation, distinct role context, and separately assigned receiving and change branches. Optional device attributes are not counted as cryptographic entropy. No device identity, timestamp, or shared master signing secret is used as a substitute for independent random roots.

```mermaid
flowchart TD
    A["Independent root A"] --> C["Address-specific child A"]
    B["Independent root B"] --> D["Address-specific child B"]
    C --> E["ML-DSA-87 public key"]
    D --> F["SLH-DSA-SHA2-256s public key"]
    E --> G["Canonical composite public key"]
    F --> G
    G --> H["Network-bound SHA3-512 owner commitment"]
    H --> I["One QZV address"]
```

The wallet is designed to present one balance while maintaining distinct child-key pairs for different addresses. New receiving addresses can be issued, and fresh change is the default design. Stable deposit addresses may be retained; reuse increases exposure at that address.

| Threat or failure | Intended containment and remaining conditions |
| --- | --- |
| Only one child is exposed | One child cannot independently satisfy the dual signature rule if its companion remains secure. |
| Both children at one address are exposed | Funds controlled by that address are exposed. Other addresses depend on their own children and root secrecy. |
| One root is exposed | Its entire child-key family is exposed; the other root and algorithm must still remain secure. |
| Both roots, or full active-device compromise | The complete wallet may be exposed. Compartmentalization is not hardware isolation. |
| Missing root or damaged recovery kit | Refuse signing; no administrative bypass or unilateral recovery. Loss of required secrets may permanently prevent spending. |

Stage 10.14 reported successful local change allocation within an authenticated finite range, refusal of stale bounds and changed signatures, concurrent allocation without duplicating an index, lost-response recovery, and a persistent hold after a rolled-back restore. These results are locally scoped; production address issuance is disabled.

Encrypted root records, secure recovery-kit export and restore, signing-worker separation and local self-tests form part of the wallet design. Shared operating-system compromise, memory access, weak recovery credentials or shared implementation defects may defeat separation; a single device cannot provide the guarantees of independently controlled devices.

## 3. Dual IntentSeal: transaction intent, not blind signing

Both signing roles independently reconstruct the complete canonical payment from authenticated referenced outputs. The approved content binds the selected network, ordered inputs and outputs, amounts, owners, destinations, change and fee. Each role signs the owner-specific commitment using its distinct context. The node reparses and verifies the actual transaction bytes, checks spendability and validates both signatures.

```mermaid
flowchart TD
    T["Canonical payment + verified UTXOs"] --> A["Role A: reconstruct and approve"]
    T --> B["Role B: reconstruct and approve"]
    A --> C["ML-DSA-87 signature"]
    B --> D["SLH-DSA-SHA2-256s signature"]
    C --> V["Validate owner binding, both signatures and ledger rules"]
    D --> V
    V --> Q{"All conditions valid?"}
    Q -->|Yes| OK["Eligible for ledger admission"]
    Q -->|No| NO["Reject"]
```

All inputs and outputs must be covered. The first-release design excludes partial sighash modes. Missing, substituted or ambiguous witnesses, conflicting inputs, and changes to authorized payment details must fail validation. A changed payment requires new authorization, not reuse of the prior approvals.

In Stage 10.14, two reference-payment fixtures exercised eight signatures and eight public paths. Two local signing workers exercised a three-input, two-owner payment requiring four signatures. The report records 54 local refusals, blocked signer disagreement and one locally accepted workflow with no broadcast. This strengthens the local evidence for QCA and Dual IntentSeal without establishing independent production signers, real wallet display integrity or public network security.

A witness pair is grouped per distinct spent owner within a transaction: multiple inputs from one owner can share one pair, but separate owners require separate pairs. This limits avoidable repetition without weakening the mandatory dual-signature rule.

## 4. Native consensus and mining

The proposed first release is a deterministic UTXO payment chain with checked integer accounting. The validator checks every transaction, exact permitted issuance and the complete proof of work. Chain selection uses validated cumulative work rather than height alone; state changes and branch recovery are designed to be transactional.

The mining baseline is KawPoW with its upstream lineage acknowledged. A network-specific header commitment binds work to VEZRAQUN; the project does not claim a newly invented mining algorithm. NVIDIA/CUDA and AMD/OpenCL qualification are planned, with mandatory CPU-side complete proof verification.

**GPU Resilience Framework (GRF)** is the engineering and operational program for monitoring hardware efficiency, verification correctness, memory requirements, hashpower concentration, rental exposure and the need for reviewed future changes. It does not guarantee hardware exclusivity or permanent ASIC immunity. A valid mathematical proof cannot identify with certainty which hardware produced it.

The design explicitly separates ownership authorization from chain security. Majority-work attacks, network partitions, eclipse attacks, resource exhaustion and operational failures are not defeated merely by choosing post-quantum signatures.

### Candidate consensus limits

| Parameter | Prototype baseline |
| --- | --- |
| Target interval | 60 seconds |
| Difficulty | ASERT-family adjustment, proposed two-hour half-life |
| Max serialized block | 2 MiB, including witnesses |
| Maximum authorization pairs per block / transaction | 48 / 16 |
| Maximum inputs / outputs per transaction | 128 / 256 |
| Coinbase maturity | 100 blocks |

These are candidate limits for validation before a consensus freeze, not a public performance promise. Dual Category 5 authorization has a substantial bandwidth, storage and verification cost: the two public keys and signatures total 37,075 bytes per distinct spent owner before framing. With a 60-second target and one pair per non-coinbase transaction, the pair cap implies at most 48 such transactions per block (0.8 transactions per second), before other limits. Batching can increase payments per transaction, not the transaction cap. Throughput, end-to-end latency and resource usage require sustained testing.

## 5. Issuance and launch baseline

| Parameter | Current design |
| --- | --- |
| Genesis issuance | 0 QZV |
| Initial block subsidy | 3 QZV |
| Initial miner / development shares | 2.76 / 0.24 QZV, plus all fees to miner |
| Subsidy split | 92% miners / 8% founder-managed development treasury |
| Transaction fees | 100% to miners |
| Halving interval | 2,000,000 blocks |
| Supply ceiling | 12,000,000 QZV |
| Exact scheduled issuance | 11,999,995 QZV under the proposed integer rules |
| Decimal places | 8 |
| Presale / ICO / airdrop | None planned |

The documented treasury allocation is 4% of total subsidy for infrastructure, 2% for exchange integrations and 2% for bounties. The treasury share is a future issuance rule, not a genesis allocation. The goal is to publish the treasury address and expense ledger. The bootstrap design uses a preannounced future public randomness beacon and a frozen genesis manifest; the beacon introduces a separate availability and trust assumption and does not establish perfectly equal access.

No EVM, bridges, staking, general-purpose script engine, privileged recovery key or founder-controlled finality is planned at genesis. Final parameters, licenses, name clearance and launch requirements still need review.

## 6. Threat model and security claims

The design addresses classical and quantum-era signature forgery risk by requiring two distinct post-quantum schemes through mandatory dual authorization. A compromise limited to one key or signature family is intended not to authorize spending by itself. Address-level compartmentalization and transaction binding add defenses against key reuse exposure and modified transaction intent.

This protection is conditional. Neither the algorithms nor the implementation are proven immune to every future quantum computer or advanced automated adversary. Attacks through the operating system, both roots, signing software, dependency supply chain, compromised user interface, weak backup credentials, implementation flaws, novel cryptanalysis or network consensus can remain possible. Quantum-assisted search may also affect mining economics in ways that are not yet established.

Use of NIST-standardized algorithms is not NIST certification of VEZRAQUN. QCA, Dual IntentSeal and GRF are project design names, not third-party certifications. There is no public mainnet or independent audit claimed.

## 7. Standards and references

- [NIST FIPS 204 — Module-Lattice-Based Digital Signature Standard](https://csrc.nist.gov/pubs/fips/204/final)
- [NIST FIPS 205 — Stateless Hash-Based Digital Signature Standard](https://csrc.nist.gov/pubs/fips/205/final)
- [NIST FIPS 202 — SHA-3 Standard](https://csrc.nist.gov/pubs/fips/202/final)
- [NIST SP 800-185 — SHA-3 Derived Functions, including KMAC](https://csrc.nist.gov/pubs/sp/800/185/final)
- [Ravencoin upstream repository](https://github.com/RavenProject/Ravencoin)
- [KawPoW miner upstream repository](https://github.com/RavenCommunity/kawpowminer)

The standards references establish the algorithm specifications, not production conformity of this project. Implementation details, consensus parameters and performance will be released through the appropriate repositories after verification and release review.

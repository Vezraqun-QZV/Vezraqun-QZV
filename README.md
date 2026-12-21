<div align="center">
  <img src="logo.webp" alt="VEZRAQUN QZV project logo" width="260">

  # VEZRAQUN (QZV)

  **An independent Layer 1 blockchain engineered around dual post-quantum authorization.**

  GPU-oriented Proof-of-Work · Quantum Compartmentalized Authorization · Dual IntentSeal

  **Development status: Local validation in progress | Public testnet and mainnet on hold**

  [Technical overview](TECHNICAL_OVERVIEW.md) · [Development status](DEVELOPMENT_STATUS.md) · [BitcoinTalk](https://bitcointalk.org/index.php?topic=5603575.0) · [X](https://x.com/VEZRAQUN) · [Reddit](https://www.reddit.com/user/VEZRAQUN/)
</div>

---

## The project

VEZRAQUN (QZV) is a native cryptocurrency and independent UTXO-based Layer 1 blockchain being developed to reduce reliance on a single cryptographic authorization mechanism. Its design combines two distinct NIST-standardized post-quantum signature algorithms with address-level key compartmentalization, full-transaction approval and independently verifiable proof of work.

The objective is not merely to replace a conventional signature algorithm. It is to design a complete authorization architecture in which compromise of a single signing component is insufficient to spend funds, provided the companion scheme, its secrets, address binding and implementation remain secure.

This is the official **public project information repository**. The blockchain implementation, public testnet services and official website are not being released through this repository at this stage.

## Architecture at a glance

| Component | Design baseline |
| --- | --- |
| Native currency | **QZV** |
| Ledger | Independent UTXO-based Layer 1 |
| Authorization A | ML-DSA-87 (NIST FIPS 204; module-lattice-based) |
| Authorization B | SLH-DSA-SHA2-256s (NIST FIPS 205; stateless hash-based) |
| Wallet architecture | Quantum Compartmentalized Authorization (QCA) |
| Transaction approval | Dual IntentSeal; mandatory A **and** B authorization |
| Address commitment | SHA3-512 over a canonical composite public key and network identity |
| Mining | GPU-oriented KawPoW baseline; full CPU verification |
| Mining resilience | GPU Resilience Framework (GRF) |
| Target block interval | 60 seconds (provisional design) |
| Genesis allocation | 0 QZV; no premine, presale or airdrop planned |
| Development team structure | Multi-level |
| Release stage | Local engineering and verification; no public network |

### Why two cryptographic families?

ML-DSA-87 and SLH-DSA-SHA2-256s are based on different cryptographic foundations. Both use NIST security Category 5 parameter sets. A valid QZV spend is designed to require both signatures bound to the same owner and payment intent; one signature is not a substitute for the other.

### Quantum Compartmentalized Authorization (QCA)

QCA is the project-specific wallet architecture that derives separate child signing keys from two independently generated root families. Each address commits to a distinct pair. The objective is to contain a child-key compromise at the applicable address rather than automatically exposing unrelated addresses. The two root families reside on one device; full device or dual-root compromise remains a serious threat.

### Dual IntentSeal

Both signing roles independently reconstruct and approve the entire payment, including referenced outputs, destination, amount, change and fees. The node then validates both signatures against the canonical transaction and owner commitment. A mismatched, incomplete or modified approval must not authorize the spend.

### A security architecture, not an immunity claim

The use of different post-quantum primitives, separate key families and mandatory dual authorization is intended to make key compromise and cryptographic forgery more difficult, including against future quantum-assisted cryptanalysis and advanced automated attacks. No system can honestly guarantee immunity to all future attacks. Compromised devices, software defects, shared dependencies, future cryptanalytic discoveries and majority-work attacks remain distinct risks.

Read the [technical overview](TECHNICAL_OVERVIEW.md) for the design, limits and threat boundaries.

## Designed for transparent issuance

The current specification calls for a fair launch with no genesis allocation. Scheduled subsidy is split **92% to miners and 8% to a founder-managed development treasury**; miners receive all transaction fees. The development share is not a premine: it is a disclosed portion of future block subsidies. The proposed supply ceiling is 12,000,000 QZV, with exact scheduled subsidy issuance of 11,999,995 QZV if all rewards are claimed under the current rules. The initial subsidy is 3 QZV, subject to the documented halving schedule.

All parameters remain subject to verification and formal consensus freeze before public launch.

## Engineering and validation

**Evidence snapshot: 21 December 2026 — Stage 10.14, local verification.**

The latest supplied Windows x64 Stage 10.14 report records a successful local QCA change-allocation and multi-owner Dual IntentSeal run, agreement with the Linux reference, and replay of Stage 10.13 with its full nested regression. The Stage 10.14 gate itself remains incomplete. The test program retains all 61 original acceptance cases, with no formal approvals granted in that report.

| Selected evidence | Reported local result |
| --- | --- |
| QCA change allocation | Four unique change indexes; authenticated range, stale backup and rollback protection exercised |
| Multi-owner Dual IntentSeal | Eight public paths; two reference payments, eight signatures total; 54 local approval refusals |
| Adversarial signed fixtures | 60 negative witness, owner-order, signature and parent cases refused |
| Local dispatch | One multi-owner workflow accepted; zero broadcasts |
| Fixed-history synchronization regression | 2,048 blocks; final state of 4,095 unspent outputs |
| Retained Stage 10.13 signed payout fixture | 256 invoice lines split across two transaction plans |
| Retained Stage 10.13 concurrent dispatch and lost replies | Four local senders; two deliveries; zero automatic resends |
| Retained Stage 10.13 tamper rejection | 10 changed plans, 5 changed signed-byte cases and 11 damaged-row cases refused |
| Retained Stage 10.13 interruption and recovery | Partial reservation rolled back; uncertain and conflicting inputs held for review |
| Release decision | Public testnet: HOLD; mainnet: HOLD |

These are controlled fixture results, not a live network benchmark, audit, public blockchain balance, production transaction record or guarantee of security. The [development status](DEVELOPMENT_STATUS.md) documents scope and remaining blockers.

## Release policy

We will launch the official website and introduce additional project repositories after the ongoing verification program is successfully completed and the relevant release decisions are recorded. Subsequent public testnet and mainnet announcements will be made only when their respective acceptance gates have been satisfied.

No mainnet date is currently announced. No real funds should be sent to this project in reliance on this information repository. No official wallet or miner downloads are distributed here.

## Official channels

- **BitcoinTalk:** [Official pre-announcement](https://bitcointalk.org/index.php?topic=5603575.0)
- **X:** [@VEZRAQUN](https://x.com/VEZRAQUN)
- **Reddit:** [u/VEZRAQUN](https://www.reddit.com/user/VEZRAQUN/)
- **Project communication:** [vezraqun.communicate@gmail.com](mailto:vezraqun.communicate@gmail.com)
- **Official website:** Planned following successful completion of ongoing verification.

Constructive technical questions and responsible security feedback are welcome.

---

<div align="center">
  <strong>VEZRAQUN (QZV)</strong><br>
  Security before launch. Evidence before claims.<br>
  Built for the post-quantum era.
</div>

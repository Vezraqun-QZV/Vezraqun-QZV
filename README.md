![VEZRAQUN QZV. Two signatures. One payment. Engineering update 02.](assets/cover.png)

# VEZRAQUN (QZV)

__Copyright © 2026 VEZRAQUN. All rights reserved.__ · [Full notice](#copyright-and-permissions)

**Engineering update 02 · 22 December 2026 · Private testing**

VEZRAQUN is a proof-of-work blockchain in development for payments. QZV is its proposed native currency. A recipient shares **one address** for a payment. The design requires **two different post-quantum signatures** from each owner spending funds. Both signatures must cover the same payment.

[Testing report](DEVELOPMENT_STATUS.md) · [Protocol design](TECHNICAL_OVERVIEW.md) · [Measurements](MEASUREMENTS.md) · [Exchanges and pools](INTEGRATION.md) · [Safety](SECURITY.md)

## What the latest tests showed

| Test | Result |
| --- | --- |
| Wallet recovery | Windows and Ubuntu under WSL2 each restored a test backup from the other environment on one computer. Both signing roles matched. |
| Node synchronization | Two transfer paths reached the expected chain tip in a test of **64 signed payments across eight blocks**. |
| Pool accounting | Recovery reconciled both interrupted records, blocked a duplicate and excluded **17 stale submissions** from credit. |
| Payment history | Checking the same **2,050 blocks** took **47.5% less time** at the median. The index file stayed byte-for-byte identical. |

The [measurement report](MEASUREMENTS.md) includes 712 timing samples across three experiments, including the processing time and storage used by additional recovery checks.

## Two payments, one restart

Imagine a shop receives two payments in the same block. The wallet displays the first payment and restarts before showing the second. Then the network adopts a different valid chain. What should the shop see?

In our private test, the wallet found both payments. One stayed at height 102. The other moved to 103. The wallet refreshed their confirmation counts and discarded the old view.

![Both payments started in block 102 with one confirmation each. On the replacement branch A had two confirmations and B had one.](assets/history.png)

For a merchant, this means the customer’s second payment stays visible. For an exchange, it means the two deposits can reach a confirmation threshold at different times. [See the recovery tests](DEVELOPMENT_STATUS.md#payment-history-after-a-restart).

## How the wallet approves a payment

**Quantum Compartmentalized Authorization (QCA)** assigns each address a separate pair of signing keys. **Dual IntentSeal** requires both signing roles to check the recipients, amounts, change and fee. One role uses a lattice-based signature and the other a hash-based signature.

Both roles run on one device. The second signature protects against exposure of just one signing key under the design assumptions. Protecting the device and backups remains essential. [Explore the signing model](TECHNICAL_OVERVIEW.md#dual-intentseal).

## Scalability and storage

Our goal is to keep wallet history responsive and node storage manageable as activity grows. We plan to compare larger payment histories, measure how much disk space each index uses and check recovery after interruptions. Every comparison must preserve payment accuracy and both signature checks. [Read the measurement plan](TECHNICAL_OVERVIEW.md#scalability-and-storage).

## Proposed issuance

QZV uses a GPU-oriented proof-of-work design. The proposal starts with zero issuance at genesis and no premine, presale or airdrop. **Miners receive 92% of each subsidy and all transaction fees.** A founder-managed development treasury receives the other 8% of the subsidy. The proposed ceiling is 12 million QZV. [Read the issuance schedule](TECHNICAL_OVERVIEW.md#issuance-and-treasury).

## Follow the work

- **Wallet users and traders** can [check official availability and reporting channels](SECURITY.md).
- **Developers and researchers** can [review protocol parameters](TECHNICAL_OVERVIEW.md) and [recalculate the measurements](MEASUREMENTS.md).
- **Exchanges, merchants, custodians and pools** can [review the integration examples](INTEGRATION.md).

> **Availability** — This update shares private test results. The public testnet and mainnet have not launched. There is no official public wallet, miner download, token sale or deposit service. Please keep funds and recovery information private.

Project updates appear here, on [BitcoinTalk](https://bitcointalk.org/index.php?topic=5603575.0), [X](https://x.com/VEZRAQUN) and [Reddit](https://www.reddit.com/user/VEZRAQUN/).

## Copyright and permissions

__VEZRAQUN (QZV)__

__Copyright © 2026 VEZRAQUN. All rights reserved.__

The original documentation, technical publications, software, illustrations and other protected materials contained in this repository are subject to applicable intellectual property laws.

Public availability does not constitute an open-source software license or a transfer of intellectual property ownership.

Except as permitted by applicable law, GitHub's Terms of Service or an expressly granted license, unauthorized reproduction, redistribution, modification and commercial exploitation of protected materials are prohibited.

Unauthorized use of the VEZRAQUN identity or branding in a manner that falsely suggests official affiliation, endorsement or authorization is prohibited.

Third-party intellectual property remains subject to the rights and licenses of its respective owners.

For licensing, permissions and intellectual property inquiries:

<support.vezraqun@gmail.com>

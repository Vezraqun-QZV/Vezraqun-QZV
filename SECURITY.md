[Overview](README.md) · [Development status](DEVELOPMENT_STATUS.md) · [Integration questions](INTEGRATION.md)

# Safety and security reporting

**22 December 2026 · Private development**

## Official availability

VEZRAQUN is in private testing. This repository shares the design, test results and technical illustrations. **The public testnet and mainnet have not launched.** There is no official wallet or miner download, token sale, recovery service or deposit address for the public.

## Protect your funds

- Do not send money to reserve QZV, unlock a wallet, activate a miner or claim a reward.
- Names, logos and tickers can be copied. A listing, explorer screenshot or private message cannot establish that a market or wallet is authorized.
- Never share a recovery phrase, signing key, wallet backup, password or one-time code. Team members have no legitimate reason to request them.
- Never use real wallet data in a demonstration or test. If you suspect a scam, stop interacting and preserve the public link and time without exposing private information.

Check the [project repository](https://github.com/Vezraqun-QZV/Vezraqun-QZV) for dated announcements and the scope of any future software release.

## Reporting a concern

For an ordinary documentation error, identify the page and the affected passage. A public correction request should contain no personal information.

For a potentially sensitive defect, use the repository’s **Security → Advisories → Report a vulnerability** option if available. [GitHub explains private reporting here](https://docs.github.com/en/code-security/how-tos/report-and-fix-vulnerabilities/report-privately).

If that option is unavailable, request a private contact method through an official channel listed in the [project overview](README.md#follow-the-work). Share only a general topic until the private channel is confirmed. Do not publish sensitive details in an issue, pull request or social post.

In a private report, include the material or version involved, the expected behavior, what you observed and the potential impact. Use only redacted information from an environment you control. Do not send secrets, personal records, real funds or third-party data.

## Wallet security model

The proposed wallet uses two signing roles and address-specific keys. Both roles share one device, so protecting that device and its recovery material is essential. Project-run tests demonstrate particular behaviors and do not certify the security of a wallet or custody service.

[Explore the signing model](TECHNICAL_OVERVIEW.md) · [See the recovery tests](DEVELOPMENT_STATUS.md)

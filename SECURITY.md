# Security Policy

OpenAlice is experimental software that can be configured to connect to brokerage accounts and submit financial orders. Treat it as security-sensitive software. Do not assume that a feature is safe for live use merely because it is present in the repository or passes automated tests.

## Reporting a vulnerability

Please do not publish exploitable vulnerability details in a public issue, discussion, or pull request.

1. If GitHub's **Report a vulnerability** option is available in the repository's Security tab, use it to send a private vulnerability report to the maintainers.
2. If private vulnerability reporting is not available, contact the repository maintainer through the contact method listed on the maintainer's public GitHub profile. Do not include credentials, private keys, account numbers, or live customer data in the initial report.
3. Include the affected version or commit, the impacted component, a concise description, reproduction steps using mock or paper-only data, and the potential impact.

Please allow maintainers reasonable time to investigate and coordinate a fix before public disclosure. We cannot promise a response or remediation timeline, but reports will be reviewed in good faith.

## Scope and safe testing

Security reports may concern authentication, authorization, credential handling, dependency or supply-chain risks, data exposure, workspace isolation, MCP interfaces, broker adapters, order routing, or risk controls.

Do not test a suspected issue against a live brokerage account, real funds, or another person's data. Use local fixtures, mocks, or paper/sandbox environments. Do not access, modify, or retain data that does not belong to you.

## Secrets and sensitive data

Never commit API keys, private keys, access tokens, broker credentials, account identifiers, personal data, or unredacted logs. If a secret is accidentally exposed, revoke or rotate it immediately; removing it from a later commit does not make the exposed credential safe.

## Security limitations

OpenAlice is under active development. The project does not currently make a claim of security certification, independent audit, or suitability for live trading. Users must independently review the code and configuration before operating it, and should prefer paper trading until they have established their own controls.

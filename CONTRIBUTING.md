# Contributing to OpenAlice

Thank you for taking the time to improve OpenAlice. Bug reports, reproducible test cases, documentation corrections, and carefully scoped pull requests are welcome.

OpenAlice can connect to brokerage accounts and may be configured to submit financial orders. Contributions therefore receive risk-based review. A pull request is not automatically trusted because it comes from a known contributor.

## Before opening a pull request

1. Open or find an issue describing the problem or proposed change.
2. Explain the affected package, user-visible behavior, and any security or trading implications.
3. Keep the change focused. Split unrelated work into separate pull requests.
4. Never include credentials, account identifiers, private market data, logs containing secrets, or screenshots exposing personal information.

For substantial changes, discuss the design in an issue first. Maintainers may close or request changes to work that expands the execution or credential surface without an adequate security design.

## Areas suitable for community pull requests

The following are generally suitable, subject to review:

- Documentation, examples, and typo fixes.
- Unit tests and test fixtures that use mock or paper-only data.
- Reproducible bug reports and non-sensitive diagnostic improvements.
- Isolated UI, accessibility, and developer-experience improvements.
- Non-execution code improvements with clear tests and limited scope.

## High-risk areas

Changes to broker adapters, order construction, order routing, position sizing, risk guards, credential storage, authentication, permission boundaries, or production execution paths require explicit maintainer review. Maintainers may request a threat model, additional tests, or independent review before deciding whether to merge.

Do not test against live brokerage accounts or real funds as part of a contribution. Use mocks, fixtures, or paper/sandbox environments.

## Development and validation

Use the package manager and scripts declared in the repository's root `package.json`:

```sh
pnpm install --frozen-lockfile
pnpm build
pnpm test
pnpm test:smoke
```

Run the checks relevant to the changed package. Include the commands run and their results in the pull-request description. If a check cannot be run, state why; do not report an unrun check as passing.

## Pull request checklist

- [ ] The change has a clear issue or problem statement.
- [ ] The diff is focused and does not include unrelated generated files.
- [ ] Tests or fixtures cover the behavior where practical.
- [ ] Documentation is updated when behavior or setup changes.
- [ ] No secrets, private user data, or live account information are included.
- [ ] Trading and security implications are explicitly described.
- [ ] Validation commands and actual results are recorded.

Maintainers retain responsibility for review and merge decisions. Opening a pull request does not guarantee acceptance.

## Security vulnerabilities

Please do not disclose exploitable vulnerabilities in public issues or pull requests. Follow the private reporting instructions in [SECURITY.md](SECURITY.md).

# Contributing to NB Digital Labs

Thank you for your interest. This is the default contribution guide for every repository of the organization; when a
repository has its own `CONTRIBUTING.md`, follow that one, since it adds the build and verification steps of that
application. Project documentation is written in Spanish, under each repository's `docs/` folder.

## Before writing code

1. Read the repository's README and documentation. A technically correct contribution that contradicts the
   product principles (local-first, no telemetry, explicit consent for any network use) will be declined.
2. Look for an existing issue. If there is none, open one before implementing.
3. For changes with architectural impact, propose them in an issue first so they can be discussed.

## Licence and provenance

The applications of the community suite are released under the **Apache License 2.0**. Your contribution is licensed
under the same terms and **you keep your copyright**: there is no copyright assignment and no contributor licence
agreement.

The only requirement is the Developer Certificate of Origin (DCO): every commit carries a `Signed-off-by` line.

```bash
git commit -s -m "fix: short description of the change"
```

If you forgot to sign off, `git rebase --signoff origin/main` fixes the commits on your branch.

## Workflow

1. Fork the repository and create a branch: `feat/short-description` or `fix/short-description`.
2. Make atomic commits following [Conventional Commits](https://www.conventionalcommits.org/).
3. Run the repository's verification (format, analysis and tests) before opening the pull request.
4. Open the pull request against `main` and complete the template.

## What is not accepted

* Third-party code without a compatible licence or without attribution.
* Telemetry, analytics, advertising or any network connection without explicit user consent.
* Closed-source or GPL-family components in Apache 2.0 applications.
* User-visible text without its English, Spanish and Portuguese versions.

## Conduct and security

All interactions are governed by the [Code of Conduct](https://github.com/nb-digital-hq/.github/blob/main/CODE_OF_CONDUCT.md). **Do not report
vulnerabilities as public issues**; see [SECURITY.md](https://github.com/nb-digital-hq/.github/blob/main/SECURITY.md).

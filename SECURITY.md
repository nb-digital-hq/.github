# Security Policy

This is the default security policy for every repository of the organization. A repository may publish its own
`SECURITY.md` with a more detailed scope, which then takes precedence for that repository.

## Reporting a vulnerability

**Do not open a public issue.** A public issue is a full disclosure before a fix exists.

Use GitHub's private vulnerability reporting (Security tab, *Report a vulnerability*) in the affected repository, or
send the report by email to **nbdigitalsas@gmail.com** with a subject that starts like this:

```text
[<Application name>][Seguridad] <one-line summary>
```

Example: `[NB Books][Seguridad] Path traversal when importing a ZIP container`.

The mailbox is shared by every NB Digital project and is filtered by that prefix. **A report without the prefix is
very likely not to be read.**

Please include:

1. A description of the problem and the affected component.
2. Steps to reproduce, or a proof of concept.
3. The estimated impact (confidentiality, integrity, availability, privacy).
4. The version (Settings, About) or commit hash.

## What to expect

| Step | Commitment |
|---|---|
| Acknowledgement | Within 7 days |
| Assessment and severity | Communicated to the reporter |
| Fix | Developed privately |
| Publication | Fixed release and security advisory, with credit if desired |
| Public disclosure | The reporter may disclose 90 days after acknowledgement, fixed or not |

The project follows **coordinated disclosure**.

## Release integrity

Every release publishes `SHA256SUMS` over its artefacts, signed with **Ed25519** (`SHA256SUMS.sig`). Verify a
download before installing it; each repository documents the exact procedure.

## Supported versions

Security fixes are released for the latest published version of each application.

# Security Policy

## Reporting a Vulnerability

Please **do not** open a public GitHub issue for security vulnerabilities.

Instead, report vulnerabilities through one of these private channels:

1. **GitHub Security Advisories (preferred):** open a private report from the **Security → Advisories → Report a vulnerability** tab on the affected repository (`korgisi/korgi`, `korgisi/push-relay`, or `korgisi/website`).
2. **Email:** send details to **[hello@korgi.si](mailto:hello@korgi.si)** with `[SECURITY]` in the subject line.

Please include:
- Which repository and version/commit or Docker image tag is affected
- Clear reproduction steps or a proof of concept
- Expected impact and any suggested remediation

We aim to acknowledge reports within **72 hours** and will coordinate disclosure once a fix is ready.

## Scope & Security Model

- **`korgisi/korgi`** (self-hosted server): single-user auth, session handling, `SECRET_KEY` at-rest encryption, S3 object access controls, MCP server isolation (`streamable_http`, OAuth 2.1, optional `stdio`), SSRF/attachment-fetch protections, and Docker container hardening.
- **`korgisi/push-relay`** (`push.korgi.si`): stateless APNs relay token sealing/verification, server binding (`serverId`), rate limiting, and ensuring no device tokens, secrets, or payload contents are ever logged or persisted.
- **`korgisi/website`** (`korgi.si`): static site headers and Apple App Site Association (`/.well-known/apple-app-site-association`).

## Supported Versions

Security fixes are applied to the latest `main` branch and the most recent release tag (`latest` Docker image).

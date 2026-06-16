# Security Policy

CairnID projects are security-sensitive infrastructure. Do not open public issues for suspected vulnerabilities.

## Reporting

Use GitHub private vulnerability reporting when it is enabled for the affected repository. If a repository-specific policy exists, follow that policy first.

Include:

- Affected repository, component, version, or commit.
- Reproduction steps.
- Expected and actual behavior.
- Impact assessment.
- Whether secrets, tokens, signing keys, password material, MFA state, customer data, or audit data may be exposed.

## Scope

In scope for private reporting:

- Authentication, authorization, OIDC/OAuth, session, CSRF, MFA, token, signing-key, audit, database, deployment, admin UI, CLI, MCP, billing, license, and cloud-control-plane vulnerabilities.
- Dependency vulnerabilities affecting locked dependency graphs.
- Documentation or configuration issues that could cause operators to expose secrets or weaken required controls.

Out of scope:

- Scanner-only reports without an impact explanation.
- Social engineering or physical attacks.
- Denial-of-service reports requiring unrealistic local access or unbounded resource assumptions.

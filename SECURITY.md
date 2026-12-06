# Security Policy

## Reporting a Vulnerability

**Do not report security vulnerabilities in public GitHub issues, pull requests, or via the `aigora-feedback` skill.** Feedback pull requests in `feedback/` are public and permanent.

Report suspected security vulnerabilities privately through one of these channels:

1. **GitHub Security Advisories (preferred):** [Open a private security advisory](https://github.com/trionlabs/aigora-skills/security/advisories/new) on this repository.
2. **Email:** [legal@trionlabs.dev](mailto:legal@trionlabs.dev)

## What to Include

- The affected repository, skill, package version, or Aigora deployment URL.
- Clear steps to reproduce and a brief description of impact.
- Redacted logs or proof-of-concept details only — **remove any live API keys (`aigora_mcp_live_*`), `Authorization: Bearer` headers, session cookies, local home paths, or personal data** before sending.

**Never share wallet private keys or seed phrases.** Aigora maintainers will never ask for them.

## Scope & Coordinated Disclosure

This policy covers skills and plugin manifests in `trionlabs/aigora-skills` as well as security issues affecting Aigora's MCP server, marketplace web app, or on-chain/x402 integrations. Please allow maintainers reasonable time to investigate and remediate before public disclosure.

# Security Policy

## Reporting Security Issues

Do not open a public issue or pull request for:

- exposed API keys, tokens, auth profiles, private keys, or service-account files
- private runtime configuration
- customer, booking, legal, or personal data
- prompt-injection, routing, validator, or gate-bypass details
- raw logs, sessions, memory files, or unpublished production internals

Report security concerns to Red through a private channel. If you do not already have a private contact path, request one without posting sensitive details.

## Pull Request Rules

- Do not paste tokens, secrets, raw credentials, or private config into issues, pull requests, comments, screenshots, or logs.
- Redact secret values before sharing diagnostics.
- Include only the file path and variable name when reporting a possible secret exposure.
- Keep proprietary agent behavior, routing logic, validators, scoring rules, and unpublished research internals out of public discussion unless publication is explicitly approved.

## Local Safety

This public repository should contain only sanitized overview material, selected case studies, and public-facing excerpts. Private runtime files belong in the private workspace, not here.


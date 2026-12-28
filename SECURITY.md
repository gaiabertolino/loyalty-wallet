# Security Policy

## Current security status

Loyalty Wallet is an early-stage, client-side progressive web app. It stores user-entered card details and images in browser IndexedDB on the user's device.

The current version does **not** provide:
- Application-level encryption of the local archive.
- Face ID / Touch ID access control.
- Encrypted backup and restore.
- An independent security audit.

Do not use this version for highly sensitive information. A public repository exposes the source code, not the contents of users' local browser storage.

## Reporting a vulnerability

Please do not publish personal card data, credentials, or exploitable details in a public issue. Report suspected vulnerabilities privately using GitHub's Security Advisories feature, if enabled for this repository.

## Review scope

A security review should include:
- Local storage and data lifecycle.
- Imported image processing and file handling.
- Cross-site scripting and unsafe DOM operations.
- Service-worker caching and update behavior.
- Dependency and software-supply-chain risks.
- Backup and export behavior, if added.
- iOS Safari and device-level privacy behavior.

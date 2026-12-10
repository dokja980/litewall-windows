# Security Policy

## Supported versions

Security fixes are applied to the latest published LiteWall release. Users should update to the latest release when one is available.

## Reporting a vulnerability

Please do not publish exploitable vulnerability details in a public issue.

Use GitHub's **Report a vulnerability** feature on this repository to submit a private security advisory:
https://github.com/dokja980/litewall-windows/security/advisories/new

Include the affected version, Windows version, reproduction steps, and potential impact. Do not include personal files or secrets.

## Build integrity

Official Windows release assets are produced by GitHub Actions from version-tagged source and include a SHA-256 checksum file. Verify the downloaded executable against `SHA256SUMS.txt` before running it.

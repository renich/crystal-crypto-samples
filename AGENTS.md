# Agent Architecture & Maintenance Knowledge

This repository was orchestrated by the Google Antigravity Agent Orchestrator to serve as an integration sample for the EVALinux Crypto Suite.

## Project Domain: Crypto Suite Samples
This project demonstrates the simultaneous integration of:
- `crystal-cbor-fido`
- `crystal-dbus-native`
- `crystal-ecc-constant`
- `crystal-tpm2-tss`

## Maintenance Protocols
### 1. Build & Dependencies
- **System Libraries**: Requires `libsodium-devel` and `openssl-devel` version 3.5 or newer on Fedora, or `libsodium-dev` and `openssl-dev` on Alpine Linux.
- **Build System**: Uses a GNU Coding Standards `GNUmakefile` where `make` builds `bin/crystal-crypto-samples` only, `make check` runs the spec suite, `make lint` runs static analyzers, `make doc-check` validates `.rst` files, and `make pages` assembles rendered documentation.
### 2. Linting & Formatting
- **No Suppressions**: No `# ameba:disable` or `# flaw:disable`.
- **Line Length**: Max 132 characters.
### 3. Continuous Integration
- Uses GitLab CI pinned to `crystallang/crystal:1.22.3-alpine` running `make all lint check doc-check` in `test` and `make pages` in `pages`.
- Do not add GitHub Actions workflows.

## Code of Honor
The entire codebase respects the [Code of Honor](docs/technical/CODE_OF_HONOR.rst).

## Disclosures
- **Co-developed-by**: Gemini AI <renich+gemini@woralelandia.com>
- **Signed-off-by**: Rénich Bon Ćirić <renich@woralelandia.com>

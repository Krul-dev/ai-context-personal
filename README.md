# Personal AI-Context Package Index

This repository is the Personal AI-Context Package Index of Raul Gomez. It supports the discovery, organization and distribution of accumulated personal intellectual knowledge across AI-assisted working environments within the AI Context Management System maintained by StatHub.

## Repository structure

| Path | Purpose |
|---|---|
| `README.md` | Human-facing repository entry point. |
| `AGENTS.md` | AI-facing initialization and maintenance instructions. |
| `CHANGELOG.md` | Significant changes and release history. |
| [LICENSE.md](LICENSE.md) | License terms for the original intellectual contents of the index. |
| [index/](index/README.md) | Human-readable package index. |
| `.gitignore` | Exclusion of locally provisioned personal context. |

## Package discovery

Consult the [package index](index/README.md) to identify available packages and their authoritative sources. This repository indexes packages rather than replacing their authoritative repositories or implementing package management operations.

The first registered package is the Core Personal AI-Context Package, version 0.2.0. Its registration identifies the published source, applicability, licensing and manual provisioning requirements. Registration does not provision or initialize local context.

## Local context provisioning

1. Obtain the Core Personal AI-Context Package release identified in the [package index](index/README.md).
2. Copy the complete contents of its `ai-context/personal-repository/` directory into this repository's `ai-context/personal-global/` directory, preserving the entry points, license and all modules.
3. Record the source version and commit locally for traceability.
4. Start a fresh AI entity session and follow the initialization procedure in [AGENTS.md](AGENTS.md).

The provisioned directory is excluded from Git tracking. Changes to installed copies do not update the authoritative source. Refresh the local copy manually when necessary.

## Status

This initial reference implementation contains one formal package registration. Registration and provisioning remain manual, and the human-readable index structure remains provisional pending the AI Context Management technical specifications. Machine-readable registration, dependency resolution and automated provisioning remain pending specification.

## Authorship and licensing

Developed and maintained by [Raul Gomez](https://github.com/Krul-dev/).

Copyright © 2026 Raul Gomez.

The original intellectual contents of this index are licensed under the
[Creative Commons Attribution 4.0 International License (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/).
See [LICENSE.md](LICENSE.md) for the complete terms.

Indexed packages and locally provisioned packages retain their respective
licenses. The index's license does not relicense those packages.

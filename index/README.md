# Package index

This directory indexes Raul Gomez's Personal AI-Context Packages.
Package contents are maintained in their authoritative repositories.
Registration records discovery information; it does not install,
provision or initialize a package.

## Registered packages

### Core Personal AI-Context Package

| Item | Registration |
|---|---|
| Package | `ai-context-personal-core` |
| Author and context owner | Raul Gomez |
| Authoritative source | [Krul-dev/ai-context-personal-core](https://github.com/Krul-dev/ai-context-personal-core) |
| Registered version | [0.2.2 — release v0.2.2](https://github.com/Krul-dev/ai-context-personal-core/releases/tag/v0.2.2) |
| Source commit | `f92a7a9b8f1f0dc2ada81a0086388d19289896fa` |
| Package directory | [`ai-context/personal-repository/` at v0.2.2](https://github.com/Krul-dev/ai-context-personal-core/tree/v0.2.2/ai-context/personal-repository) |
| License | [Creative Commons Attribution 4.0 International (CC BY 4.0)](https://github.com/Krul-dev/ai-context-personal-core/blob/v0.2.2/ai-context/personal-repository/LICENSE.md) |
| Intended applicability | Raul Gomez's Personal-Global Context across working environments |

The package supports consistent AI-assisted collaboration through
reusable personal instructions, preferences and knowledge. It contains
seven modules covering communication, collaboration, workflow,
information management, repository management, context management
and personal identity.

The package contains Raul Gomez's personal context. Other context
owners may study and adapt it; portability across environments does
not establish applicability to other people. Each module applies
according to its declared scope.

#### Manual provisioning and initialization

1. Obtain the registered release from the authoritative source.
2. Copy the complete contents of `ai-context/personal-repository/`
   into the consuming repository's `ai-context/personal-global/`.
   Preserve `README.md`, `AGENTS.md`, `LICENSE.md` and all seven
   modules in `ai-context-modules/`.
3. Record the source version and commit locally for traceability,
   and keep the provisioned context excluded from Git tracking.
4. Explicitly select the package in the consuming repository's root
   `AGENTS.md`, requiring consultation of the copied `AGENTS.md`
   and establishing applicable context sources and precedence.
5. Initialize context by following that entry point and consulting
   all required modules and additional applicable context.

Preserve attribution and licensing notices when distributing copies,
and identify modifications as required by the package license.
Consult the linked license for the complete terms.

A locally provisioned copy has its own provisioning state. This
registration does not establish which version any environment has
provisioned or whether an AI session has initialized it. Changes to
local copies do not update the authoritative source.

## Index conventions

Registration and provisioning remain manual. This human-readable
structure is provisional pending the AI Context Management technical
specifications. It defines no machine-readable manifest, dependency
declaration, lockfile or automated provisioning mechanism.

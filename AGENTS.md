# Repository agent instructions

This document governs AI entities working in Raul Gomez's Personal AI-Context Package Index repository.

## Context initialization

At the start of every session, before substantive responses or work:

1. Read `ai-context/personal-global/AGENTS.md` and follow its initialization and reporting instructions, including consultation of all required modules.
2. Consult `README.md`, `CHANGELOG.md` and `index/README.md` for repository purpose, status and package registrations.
3. Consult additional context required by the activity. Report unavailable sources and unresolved conflicts.

If the locally provisioned core package is absent or incomplete, report incomplete initialization and request manual provisioning before substantive work. Do not claim that the package has been initialized or silently substitute remote contents for the local package.

## Context applicability and precedence

The context layers, in increasing order of precedence, are:

1. Personal-Global Context.
2. Organization-Global Context.
3. Organization-Repository Context.
4. Personal-Repository Context.

This repository selects the core package provisioned at `ai-context/personal-global/` as Personal-Global Context. This root entry point establishes repository-specific instructions. No additional context directories are currently declared. Apply instructions according to scope and precedence, and report unresolved conflicts.

## Index maintenance

- Maintain the index as a discovery resource, distinct from authoritative package repositories.
- Distinguish proposed registrations and changes from approved ones. Obtain the user's approval before modifying repository files.
- Verify package source references and do not invent versions, dependencies or package metadata.
- Keep locally provisioned context excluded from Git tracking. Do not modify installed copies as a substitute for maintaining authoritative sources.
- Follow the initialized repository management conventions for commit and CHANGELOG proposals.
- Report assumptions, blockers and validation results.

## Provisioning status

Provisioning is manual. Do not introduce package manifests, automated provisioning or dependency resolution without approval. Directory and index conventions remain provisional pending formal specifications.

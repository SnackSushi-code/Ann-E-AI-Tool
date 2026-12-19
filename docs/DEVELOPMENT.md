# Development Notes

## Project status

This repository currently contains documentation and baseline repository hygiene only. The application stack and runnable scaffold have not been finalized.

## Workspace guidance

The active implementation workspace is maintained separately from this public repository. When synchronizing project work, avoid treating a cloud-synced folder as a live multi-machine database or as a substitute for an application-level synchronization protocol.

Do not run concurrent Git operations against the same working copy from multiple machines.

## Keep out of version control

Never commit:

- API keys, passwords, tokens, certificates, or private keys.
- Personal memories, private conversation exports, or personal records.
- Private planning documents or internal agent instructions.
- Local databases, runtime state, caches, model weights, or machine-specific configuration.
- Logs that may contain personal data, credentials, or internal paths.

Use `.env.example` for placeholder configuration names only. Keep actual values in a local, untracked `.env` file or an appropriate secrets manager.

## Change workflow

1. Make one focused change at a time.
2. Record assumptions and unresolved questions.
3. Add tests for behavior as implementation begins.
4. Run relevant checks locally before proposing a change.
5. Review the diff for secrets and private data before pushing.
6. Document what was tested and what remains unverified.

## Architecture and approval

Public documentation should describe only high-level, non-sensitive project direction. Proposed designs must not be described as implemented or owner-approved until the relevant decision or work package has been explicitly approved.

Do not begin application implementation solely from this starter repository. Follow the project's separately maintained approval and work-package process.

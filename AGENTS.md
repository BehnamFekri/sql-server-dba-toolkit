# Agent instructions

## Permanent autonomous execution policy

- Mandatory: follow [the permanent autonomous execution policy](AGENT-EXECUTION-POLICY.md).
- Execute safe, authorized, reversible work independently; batch routine operations and avoid unnecessary approval interruptions.
- Use existing permissions only. Never bypass host approvals, repository controls, or security protections.
- Obtain explicit user approval before commit, push, merge, rebase of shared history, tag, publish, release, destructive operations, production changes, secret/signing changes, paid services, or material security/cost/architecture changes.
- Preserve unrelated staged, modified, and untracked user files. Never use destructive reset/clean/force-push as a shortcut.
- Protect secrets and private/patient/customer data. Do not add credentials or private data to source, logs, artifacts, or reports.
- Back up important files and record SHA256 before significant edits when practical.
- Run appropriate tests/builds/validation; report only evidence-backed outcomes and clearly mark skipped checks.
- Finish with one consolidated report covering files, tests, Git state, risks, and required approvals.

## Project-specific notes

Keep SQL Server operations production-safe, evidence-based, documented, and reversible. Do not run operational SQL against production without explicit authorization.


# SQL Server DBA Toolkit

A growing, evidence-oriented reference toolkit for SQL Server database administration.

## Focus Areas

- Server and database health checks.
- Performance troubleshooting and diagnostic DMVs.
- Blocking and deadlock investigation.
- Backup, recovery and integrity practices.
- Index and statistics maintenance guidance.
- Security, permissions and operational runbooks.

## Current Repository Status

The current committed content is an initial documentation scaffold:

- `monitoring/` — health-check and diagnostics planning.
- `performance/` — performance-troubleshooting planning.
- `AGENTS.md` — repository-specific agent instructions.
- `AGENT-EXECUTION-POLICY.md` — permanent execution, safety and approval policy.

Other focus areas listed above are roadmap topics, not a claim that executable scripts for every area are already present.

## Engineering Principles

- Production-safe, evidence-based and reversible.
- Explain permissions, scope, cost and operational impact.
- Prefer read-only diagnostics before proposing changes.
- Make destructive or state-changing operations explicit and separately approved.
- Include expected output, interpretation, limitations and validation steps.
- Support the stated SQL Server versions and label compatibility assumptions.

## Security and Privacy

Examples must be generic and sanitized. Never publish confidential hospital, patient, employee, customer, credential, connection-string or production data.

## Agent Execution Policy

All agents working in this repository must follow [AGENTS.md](AGENTS.md) and the [permanent autonomous execution policy](AGENT-EXECUTION-POLICY.md). Project-specific safety, privacy and validation requirements remain in force.

## Planned Work

1. Add versioned, read-only monitoring queries with permission notes.
2. Add reproducible performance troubleshooting examples.
3. Document backup/recovery and integrity procedures.
4. Add security and operational runbooks with explicit risk labels.

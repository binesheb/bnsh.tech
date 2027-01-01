# bnsh.tech — Implementation Roadmap

**Canonical roadmap** · 2026-12-14 · **NOT ASSESSED**

Repository: `binesheb/bnsh.tech`. Record actual product scope, users, platforms, data sensitivity, integrations, constraints and lifecycle from code and project documentation; unknowns remain NOT ASSESSED.

## Industry baseline

Apply relevant controls proportionately:
- [NIST SSDF SP 800-218 v1.1](https://csrc.nist.gov/pubs/sp/800/218/final) — secure SDLC.
- [OWASP ASVS 5.0.0](https://asvs.owasp.org/), [OWASP Top 10](https://owasp.org/www-project-top-ten/) and [Cheat Sheets](https://cheatsheetseries.owasp.org/) — web/API controls and risk-based verification level.
- [CWE](https://cwe.mitre.org/) — weakness taxonomy.
- [SLSA v1.2](https://slsa.dev/spec/v1.2/) and [OpenSSF Scorecard](https://scorecard.dev/) — supply-chain practices.
- Applicable [CIS Benchmarks](https://www.cisecurity.org/cis-benchmarks) and platform/vendor hardening.
- Tailor to mobile, embedded, scanner/device, network, data or docs scope; no certification claim.

## Requirements and design

- [ ] Identify authoritative PRD; record if absent and whether needed.
- [ ] Trace requirements to implementation, tests and acceptance evidence.
- [ ] Reconcile outdated or conflicting docs and designate one authoritative source per topic.
- [ ] Document architecture, data flows, trust boundaries, threat model, interfaces and ADRs.
- [ ] Link related security, release, installation and operations documents.

## Delivery plan

| Phase | Deliverable / exit criteria | Status |
|---|---|---|
| P0 Discovery | Inventory PRD, source, tests, dependencies, CI, deployment and docs | NOT ASSESSED |
| P1 Design | Architecture, threat model, data flows, ADRs, acceptance criteria | NOT ASSESSED |
| P2 Foundation | Reproducible build, configuration/secrets, CI and test harness | NOT ASSESSED |
| P3 Implementation | Requirements delivered with acceptance tests | NOT ASSESSED |
| P4 Assurance | Security, SCA, static, integration, resilience and recovery tests | NOT ASSESSED |
| P5 Release | Version, notes, SBOM, provenance/signing where feasible, deploy/rollback | NOT ASSESSED |
| P6 Operations | Monitoring, backups/restore, support and vulnerability response | NOT ASSESSED |

## Security and privacy

- [ ] Threat model assets, entry points, trust boundaries and abuse cases.
- [ ] Verify identity/authentication, authorization, least privilege and device/site isolation.
- [ ] Validate inputs, file formats, injection defenses, rate limits and abuse controls.
- [ ] Scan secrets; protect credentials in source, logs, images, CI and artifacts.
- [ ] Review transport/storage encryption, key lifecycle, data minimization, retention, deletion and audit.
- [ ] Review dependencies, licenses, provenance, patching, CI permissions, branch protection and pinned workflows.
- [ ] Review container/host/network exposure, service accounts, filesystem permissions and backups.
- [ ] For mobile/device/firmware: device identity, TLS, update signing, anti-rollback and local data protection.
- [ ] Findings require ID, severity, confidence, exact path/line, evidence, impact, standard mapping, remediation, verification and residual risk.

## Quality and release gates

- [ ] Unit, integration, end-to-end and negative/authorization tests.
- [ ] Static analysis, lint/type checks, SCA, license and secret scanning.
- [ ] IaC/container/device/configuration scanning where applicable.
- [ ] SBOM, artifact integrity/provenance and signing where supported.
- [ ] Compatibility, performance, accessibility and resilience tests as relevant.
- [ ] Migration, backup/restore, rollback and DR rehearsal for stateful deployments.
- [ ] CI evidence and no unresolved release-blocking findings before production.

## Operations and documentation

Document installation, prerequisites, ports/network flows, secrets, persistent data, migrations, health checks, monitoring, backups/restore, updates, rollback, support and EOL. Maintain authoritative PRD, architecture/ADR, SECURITY, testing, deployment, operations and troubleshooting docs as applicable. Cross-link, avoid conflicting copies and never store credentials here.

## Task register

Statuses: **NOT ASSESSED, OPEN, PLANNED, IN PROGRESS, BLOCKED, FIXED—UNVERIFIED, VERIFIED, ACCEPTED RISK**. VERIFIED requires implemented fix plus test/evidence, reviewer and date. Accepted risk requires rationale, approver and review date.

| ID | Task | Priority | Status | Evidence |
|---|---|---|---|---|
| ENG-001 | Repository and requirements baseline | High | NOT ASSESSED | Inventory and traceability |
| SEC-001 | Threat model and security assessment | High | NOT ASSESSED | Threat model and mapped tests |
| QA-001 | Automated quality/security gates | High | NOT ASSESSED | Passing CI reports |
| OPS-001 | Deployment, rollback and recovery validation | High | NOT ASSESSED | Rehearsal or justified N/A |

Record every finding with severity, confidence, path/line, evidence, impact, standard mapping, remediation, verification, dependencies, known owner and residual risk.

## Change control

Documentation-only improvements may proceed. Production, credentials, personal data, network exposure, firmware, destructive migrations and persistent storage changes require explicit approval, backup, change plan and rollback. Never claim fixes without implementation and verification. Review every audit cycle and preserve history.

## Review log

| Date | Result |
|---|---|
| 2026-12-14 | Standard roadmap baseline created; project-specific status NOT ASSESSED pending evidence-based review |

### 25 Dec 2026 — deployment lifecycle review: BNSH-WEB-DEP-001

- Severity / confidence: Medium / High; control: NIST SSDF PO.3, PW.7, PS.2; owner unassigned.
- Evidence and impact: Exact head CI #15 49332747454 npm install succeeds, npm lint fails ESLint9 no config; build skipped; no dependency lockfile, package.json latest tags. Installation/update or reproducibility may fail.
- Remediation and verification evidence: Need compatible ESLint flat config and locked supported dependencies, followed by build qualification. No code or host changes.
- Status: OPEN
- Acceptance/dependencies: Clean install/lint/build must pass same revision, lockfile and deployment target confirmed.
- Reviewer: automated repository maintenance, 2026-12-25. Residual risk: no live device, production deployment or release qualification performed in this review.

### 1 Jan 2027 — BNSH-WEB-DEP-001A: reproducible dependency resolution

- Existing roadmap BNSH-WEB-DEP-001; the previously fixed ESLint configuration and recent successful validation run 52103301393 remain intact. Replace floating direct `latest` tags with the actual npm resolver versions, retain Next 16.5.3 and ESLint 9.39.5 from that successful CI, align Node types to CI's Node 22, commit lockfile v3 and use `npm ci` in the existing lightweight checks and manual-update documentation.
- Isolated local Node 24.24.0/npm 11.21.3 verification: direct versions match all lock entries; each non-root entry has registry.npmjs.org provenance and integrity; clean `npm ci --ignore-scripts` installed 348 platform-compatible packages; lint completed with one existing nonblocking warning, optimized static Next/TypeScript build passed, lockfile unchanged. npm audit (full and production-only) reported zero known vulnerabilities at check time; not a blanket security certification. Exact repository Node 22 CI remains required.
- No website layout/content, hosting target, deployment, external user data or self-update mechanism changes. Earlier revisions without a lockfile are not reproducible rollbacks. Status VERIFIED for locked dependency resolution and build validation; deployment remains separately gated.

- Verified 1 Jan 2027: [run 53123041285](https://github.com/binesheb/bnsh.tech/actions/runs/53123041285) on `aa7be8dbe2b4c64fe5c1137322ee5274b24e63a8` ran Node 22.24.0, `npm ci --ignore-scripts` (351 platform-compatible packages), ESLint (0 errors, 1 existing warning) and optimized Next 16.5.3 static build including TypeScript successfully. Local Node 24 and exact CI Node 22 independently validate the lockfile. No hosting/deployment change or production acceptance claim.

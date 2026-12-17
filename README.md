# Parallel Security & SOLID Audit (`security-solid-audit`)

[![License](https://img.shields.io/badge/license-Apache--2.0-blue.svg)](./orchestrator.json)
[![Version](https://img.shields.io/badge/version-v1.0.0-green.svg)](./CHANGELOG.md)
[![Type](https://img.shields.io/badge/type-orchestrations-purple.svg)](https://marketplace.ostrojs.com/orchestrations/security-solid-audit)
[![Category](https://img.shields.io/badge/category-governance-orange.svg)](https://marketplace.ostrojs.com/orchestrations/security-solid-audit)
[![Marketplace](https://img.shields.io/badge/Marketplace-orchestrations%2Fsecurity--solid--audit-0ea5e9.svg)](https://marketplace.ostrojs.com/orchestrations/security-solid-audit)
[![Team](https://img.shields.io/badge/team-%40OstroCowork%2Forchestrations-181717.svg)](https://github.com/OstroCowork)

> 2-stage read-only governance pipeline running Security Auditor and SOLID Architect in parallel before synthesizing an action report.

- **Marketplace**: [https://marketplace.ostrojs.com/orchestrations/security-solid-audit](https://marketplace.ostrojs.com/orchestrations/security-solid-audit)
- **Maintainer Team**: `@OstroCowork/orchestrations`

## Governance & Execution Mode

| Field | Value |
| :--- | :--- |
| **Execution Mode** | `pipeline` (`entryStageId: "parallel_audit"`, 2 stages) |
| **Audience** | `system_only` |
| **Publisher Tier** | `official_optional` |
| **Removable** | `true` |

## Pipeline Stages

| Stage | Name | Role / Agent | Responsibilities / Gate | Parallel / Retry Settings |
| :--- | :--- | :--- | :--- | :--- |
| `parallel_audit` | 1. Parallel Architecture & Security Scan | `principal-solid-architect`, `security-isolation-auditor`<br>Skills: `solid-typescript-architect`, `secure-api-and-sql-guard` | Audit the target codebase concurrently for SOLID design violations and zero-trust security risks. Next: `synthesis` | `kind: parallel` · `enabled: true` · `maxAgents: 2` · no retry override configured |
| `synthesis` | 2. Consolidated Remediation Roadmap | `principal-solid-architect`<br>Skill: `solid-typescript-architect` | Synthesize findings into a deduplicated, severity-ranked engineering remediation report. Next: *(terminal)* | `kind: sequential` · `enabled: true` · `maxAgents: 1` · no retry override configured |

## Package Files

| File | Purpose |
| :--- | :--- |
| `orchestrator.json` | Orchestration manifest, 2-stage audit pipeline definition, and repository metadata |
| `README.md` | Package documentation |
| `CHANGELOG.md` | Version release history |

## Install

```text
ostro-cowork://install?type=orchestrations&slug=security-solid-audit&repo=https://github.com/OstroCowork/security-solid-audit
```

---

© 2026 Amar Kumar Singh (OstroJS / Ostro Cowork) — Apache-2.0

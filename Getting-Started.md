# Getting Started

This page explains the shortest path from clone to a validated local copy.

## Prerequisites

- Git
- PowerShell
- Python available as `python`

No package install is currently required for repository validation.

## Clone

```powershell
git clone https://github.com/jeremylongworth-source/AgentLogistics.git
cd AgentLogistics
```

## Validate

```powershell
.\scripts\validate-all.ps1
```

Expected result:

```text
All AgentLogistics validation checks passed.
```

## First Useful Read

Read these files in order:

1. `README.md`
2. `docs/architecture/domain-contract.md`
3. `docs/standards/skill-authoring-standard.md`
4. `docs/standards/research-and-evidence-standard.md`
5. `docs/standards/calculation-standard.md`
6. `tests/README.md`

## First Useful Skill

Start with:

```text
skills/inventory-control/calculate-reorder-point/
```

It is the reference implementation for the skill package standard and shows the
expected split between `SKILL.md`, references, agent metadata, calculations,
validation, and tests.

To preview or install this skill through GitHub CLI agent skills, see
[[GitHub Skill Install]].

## Current Release State

AgentLogistics is public, pre-v1, and published as
`v0.1.0-public-preview` for GitHub CLI agent-skill installation.

Current v1 audit verdict: `V1_PARTIALLY_READY`.

Do not treat the repository as a certified logistics, legal, regulatory,
engineering, safety, customs, food safety, dangerous-goods, or live-system
authority.

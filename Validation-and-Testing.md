# Validation and Testing

AgentLogistics validation is local, deterministic, and repository-wide.

## Full Validation

```powershell
.\scripts\validate-all.ps1
```

Expected result:

```text
All AgentLogistics validation checks passed.
```

## Validator Set

The wrapper runs:

- `scripts/validate-docs.py`
- `scripts/validate-taxonomy.py`
- `scripts/validate-skills.py`
- `scripts/validate-specializations.py`
- `scripts/validate-tests.py`
- `scripts/validate-shared.py`
- `scripts/validate-skillsets.py`

## What Validation Covers

- Required public files and roadmap handoffs.
- Completion-token coverage.
- Empty committed directory prevention.
- Taxonomy naming and duplicate candidate detection.
- Skill package frontmatter, required sections, references, and agent metadata.
- Skillset manifests, route composition, dependencies, exclusions, escalation
  conditions, fixtures, and role outputs.
- Specialization packages, source-map requirements, jurisdiction or mode
  boundaries, and blocked approval claims.
- Scenarios, fixtures, expected routing, evaluation reports, and integration
  coverage.
- Shared formulas, glossaries, schemas, and templates.

## Current Known Gap

The repository has strong structural validation but is not yet v1-ready because
it still needs:

- live model response scoring;
- repeatable external source freshness and reachability checks;
- expanded numerical fixtures for calculation-heavy skills;
- visible CI;
- release notes and v1 tagging after gates pass.

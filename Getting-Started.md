# Getting Started

Start with a named task, a known source of evidence, and a reviewer who can decide what happens next. Use the [public preview](https://github.com/jeremylongworth-source/AgentLogistics/releases/tag/v0.1.0-public-preview) for a pinned baseline. Stable v1 has not been released.

## Read one skill before you install

If the system balance and physical count disagree, open the [inventory discrepancy skill](https://github.com/jeremylongworth-source/AgentLogistics/blob/v0.1.0-public-preview/skills/inventory-control/investigate-inventory-discrepancy/SKILL.md). With fictional or appropriately de-identified inputs, compare receiving, inventory, count, picking, and adjustment records. Ask for an evidence table, an inventory balance bridge, and the missing records a reviewer would need. Do not ask the agent to post an adjustment.

[Watch: Your Inventory Doesn’t Match. Here’s How to Find Out Why](https://www.youtube.com/watch?v=XV6PapJffKc) is a PMGate companion on the same problem. It is not an installation guide or approval to change live inventory.

## Choose the next step

- [GitHub Skill Install](GitHub-Skill-Install) for host setup and an exact pinned example.
- [Using Skills](Using-Skills) for how to pass data and review outputs.
- [Skillsets](Skillsets) for role-shaped work spanning several tasks.
- [Specializations](Specializations) for source-sensitive or jurisdiction-specific work.

## Validate a checkout

With Git, PowerShell, and Python available, clone the repository and run its deterministic validation wrapper. These checks do not establish live model performance.

```powershell
git clone https://github.com/jeremylongworth-source/AgentLogistics.git
cd AgentLogistics
.\scripts\validate-all.ps1
```

See [Validation and Testing](Validation-and-Testing) and [Safety and Compliance Boundaries](Safety-and-Compliance-Boundaries) before relying on any result in live operations.

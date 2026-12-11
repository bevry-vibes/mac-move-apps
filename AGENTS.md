# AGENTS.md

This project conforms to Bevry's skills.
Reference their remote URLs only — do not pull their contents into this file.
When a referenced skill applies with this project's tweaks, the local `<name>.md` file at this repo root references the remote URL and lists the tweaks underneath;
this process is documented in the upstream repo's [local tweaks pattern](https://github.com/bevry-vibes/skills#local-tweaks-pattern).

- https://github.com/bevry-vibes/skills/blob/main/policy.md — Bevry's AI policy, mandating which AIs are permitted
- https://github.com/bevry-vibes/skills/blob/main/secrets.md — **applies.** Secrets come only from their documented locations; never probe for them, print them, or commit them
- https://github.com/bevry-vibes/skills/blob/main/commits.md — commit hygiene
- https://github.com/bevry-vibes/skills/blob/main/conventions.md — the bevry/base config files, the wrapping rule (break for meaning, never for width), splat naming
- https://github.com/bevry-vibes/skills/blob/main/plans.md — cross-harness plan recording in `.plans/`
- https://github.com/bevry-vibes/skills/blob/main/powershell.md — PowerShell 7.6+ mandate, modern-syntax preferences, and scripting gotchas
- https://github.com/bevry-vibes/skills/blob/main/automate.md — **does not apply.** This is a PowerShell CLI for moving app bundles; it requests no automation permissions. It preserves signatures, and a local re-sign is a last resort.

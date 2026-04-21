# Security Policy

## Scope

Pandora is a security architecture for isolating AI agents. The design documents describe defence-in-depth controls, threat models, and containment strategies. Vulnerabilities in the *design* are in scope — this includes:

- Gaps in the threat model (attack vectors not covered by any layer)
- Weaknesses in a described mitigation (a control that doesn't actually prevent what it claims to)
- Architectural flaws that undermine the zero-trust posture
- Misconfiguration patterns that would be easy to introduce

Implementation bugs will be in scope once there is running code.

## Reporting

If you find a security issue in the design or implementation, please **open a GitHub issue**. This project is an open security architecture — the design is public and meant to be scrutinised. Responsible disclosure via private channels is not necessary for design-level findings.

If a future implementation vulnerability could be exploited against live deployments, we will establish a private reporting channel at that point.

## What to Include

- Which layer or document the issue affects
- A description of the attack scenario
- Why the existing mitigations don't cover it (or are insufficient)
- Suggested remediation, if you have one

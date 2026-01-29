# From Chaos to Control: Centralizing GitHub Security Across 500+ Orgs

## Introduction
During our latest project with an Australian financial institution, we faced a recurring challenge: rolling out consistent security settings efficiently across more than 500 GitHub organizations. Without a centralized security management role, we had to rely on a mix of automation and temporary workarounds, introducing friction and potential gaps.

## The "Before" Problem
Managing CodeQL, secret scanning, and Dependabot at scale, we ran into familiar pain points:
- Automation still required per-org manual steps (e.g., generating tokens with organization-owner permissions for scripts).
- Violated least-privilege principles and increased risk exposure.
- Token sprawl, expirations, and rotations created operational overhead.
- Security dashboards lacked enterprise-wide visibility.

## What’s New in GitHub Enterprise
GitHub introduced enterprise-level governance features (public preview) that materially change how we operate:
- Enterprise teams can now be assigned to multiple organizations for consistent access management.
- Create/assign custom enterprise roles to teams and users.
- Enterprise Security Manager (ESM) role provides centralized security administration without org-owner rights.
- Org/repo admins can assign roles to enterprise teams within their scope (they cannot remove owner-granted permissions).

Learn more: [Managing roles and governance via enterprise teams (public preview)](https://github.blog/changelog/2025-10-23-managing-roles-and-governance-via-enterprise-teams-is-in-public-preview/).

> Note: This is a public preview on GitHub Enterprise Cloud (GHEC). Some features may evolve before GA and are not available on GitHub Enterprise Server (GHES).

## The "After" Solution
With these capabilities, we reshaped how we manage security settings at the enterprise scale:
- **Centralized security configurations**: Define a baseline once and apply consistently across all orgs.
- **Least-privilege administration**: Assign ESM at the enterprise level to manage alerts and settings across organizations.
- **Enterprise-wide visibility**: Use the security dashboards and APIs to manage code scanning, secret scanning, and Dependabot alerts centrally.
- **Reduced token footprint**: Eliminate the need for broad org-owner tokens, reducing risk and complexity.

## Implementation Guide
1. Establish an enterprise security team and assign it to all relevant organizations.
2. Define and apply enterprise-wide security configurations (e.g., code scanning, secret scanning, push protection).
3. Monitor enterprise-level dashboards and APIs to track alerts, settings, and bypass requests.
4. Train org admins on how to assign roles to enterprise teams and manage exceptions.

## Lessons Learned & Recommendations
- **Start with a strong baseline**: Use GitHub-recommended security configurations as your default posture; adapt them to your enterprise requirements and security policies.
- **Prefer teams over individuals**: Assign roles to enterprise teams for consistency and auditability.
- **Minimize privileges**: Use ESM to avoid organization-owner tokens.
- **Iterate**: Revisit configurations as new capabilities roll out.

## Outcomes
Since adopting enterprise teams and the ESM role, we’ve:
- Streamlined security configuration rollouts by removing per-org manual steps.
- Reduced token management complexity and risk.
- Improved consistency and compliance across 500+ organizations.
- Gained enterprise-wide visibility into security posture and alerts.

## Resources
- GitHub changelog: [Enterprise teams & governance (public preview)](https://github.blog/changelog/2025-10-23-managing-roles-and-governance-via-enterprise-teams-is-in-public-preview/)
- Docs: [Enterprise teams](https://docs.github.com/enterprise-cloud@latest/admin/concepts/enterprise-fundamentals/teams-in-an-enterprise)
- Docs: [Enterprise roles](https://docs.github.com/enterprise-cloud@latest/admin/concepts/enterprise-fundamentals/roles-in-an-enterprise)
- Docs: [Security managers (ESM) abilities](https://docs.github.com/enterprise-cloud@latest/admin/managing-accounts-and-repositories/managing-roles-in-your-enterprise/abilities-of-roles#security-managers)
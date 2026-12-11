---
name: alphalion-employee-tools
description: Use when building or changing employee-facing, internal operations, governance, administration, or research tools for AlphaLion Markets; put their entry point in the main site's Enterprise area.
---

# AlphaLion employee tools

For employee-only or internal AlphaLion tools, make the main `trading_platform` website the employee entry point. Add a dedicated `/enterprise/...` page and a link in the Enterprise navigation. Keep customer-facing features in the customer areas.

Follow the repository's existing Enterprise access checks on each new route; hiding a navigation link alone is not access control. Preserve the established authentication and permission model.

Keep independently useful services modular. When an internal tool runs as a separate service, add a portal page that launches it using a configurable service URL, document local startup, and avoid embedding it by default. Before exposing a separate service beyond local development, confirm it has appropriate employee authentication and authorization; the portal's access gate does not automatically secure a direct service URL.

Inspect the target repository and existing local changes before editing. Put the UI integration in the main website repository, keep service-specific changes in their owning project, and make a PR against the correct repository without merging or releasing unless explicitly requested.

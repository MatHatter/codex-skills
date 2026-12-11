---
name: joblots-mobile-compact-controls
description: Review and implement compact filter chips, selection pills, quick actions, and badges on JobLots mobile screens while preserving accessible touch targets.
---

# JobLots mobile compact controls

Use this skill when changing mobile filters, categories, selected search terms, short quick actions, status badges, or similar controls. For an audit, start with the screens the user identified, then check shared components and nearby screens for the same pattern.

- Use `mobile/src/shared/theme/filterControlSpacing.ts` for interactive chip sizing. Use its 32-point visible height as the default at standard text size and its 44-point touch size as the minimum for the pressable area. Apply the fill, border, and corner radius to the compact inner surface. Center it inside the touch target.
- Use `badgeShapes.standalone` from `mobile/src/shared/theme/badgeShapes.ts` for fully rounded, outlined pills outside cards. Selected filters can add a fill inside the outline. Inside cards, use `badgeShapes.card` for compact labels with lightly rounded corners.
- Keep chip padding compact, size chips to their labels, and let rows wrap. Let the surface grow when larger text or a long label needs room. Keep adjacent touch targets distinct.
- Keep display-only badges content-sized. Use full-size surfaces for primary buttons, menu rows, and form fields.
- Preserve accessible names, selected and disabled states, and theme contrast. Reuse existing controls where they fit, such as the Saved filters and discovery `FeedActionPill`.
- Check the visible chip and the outer pressable separately. On narrow screens, check wrapping, long labels and counts, and larger text. Exercise selection on Android or iOS when available. In audit results, distinguish source findings from device verification.

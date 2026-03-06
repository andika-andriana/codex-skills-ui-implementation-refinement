---
name: ui-implementation-refinement
description: Refine Flutter visual and motion implementation to match approved Figma without changing UX flow, layout hierarchy, business logic, or design tokens. Use when implementing or polishing screens/widgets/transitions in this repository according to UI_IMPLEMENTATION_GUIDE.md.
---

# UI Implementation Refinement

## Overview

Implement UI polish only. Keep design intent, information architecture, and feature behavior unchanged.

Treat `UI_IMPLEMENTATION_GUIDE.md` as the canonical project standard and load only the sections needed for the current task.

## Execute Workflow

1. Identify target UI scope (screen, reusable widget, transition, or modal behavior).
2. Open only relevant guide sections using the map in `references/guide-section-map.md`.
3. Audit current implementation against mandatory rules (`MUST` / `MUST NOT`).
4. Apply visual refinements at widget composition level only (spacing, typography application, wrappers, shadows, icon rendering).
5. Apply motion refinements with existing project motion defaults and conventions.
6. Verify no architecture, token-source, layout hierarchy, or business-logic drift.
7. Run formatting and relevant analysis/tests for touched files.

## Enforce Non-Negotiables

- Preserve approved Figma structure and UX flow.
- Refine implementation only; do not redesign.
- Do not edit design token sources or generated token files.
- Do not introduce a new design system.
- Prefer existing theme/tokens/components before introducing new primitives.
- Escalate ambiguity as a blocker; do not make unilateral design decisions.

## Apply Project Conventions

- Render header back navigation with `Assets.images.icLeftDirectionalBlack` via `ImageIcon(...provider())`; avoid `Icons.arrow_back` unless explicitly approved.
- Use `showAppModalBottomSheet` instead of direct `showModalBottomSheet` for app modal sheets.
- For login/register-style content transitions, animate selected content blocks (ordered `FadeinSlide`) and do not animate the selector control.
- Respect reduced-motion accessibility settings and degrade to minimal/no motion when enabled.
- For immediate-input screens (OTP/PIN/code), request focus from post-frame callback in `initState`; avoid initial `autofocus: true` route-push behavior.

## Use Motion Defaults

When design does not specify exact motion values, use:

- `kMotionDurationBase` (500ms)
- `kMotionCurveStandard` (`Curves.easeInOutCubic`)

For modal bottom sheets, prefer shared helper defaults unless approved override is required.

## Edit Boundaries

Focus edits in:

- `lib/theme/`
- `lib/constants/`
- `lib/widgets/`
- `lib/features/`
- `lib/routes/`

Keep reusable component responsibilities intact. Refine appearance, transitions, and minor interaction states only.

## References

- Canonical guide: `../../UI_IMPLEMENTATION_GUIDE.md`
- Section lookup: `references/guide-section-map.md`

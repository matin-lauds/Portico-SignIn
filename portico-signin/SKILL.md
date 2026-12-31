---
name: portico-signin
description: Design, implement or review sign-in, registration, recovery and verification screens. Use for accessible auth forms, passkey and provider prompts, alternate methods, error states and mobile layouts around an existing identity service.
license: Noncommercial use only. See LICENSE for terms and commercial permissions.
---

# Portico Sign-In

Work within the host application's visual system and identity contract. Resolve the linked files relative to this file. For a review, report gaps by screen with reproduction steps. For implementation, change only the requested surfaces. If the application has no identity service, label simulated interactions clearly and identify the missing callbacks.

## Workflow

1. Inspect the target application's existing routes, identity-provider capabilities, forms, design tokens, typography, buttons, dialogs, motion, localization, and accessibility conventions. Record what already exists; do not redesign unrelated screens.
2. Map the actual server-supported transitions using [flow patterns](references/flow-patterns.md). For each step record the allowed next actions, return destination and response to expired or canceled challenges. Never infer account existence, verification or successful login from a visual state.
3. Build a consistent visual vocabulary using [surface and motion](references/visual-system.md). On roomy desktop screens, balance an editorial/product preview with a vertically centered auth card. On small screens, prioritize action and legibility; retain a direct route to email and enabled providers. Decorative motion or preview is optional.
4. Implement states using native forms, persistent labels, appropriate autocomplete, focus management, and clear primary/secondary actions. To inspect the offline [example](assets/index.html), open it directly with fictional values. Adapt markup and scoped styles. Keep its simulated transitions out of deployed code.
5. Connect submit, cancel, resend, code verification, passkey and provider actions to documented host callbacks. Read [integration contract](references/integration.md). Preserve rate limits, existing challenges, factor policy, verified consent and session authorization.
6. Verify using the [review checklist](references/review-checklist.md). Exercise back navigation from a second factor and a slow response arriving after cancellation. Check keyboard focus, zoom, narrow viewports, motion and transparency preferences. Report tests run, unverified states and any missing service support.

## Typography and layout

For a new surface following Portico, use a light gray canvas and a centered desktop layout up to 58rem wide. Pair a large serif introduction with a 22.75rem glass card, a segmented sign-in and registration switch, one labeled entry step and graphite pill actions. Stack below 721px. Use the host's own name and artwork. Keep the [font stylesheet](assets/fonts/tinos.css) and its adjacent files together. Use Times New Roman, the bundled Tinos fallback and the CJK serif fallbacks in [auth.css](assets/auth.css). See [typography](references/visual-system.md#typography) for sizes and weights.

## Design defaults

- One visible main action per step; clear alternate methods, back, recovery and cancel paths.
- One coherent input geometry and accessible focus treatment across all stages.
- Stable shell, short transitions, optional illustration-to-preview crossfade. Pause decorative work in background tabs and on reduced motion; never gate sign-in on animation.
- Use a single paste-friendly text field for verification codes. Preserve leading zeros. Match the provider's format and use a numeric keyboard only for digit-only codes. Reject invalid lengths without truncating the pasted value.
- Show server-confirmed outcomes only. Errors should be concise, useful, non-enumerating and free of internal diagnostics.
- Don't store or expose typed credentials, one-time codes, recovery links, factor secrets or assertions; delegate credential handling to the host's vetted code.
- Reuse existing tokens and text; never copy another application's identity, data, branded assets or policy language.

## Resources

- [Visual system and motion](references/visual-system.md)
- [Flow patterns and microcopy](references/flow-patterns.md)
- [Host integration contract](references/integration.md)
- [Accessibility and review checklist](references/review-checklist.md)
- Offline design sample: [HTML](assets/index.html), [CSS](assets/auth.css), [JS](assets/preview.js).

For UI work, compare the rendered result with the [visual reference](references/preview.png). Keep the [font files and notices](assets/fonts/) together if reusing the sample styles.

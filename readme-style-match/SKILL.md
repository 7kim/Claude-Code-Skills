---
name: readme-style-match
description: Restyle a project README to match an example README's visual and structural style while preserving the target README's existing project facts, commands, components, sections, and wording. Use when the user asks to make one README look like another, copy README style, or apply a README example without changing substance.
---

# README Style Match

Restyle a target README so it feels like the example README, without turning it into a different project document.

## Core rule

Preserve the target README's substance:
- Keep its project facts, commands, config fields, paths, features, design notes, caveats, and license wording.
- Keep its existing components unless the user explicitly asks to add or remove one.
- Do not invent screenshots, metrics, badges, logos, claims, installation steps, or project capabilities.
- Add a logo/image block only when a suitable asset already exists in the repo or the user asks for one.

## Workflow

1. Read the example README fully.
2. Read the target README fully.
3. Identify the example's style traits: centered header, logo placement, tagline, badges, dividers, heading tone, emoji use, screenshots, tables, code fences, section order, and closing sections.
4. Map those style traits onto the target README using the target's existing content.
5. Make the smallest README-only diff that achieves the style match.
6. Review the diff and confirm no project facts or commands changed unless the user requested that.

## Style matching guidance

- Prefer changing headings, casing, spacing, dividers, and presentation before rewriting prose.
- Preserve target wording when the user says "same words" or similar.
- If the example has badges and the target already has badges, keep target badge meanings and colors unless they are clearly broken.
- If the example uses emoji headings, add comparable emoji headings to the target.
- If the example has screenshots but the target has no screenshot assets, do not fabricate placeholders; mention that no screenshot/logo was added because no asset exists.
- Keep code fences and tables semantically identical unless their formatting is broken.

## Final response

Say what changed and what was intentionally skipped. Be explicit when a logo or screenshot was not added because the repo did not already contain one.

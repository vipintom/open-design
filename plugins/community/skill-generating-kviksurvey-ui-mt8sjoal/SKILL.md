---
name: kviksurvey-design-system
description: Apply the KvikSurvey "Warm Neumorphic Glass & High-Precision Telemetry" system when generating dashboards, audit interfaces, or marketing UI for KvikSurvey, in light and dark themes.
user-invocable: true
---

# Skill: Generating KvikSurvey UI

## What is inside

- **Tokens:** `colors_and_type.css` (light + dark mirrors, typography classes) and `tokens.css` (radii, heights, spacing, shadows, motion).
- **Component recipes:** one definition file per family in `ui_kits/app/components/` — `buttons.css`, `pills-badges.css` (pills, beacons, squircles, avatars), `controls.css` (copy, switch, checkbox, table status), `fields.css` (input shell + text/password/textarea), `pickers.css` (select, date, autocomplete, slider, segment), `composites.css` (14 composite molecules), `icons.css` (Material Symbols engine + Feather lane + catalog tiles).
- **Composed interface:** `ui_kits/app/index.html` — dual-theme operations console with working theme toggle, filters, playback states.
- **Component library:** `ui_kits/app/colors.html` + `typography.html` + `icons.html` (foundation showcases: palette with copyable swatches and dark mirror; type families, scale ladder, do/don't; unified icon catalog with every approved ligature) and `library-atoms.html`, `library-form-inputs.html`, `library-composites.html` — live demos + spec tables for all 33 components, sharing `library.css` (doc chrome) and `library.js` (behaviors); pages carry inlined copies of the canonical sources, synced by `build.py`.
- **Brand assets:** `assets/kvik-app-icon.svg`, `assets/kvik-wordmark.svg`.

## Source Context

Evidence base: the product owner's canonical *KvikSurvey Design System & UI/UX Style Guide* (exact hex values, weights, radii, shadows, easing curves, and named patterns such as `app-universal-pill`, `app-beacon-dot`, the Klyr™ voice diarization timeline, and the floating audio capsule), plus the implemented token files in this package. The source record lives in `context/source-context.md` and `PROVENANCE.md`; the linked local folder `/Users/vipin/Code/design/kvik_dashboard` was empty at capture time, so no runtime binaries were copied.

## When to use this skill

Use it when designing or building KvikSurvey prototypes, mockups, dashboard interfaces, audit-review artifacts, or marketing pages; when reviewing generated UI for brand fit before a production build; or when extending the design system with new components that must match the warm command-center aesthetic in both themes.

## How to use

1. Read `DESIGN.md` end to end — it is the authoritative rules document.
2. Bind the `:root` (light blush) and `.theme-dark` (obsidian rosewood) tokens from `colors_and_type.css`, then `tokens.css`, into the first `<style>` block — or copy the compact inlined foundation from `ui_kits/app/index.html`, which renders standalone in sandboxed previews.
3. Match component shapes against `ui_kits/app/components/*.css`; compose screens the way `ui_kits/app/index.html` does.
4. Compare output against the `ui_kits/app/library-*.html` reference pages — every component's states, tones, and API contract are demonstrated there; copy brand marks only from `assets/`.
5. Re-run the package audit after changes: `"$OD_NODE_BIN" "$OD_BIN" tools connectors design-system-package-audit --path . --fail-on-warnings`.
6. After editing any canonical source (`components/*.css`, `library.css`, `library.js`, token files), re-sync the pages: `cd ui_kits/app && python3 build.py` — preview frames cannot resolve `<link>` references, so the pages carry inlined copies marked with `data-src`.

## Design-system highlights

- **Colors:** blush canvas `#f5e6e2` with porcelain `#fdf7f5` / white raised steps (≥1.14:1 per hop); obsidian rosewood `#120b0c→#352224` dark band; hero crimson `#dc3644` primary (white label AA 4.51:1) with dark-theme flip to `#f86c6f` + burgundy label; cyan `#00bcd4/#00e3fd` telemetry balance; violet reserved for Klyr™ AI. Every status tone ships a text-safe ink partner (`--*-ink`); data-viz ramp `--viz-1…6`. No pure blacks/grays; tints via `color-mix` only.
- **Typography:** Plus Jakarta Sans (display, negative tracking ≥32px, no faux italics) + Inter (body/UI; true italics reserved for editorial voice — ledes, margin notes, prose emphasis) + JetBrains Mono (every real number, weight 600–800, tabular numerals); ALL-CAPS labels carry +0.05em or more.
- **Spacing & radius:** 4px base scale; pills 9999px for controls, 24/16/14/12px steps for surfaces, 10px icon squircles; heights 48/44/40/36/28/52.
- **Shadows & glass:** resting `0 4px 12px rgba(87,38,32,.06)`; lift with 12% crimson tint; overlay `0 24px 60px rgba(46,16,14,.30)`; frosted panels blur 16–24px over ambient glow orbs.
- **Icons & layout:** squircle icon tiles and 36%-radius avatars; fixed 48px glass header; 12-column max-1440 dashboard; floating bottom capsule; ambient orbs behind content.
- **Interaction:** hover lifts −1px, press scales 0.96, focus shows the cyan halo, beacons pulse; honor `prefers-reduced-motion`.

## Hard rules

- Bind both theme token sets; never invent a third palette or use raw hex where a token exists.
- Translucent surfaces are always `color-mix(in srgb, var(--token) X%, transparent)` — 12% fills, 30–38% borders.
- Warm neutrals only; dark raised surfaces stay in the `#221517→#352224` band.
- Trust scores, latencies, timestamps, IDs, coordinates → JetBrains Mono 600–800 (`.ks-mono-stat/.ks-mono-id/.ks-mono-time/.ks-mono-code`).
- Geometry: buttons/badges/capsules = `--radius-pill`; large containers 24px; inputs 12px.
- Accent economy: one solid crimson CTA per action per viewport; cyan = telemetry; violet = Klyr™ AI; status colors only in status atoms (base for fills, ink for text).
- States as pairs: hover shifts background ±6–12% L and lifts; active scales 0.96; focus-visible always shows the ring; only disabled may reduce contrast.
- Charts: filled encodings, computed bar proportions (`--v/--max`), every point labeled.
- Honesty: illustrative metrics must be plausible and clearly demo-labeled; never present invented numbers as measured data.

## Signature compositions

- **Universal pill badge** (`.ks-pill` + tone class): leading beacon for live states, mono variant for IDs.
- **Two-column paper inspector:** left forensics (scorecard, diarization timeline, GPS pin), right printed-paper questionnaire with emerald-filled answers.
- **Diarization timeline:** pill track; crimson surveyor / green respondent / muted silence segments proportional to duration; white playhead + floating speed pill (1×/1.5×/2×).
- **Floating capsule:** bottom-centered frosted bar housing playback + verdict buttons (Accept/Flag/Reject stay tonal).
- **Ambient depth:** 1–2 fixed glow orbs (30vw, blur ≥90px, ≤50% opacity) behind glass panels.

## Anti-pattern guardrails

See `DESIGN.md` §9. Quick fails: cold blue enterprise styling, square controls, emoji icons, proportional-font metrics, unlabeled or outline-only charts, duplicate solid CTAs, hover that dims text below the contrast floor, pure-black dark mode.

## Provenance

Formalized by OpenDesign from candidate 90125899-6a84-494e-b0be-475a3201c98a.

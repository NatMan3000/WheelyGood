---
type: reference
title: "WheelyGood release notes and feature list"
description: "v1.1 and v1.2 release notes, the status line and the UI feature list for the WheelyGood sim racing wheel settings PWA."
created: 2026-11-15
---

# WheelyGood features

Moved verbatim from `CLAUDE.md` on 15 Nov 2026 (lean-rules P3-25). `CLAUDE.md` keeps the no `window.confirm` rule and the no-expander ruling.

## Status

**All 4 phases shipped (2026-05-30).** App builds clean, PWA-installable, offline-capable.
**Live on GitHub Pages (2026-05-31):** https://natman3000.github.io/WheelyGood/
**v1.1 "Fable upgrade" (2026-07-11)** — see below.

## v1.1 Upgrade (2026-07-11)

Design/UX context now lives in `PRODUCT.md` + `DESIGN.md` (impeccable-skill format) — read them before design work.

- **Context values everywhere:** every Simpedia card shows the value for the active rig+game (`contextValue()` in `data/settings.ts`) — accent = published rec ("your rig"), neutral = hardware default. Detail pages get a "Your rig" block (`recommendationsForContext()`) with the big value + provenance notes.
- **F1 25 on-wheel recs populated:** ClubSport DD values are Fanatec-official (SEN 360/FF 75/NDP 55/NFR 0/NIN 0/INT 10/FEI 100, from `research/f1-25-ffb-research-2026-05-30.md` §2); V2.5 SEN/FF are community-derived and say so in their notes. FH6 has no published on-wheel values — cards fall back to defaults.
- **Profile dial-in view:** `/saves/:id` is the dial-in page (`ProfileViewPage`) — big values grouped like the wheel menu, Share (clipboard export) + Edit. Two gestures per row: tap the ROW to tick it off (progress persisted per profile, `wg-applied-<id>` in localStorage); tap the VALUE to edit it inline (`SettingValueInput`, shared with the editor) — saves straight to the profile and clears that row's tick (changed value isn't on the wheel yet). Rec-drift hint with tap-to-apply appears while editing. The full editor moved to `/saves/:id/edit`.
- **Editor:** defaults to the ACTIVE setup+game; context switches no longer wipe typed values (rec-drift hint with tap-to-apply instead); inline two-step delete (no `window.confirm` — blocks browser automation and is banned UX); sticky bottom save bar.
- **Unified search:** Simpedia search covers name/abbr/description/subcategory/sweetSpot/warnings AND surfaces up to 4 Troubleshooter symptom matches ("From the Troubleshooter"). Troubleshooter has its own symptom search + per-area counts on the pills.
- **Simpedia header:** setup/game dropdowns stacked vertically top-right (ContextPicker `stacked` prop → compact right-aligned menus). Resolves the 2026-05-30 open thread.
- **Desktop:** shell widens to `lg:max-w-4xl` with 2-col card grids (settings/symptoms/profiles); form-ish pages (editor/compare/settings/view) self-cap at `max-w-2xl`. Detail pages carry the tread surface now.
- **Misc:** per-page `document.title` (`usePageTitle`), compare gets a "Differences only" toggle, Settings page shows real version + data provenance (`dataVersion`), app version 1.1.0.

Known lint debt (pre-existing): 3 `react-refresh/only-export-components` errors in `useGame`/`useProfiles`/`useSetup` (provider + hook share a file). Cosmetic; `bun run lint` fails on them.

## v1.2 (2026-07-11) — Setup Guide + Troubleshooter upgrades

- **Setup Guide** (`/guide`, full-screen outside the shell, `SetupGuidePage`): intro (inline ContextPicker to switch rig/game in place + how-to-open-the-tuning-menu) → one setting per step in wheel-menu order — big value via `contextValue`, rec notes/sweet spot, location path, AND the full detail always visible (direction cards, long-form details, interactions, warnings — Nathan ruled no expander, info-dense by default) → done screen with "Save as a profile" (recommended values). Position persists per rig+game (`wg-guide-pos-<setup>-<game>`). Entry points: accent CTA card on Simpedia (hidden mid-search) + Settings page section + PWA shortcut.
- **Fix sessions:** symptom pages carry a persistent Helped/No-change verdict per fix (`wg-fixlog-<symptomId>`; tap same verdict to clear; "Clear session"). Fix rows show the starting value for your rig. `contextFixes()` in `symptoms.ts` is the shared rig-filter (detail page + card counts).
- **Reverse lookup:** setting detail pages list "Fixes these symptoms" with direction arrows (`symptomsForSetting()`).
- **Symptom cards** show "N fixes" for the active rig (replaces the area chip).
- **Tuning-menu access** (`Setup.tuningMenuAccess`, verified vs Fanatec FAQ/quick guides 2026-07-11): shown on the selected Settings-page setup card + guide intro. FunkySwitch nav, hold-3s Standard↔Advanced; G920 = no on-wheel menu.
- **Compare vs stock:** Compare injects synthetic "★ Recommended (setup · game)" profiles for the active rig; guard relaxed to ≥1 real profile; B defaults to the rec matching A's game.
- **PWA shortcuts** (long-press app icon): Troubleshooter / Setup Guide / Saves.

## UI Features

- Red highlighting of on-wheel acronyms (SEN/FF/NDP/BRF…) in encyclopedia
- Game-specific fix badges on troubleshooter symptoms
- Game + setup brand logos (GameLogo/SetupLogo on white chips)
- Slider default-value labels
- Scroll-to-top on navigation

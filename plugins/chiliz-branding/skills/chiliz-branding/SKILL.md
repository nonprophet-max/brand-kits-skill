---
name: chiliz-branding
description: The fixed Chiliz brand system — color palette (with exact hex codes), typography (Atyp Text, PP Mori, Baket Fashion), logo and sub-brand lock-up rules, the Lutum clay-character imagery system, and brand values, extracted from the official Chiliz brand guidelines at live.standards.site/chiliz. Use this whenever building anything that needs to look and read like an official Chiliz asset — a presentation deck for Chiliz, a banner, a one-pager, marketing copy, or any design/copy work "for Chiliz," "on-brand for Chiliz," or for its sub-brands (Chiliz Sports, Greenhouse, Includ3d). This is a fixed brand kit, not a style suggestion — treat its colors, fonts, logo rules, and imagery system as constraints, not defaults to override.
---

# Chiliz Branding

This is a data skill, not a workflow skill. Its only job is to hand you the real Chiliz brand system so you don't have to invent one or guess at it.

Read [references/brand-kit.md](references/brand-kit.md) for the full palette (with hex codes), typography rules, logo and sub-brand lock-up rules, the Lutum imagery system, and brand values/positioning. Logo files go in `assets/logo/`, font files in `assets/fonts/` — see `assets/ASSETS.md` for how to fetch them (they're licensed/trademarked, so not bundled in this public repo).

## How to use this

- Treat everything in `brand-kit.md` as a **constraint**, not a suggestion. Don't let a design-intelligence skill (e.g. `ui-ux-pro-max`) or a build skill (e.g. `frontend-slides`) invent a different palette, swap in a different typeface, or reposition the logo outside its documented clear-space rule. Their job becomes "execute well within these constraints," not "propose alternatives."
- Where something isn't specified here (e.g. an exact chart style, a spacing scale, a specific layout pattern), it's fine to let a design skill fill the gap — just keep it consistent with the palette, type, and tone documented here.
- Chiliz Pepper Core (`#FF0051`) and the deep purples (Midnight/Eclipse) carry most of the brand weight — see the Colours section for exact usage proportions. Don't introduce colors outside the documented palette.
- **Atyp Text** is the primary typeface (headlines/subheads), **PP Mori** is supporting (body/CTAs), **Baket Fashion** is display-only (never body copy or CTAs). Both are commercial fonts — self-host via `@font-face` once you have the licensed files, don't substitute a Google Fonts lookalike.
- If the work involves character illustration, mascots, or narrative imagery, use the **Lutum** clay-character system documented here rather than generic stock photography or a different illustration style — it's Chiliz's dedicated imagery language, not an optional add-on.
- If the work is for a Chiliz sub-brand (Greenhouse, Chiliz Sports, Includ3d), the Chiliz logo must remain the visual hero — the sub-brand mark is always secondary, never co-equal.
- Pick the logo variant and lock-up ("Powered by Chiliz" vs. "Built on Chiliz") that matches the actual relationship being communicated — these aren't interchangeable, see the Logo section for the distinction.

## Being called from another skill

Skills like `presentation-deck` are meant to invoke this skill directly when the user names Chiliz (or one of its sub-brands) as the brand for whatever they're building, instead of asking the user to retype colors and fonts or falling back to a generic style-selection flow. If you're a build/design skill and this skill is available, prefer it over inventing a fresh brand system whenever the target is Chiliz.

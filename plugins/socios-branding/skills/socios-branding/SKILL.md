---
name: socios-branding
description: The fixed Socios.com brand system — color palette (with exact hex codes), typography (Sharp Grotesk + Galano Grotesque), logo files, voice/tone, and copy-style rules, extracted from the official brand.socios.com guidelines. Use this whenever building anything that needs to look and read like an official Socios.com asset — a presentation deck for Socios, a banner, a one-pager, marketing copy, or any design/copy work "for Socios," "for Socios.com," or "on-brand for Socios." This is a fixed brand kit, not a style suggestion — treat its colors, fonts, and logo usage rules as constraints, not defaults to override.
---

# Socios.com Branding

This is a data skill, not a workflow skill. Its only job is to hand you the real Socios.com brand system so you don't have to invent one or guess at it.

Read [references/brand-kit.md](references/brand-kit.md) for the full palette (with hex codes), typography rules, logo usage rules, and voice/tone/copy-style guidance. Logo files (SVG + PNG, black and white variants, horizontal/vertical/icon-only) are in `assets/logo/`. Font files (Sharp Grotesk and Galano Grotesque, full weight ranges as OTF) are in `assets/fonts/`.

## How to use this

- Treat everything in `brand-kit.md` as a **constraint**, not a suggestion. Don't let a design-intelligence skill (e.g. `ui-ux-pro-max`) or a build skill (e.g. `frontend-slides`) invent a different palette, swap in a different typeface, or reposition the logo outside its documented clear-space rule. Their job becomes "execute well within these constraints," not "propose alternatives."
- Where something isn't specified here (e.g. an exact chart style, a spacing scale, a specific layout pattern), it's fine to let a design skill fill the gap — just keep it consistent with the palette, type, and tone documented here.
- The copy-style rules apply to any text you write for Socios, not just visual design — active voice, "we" not "I," fan-first framing, one power word per paragraph. If you're writing slide copy, marketing copy, or captions for Socios, follow these too, not just the colors.
- Self-host the font files via `@font-face` pointing at the local `.otf` files in `assets/fonts/` — these aren't on Google Fonts or Fontshare, so a CDN font link won't work.
- Pick the logo variant that matches the background: white version (`_W`) on dark/blue fills, black version (`_B`) on light fills. Never place a same-color logo on a same-color background.

## Being called from another skill

Skills like `presentation-deck` are meant to invoke this skill directly when the user names Socios/Socios.com as the brand for whatever they're building, instead of asking the user to retype colors and fonts or falling back to a generic style-selection flow. If you're a build/design skill and this skill is available, prefer it over inventing a fresh brand system whenever the target is Socios.

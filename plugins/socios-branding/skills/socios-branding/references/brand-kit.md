# Socios.com Brand Kit

Extracted from the official brand guidelines at brand.socios.com (Brand core, Tone guide, Copy style, Our logo, Color palette, Font styles, Brand kit tabs).

## Brand core

- **Mission**: Empower every sports fan in the world through inspiration and innovation.
- **Vision**: Be the number one brand for fan engagement and rewards.
- **Positioning**: Reward fans for their passion — recognizing and rewarding fans with extraordinary experiences and exclusive rewards, wherever they are in the world.
- **Core values**: Empowerment, Inspiration, Innovation, Rewards.

## Voice and tone

**Voice** (consistent, who they are): Empowering, Motivational, Authentic, Engaging, Bold, Direct, Passionate.

**Tone** (adapts to context): Passionate, Inspirational, Energetic, Relatable, Humble, Playful, Confident.

**How they speak**:
- Empowering & Inspirational — encourage and motivate the community to live their passion.
- Motivational & Energetic — infuse messaging with energy and drive to action.
- Authentic & Relatable — connect on a personal level, genuine over polished.
- Provocative & Humble — challenge the status quo while staying grounded.
- Engaging & Playful — interactive, creative, breaks from the ordinary.
- Bold & Confident — make statements they stand behind, no hedging.
- Direct & Accessible — clarity and simplicity; say more by saying less.

**Copy style rules** (apply these when writing deck copy, not just visuals):
- **Active voice.** Direct, engaging, confident — avoid passive constructions.
- **"We," never "I."** First person plural — Socios.com is a team, not an individual voice.
- **Write to one, speak to many.** Make it feel like a one-to-one conversation, not a broadcast. Avoid generic, templated-sounding copy.
- **Lead with fans.** The community is the hero of the story, not Socios.com itself — frame benefits around what fans get, not what the company did.
- Use one "power word" per paragraph (e.g. drive, ignite, empower, unleash, inspire, conquer, unprecedented, game-changing) rather than stacking superlatives.
- Prefer storytelling over selling — lead with benefits and values, not features and specs.
- One complex word per sentence, max. Avoid jargon. Concise over elaborate.

## Color palette

| Name | Hex | RGB | CMYK | Pantone | Role |
|---|---|---|---|---|---|
| Persian Blue | `#1833CB` | 24, 51, 203 | 89, 82, 0, 0 | 2728C | Primary — tech sophistication, sporty energy |
| Eerie Black | `#212121` | 33, 33, 33 | 73, 67, 65, 78 | — | Grounding neutral, freshness/purity |
| Tomato Orange | `#FF5132` | 255, 81, 50 | 0, 84, 89, 0 | 821C | Accent — passion, fan enthusiasm, energy |
| Anti-flash White | `#EAEBEB` | 234, 235, 235 | 7, 5, 5, 0 | — | Grounding neutral, clean background |

Usage intent: blue carries the primary brand weight (tech + sport). Orange is a sharp accent, not a co-equal color — use it for emphasis, CTAs, or single highlight moments, not broad fills. Black and white round out the palette for contrast and legibility; they're also the "bridge" color when Socios needs to sit alongside a partner's own brand colors.

## Typography

- **Primary typeface — Sharp Grotesk**: headlines only. Bold, condensed, high-impact. Never substitute it into body copy. Files in `../assets/fonts/sharp-grotesk/` (weights: Thin, Light, Book, Medium, SemiBold, Bold, Black, each with a matching Italic, across two width variants `10`/`15`/`20`).
- **Secondary typeface — Galano Grotesque**: body/copy, used across all platforms. Clean, contemporary. Most commonly used weights: **Bold** (headlines within body context), **Medium** (body text), **SemiBold**. Light and Heavy are reserved for special instances only. Files in `../assets/fonts/galano-grotesque/`.
- Both are OTF files (not on Google Fonts/Fontshare) — self-host via `@font-face` pointing at the local files rather than a CDN link.

## Logo

- Shield shape signifying strength and unity among fan clubs; negative space forms a subtle "S".
- **Primary — Horizontal** (`SOCIOS-Horizontal_B.svg` / `_W.svg` for dark backgrounds): default for advertising, print, marketing collateral, press. Scalable.
- **Secondary — Vertical** (`SOCIOS-Vertical_B.svg` / `_W.svg`): internal communication, partner lock-ups, or tight spaces where the horizontal doesn't fit.
- **Icon-only** (`SOCIOS-Icon_B.svg` / `_W.svg`): shield mark alone, no wordmark — use for favicons, tight badge placements, watermarks.
- **Clear space**: minimum clear space around the logo equals the width/height of the "o" in the wordmark. Keep this zone free of any other graphic element, text, or edge.
- **On dark backgrounds**: always switch to the white (`_W`) variant, never place the black version on a dark fill.
- PNG equivalents are available alongside each SVG for raster contexts; prefer SVG wherever the output format supports it (crisper at any size, and it's what HTML slides should use).

## Applying this to a deck

- Palette: Persian Blue as the dominant color, Tomato Orange as a single deliberate accent (not evenly distributed), Eerie Black / Anti-flash White for text and grounding surfaces.
- Headlines in Sharp Grotesk Bold; body copy in Galano Grotesque Medium; sparing SemiBold for sub-heads or emphasis.
- Place the horizontal logo (white variant on any dark/blue slide, black variant on light slides) respecting its clear-space rule — title slide and closing slide at minimum, optionally a small icon-only mark as a running footer element.
- Copy on every slide should read as active-voice, fan-first, one clear "power word" per block — not generic corporate deck language.

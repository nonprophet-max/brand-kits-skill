# Brand Kits

A marketplace of one skill per brand. Each skill is a fixed, extracted brand system (colors, type, logo, voice) that other skills — like `presentation-deck` — can invoke directly instead of guessing at a brand's style or making the user retype it every time.

## Adding a new brand

1. Copy the shape of `plugins/socios-branding/`:
   ```
   plugins/<brand>-branding/
   ├── .claude-plugin/plugin.json
   └── skills/<brand>-branding/
       ├── SKILL.md
       ├── references/brand-kit.md
       └── assets/
           ├── logo/
           └── fonts/
   ```
2. Extract the brand's actual guidelines (palette hex codes, font files, logo files in both light/dark variants, voice/tone/copy rules) into `references/brand-kit.md` and `assets/`. Don't approximate colors from a screenshot when the real hex codes are available — get the source document or official brand portal.
3. Add an entry for it in `.claude-plugin/marketplace.json` (`plugins` array), matching the `socios-branding` entry's shape.
4. Install it: `/plugin install <brand>-branding@brand-kits`, `/plugin enable <brand>-branding@brand-kits`, `/reload-plugins`.

Keep each `SKILL.md` lean — its job is to point at `brand-kit.md` and state that the brand system is a constraint, not a suggestion, for whatever skill calls it. See `plugins/socios-branding/skills/socios-branding/SKILL.md` for the template.

# Getting the actual asset files

The font files (Sharp Grotesk, Galano Grotesque) and logo files (SVG/PNG) are intentionally excluded from this repo — they're commercially licensed / trademarked and not ours to redistribute publicly.

To populate `fonts/` and `logo/` locally, download them from the official Socios.com brand kit tab and unzip into the matching folders here:

https://brand.socios.com/socioscom-brand-guidelines/brand-kit

Expected structure once populated:

```
assets/
├── logo/
│   ├── SOCIOS-Horizontal_B.svg / _W.svg
│   ├── SOCIOS-Vertical_B.svg / _W.svg
│   ├── SOCIOS-Icon_B.svg / _W.svg
│   └── (PNG equivalents alongside each)
└── fonts/
    ├── galano-grotesque/   (all weights, .otf)
    └── sharp-grotesk/      (all weights, .otf)
```

See `../references/brand-kit.md` for exact hex codes, typography rules, and logo usage guidance — that part of the skill works even without the binary files present.

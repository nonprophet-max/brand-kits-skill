# Getting the actual asset files

The logo files (Pepper symbol, primary/vertical lock-ups, sub-brand marks, token, social icons) and font files (Atyp Text, PP Mori, Baket Fashion) are intentionally excluded from this repo — they're commercially licensed / trademarked and not ours to redistribute publicly.

Source: the official Chiliz brand guidelines at https://live.standards.site/chiliz/

Each asset section on the **Our Logo** page (`/chiliz/logo`) has its own "Download" button, which links out to a Dropbox folder:

- Symbol (Pepper mark)
- Primary logo
- Secondary vertical logo
- Powered by / Built on Chiliz lock-ups
- The Sports Blockchain lockup
- Token

Note: those Dropbox folder links require signing in or creating a Dropbox account to download — that's a Dropbox gate, not something this skill can bypass. Sign in with your own Dropbox account (or ask a Chiliz brand contact for direct files) to pull them down.

Fonts (Atyp Text, PP Mori, Baket Fashion) are linked via "Get font" buttons on the **Typography** page (`/chiliz/typography`) — these are commercial typefaces (Atyp Text by Dinamo, PP Mori by Pangram Pangram), so you'll need your own license/download credentials.

For questions or asset requests, the guidelines list:
- Calvin Sam, Global Head of Brand & Creative — calvin@chiliz.com
- Gianluigi Di Giacomo, Head of Design — gianluigi@chiliz.com
- Thiago Teixeira, Senior Designer — thiago.teixeira@chiliz.com

Expected structure once populated:

```
assets/
├── logo/
│   ├── pepper-symbol.svg / .png
│   ├── chiliz-primary-horizontal.svg / .png
│   ├── chiliz-secondary-vertical.svg / .png
│   ├── powered-by-chiliz.svg / built-on-chiliz.svg
│   ├── sports-blockchain-lockup.svg
│   ├── token.svg / .png
│   └── social-icons/
└── fonts/
    ├── atyp-text/     (Regular, Medium, Semibold, Bold)
    ├── pp-mori/        (Regular, Medium, Bold, ExtraBold)
    └── baket-fashion/  (Oblique)
```

See `../references/brand-kit.md` for exact hex codes, typography rules, logo usage guidance, and the Lutum imagery system — that part of the skill works even without the binary files present.

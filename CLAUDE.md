# adguard - Repository Conventions (for AI agents)

Public static site that publishes the signed iOS DNS-over-HTTPS (`.mobileconfig`) profile for Self-Labs AdGuard Home on GitHub Pages (`https://cateim.github.io/adguard/`).

The AdGuard Home Docker stack and full server setup guide live in the private `cateim/DIY` repository (`docs/adguard.md` and `assets/stacks/adguard.yml`).

## Stack and Files

- `index.html` - static installation page for iOS Safari.
- `adguard_doh_ios.mobileconfig` - Apple DNS profile template with `OnDemandRules` and `__ADGUARD_LAN_IP__` placeholder.
- `.github/workflows/static.yml` - injects `vars.ADGUARD_LAN_IP`, S/MIME signs the profile using `secrets.SIGN_KEY` and `secrets.SIGN_CRT`, builds `_site/`, and deploys to GitHub Pages.
- `README.md` - human-facing documentation in pt-BR.
- `CHANGELOG.md` - Keep a Changelog 1.1.0 with CalVer (`YYYY.M.R`).

## Critical Rules

- **Never commit** `ADGUARD_LAN_IP`, `sign.key`, `sign.crt`, or signed `.mobileconfig` files.
- **Keep `static.yml` signing and IP validation intact**: if `ADGUARD_LAN_IP`, `SIGN_KEY`, or `SIGN_CRT` is missing, the workflow must fail fast instead of publishing an unsigned or broken profile.
- **Conventional Commits** in English; default branch is `master`.
- **No em dashes or en dashes** anywhere in code, comments, docs, or commit messages.

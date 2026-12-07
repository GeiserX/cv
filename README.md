<p align="center">
  <img src="docs/images/banner.svg" alt="cv.geiser.cloud" width="900">
</p>

<h1 align="center">cv.geiser.cloud</h1>

<p align="center">Sergio Fernández's page and CV: <a href="https://cv.geiser.cloud/">cv.geiser.cloud</a></p>

---

One HTML file, no build. `index.html` holds the page and its print stylesheet, and the CV PDF at `/sergio-fernandez-cv.pdf` is printed from that same page on every deploy, so the two cannot drift apart.

## How it works

- `index.html` is the whole site. The page uses inline CSS, system fonts and self-hosted Umami for visit counts.
- Two blocks inside it are generated: the latest blog posts (from the [blog](https://geiser.cloud) RSS) and the top ten repositories by stars (from the GitHub API). `scripts/update_content.py` rewrites them and touches nothing else; `.github/workflows/update-content.yml` runs it every twelve hours and commits only when something changed. Hand-written project descriptions survive a refresh.
- `.github/workflows/pages.yml` deploys the site with GitHub Actions and prints the CV with headless Chrome. It fails if the CV runs past three A4 pages.
- `.github/workflows/portfolio.yml` rebuilds the blog's [portfolio page](https://geiser.cloud/portfolio/) from the same repository list every six hours through [ghost-github-portfolio](https://github.com/GeiserX/ghost-github-portfolio); its config is `portfolio/config.yml`.
- `docs/redesign/`, `docs/about-redesign/` and `docs/portfolio-redesign/` keep the 2026 redesign material: the content brief, the audit of the old site, the alternative mockups for this page, the blog's About page and its Portfolio page, and their screenshots.

## Editing

Edit `index.html` and push to `main`. To refresh the generated blocks by hand: `python3 scripts/update_content.py index.html` (`--check` exits 1 if the page is behind).

## Support this project

**Disclosure.** The hosting links below are affiliate links: if you sign up through them, the maintainer earns a
commission at no extra cost to you.

- [Hostinger VPS](https://www.hostinger.com/vps-hosting?REFERRALCODE=ZETQINFOOMAB): 20% off your first plan.
- [Railway](https://railway.com?referralCode=QfZlHJ): $20 of starter credit.

See all affiliate offers and ways to support GeiserX on [geiserx.github.io/referrals](https://geiserx.github.io/referrals/).

[CashPilot](https://github.com/GeiserX/CashPilot) is a self-hosted dashboard that runs passive-income apps on hardware
you already have. What it earns depends on your country, ISP and hardware. Its sign-up links are referral links that
also support these projects.

A star on GitHub helps other people find the project. You can also back the work on
[GitHub Sponsors](https://github.com/sponsors/geiserx), [Patreon](https://www.patreon.com/geiser) or
[Buy Me a Coffee](https://www.buymeacoffee.com/geiser).

## License

[GPL-3.0-or-later](LICENSE)

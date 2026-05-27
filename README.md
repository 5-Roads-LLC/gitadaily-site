# GitHub Pages — Gita Daily

This folder is a self-contained Jekyll site you can publish at
`https://srambala1.github.io/gitadaily/` in about ten minutes.

## Quick setup

1. Create a new public GitHub repo named **`gitadaily`** under your account.
2. Copy these four files (`index.md`, `privacy.md`, `support.md`, `_config.yml`)
   to the root of that repo.
3. In repo Settings → Pages → Source, choose **"Deploy from a branch"** and
   pick `main` / `(root)`.
4. Wait 30–60 seconds. The pages will be live at:
   - `https://srambala1.github.io/gitadaily/`
   - `https://srambala1.github.io/gitadaily/privacy/`
   - `https://srambala1.github.io/gitadaily/support/`
5. Paste those three URLs into App Store Connect (Marketing URL,
   Privacy Policy URL, Support URL respectively).

## Customizing

- Replace `srambala1` in `_config.yml` with your actual GitHub username
  (the one your repo lives under) if it's different.
- If you'd rather use a custom domain (e.g. `gitadaily.com/privacy`),
  configure a CNAME file and DNS — but this is optional. The
  `username.github.io/gitadaily/` URL is perfectly acceptable to Apple.
- The default theme is `jekyll-theme-cayman`. To change it, swap the
  `theme:` value in `_config.yml` for any
  [supported GitHub Pages theme](https://pages.github.com/themes/).

## Support email

The privacy and support pages reference **`gitadailysupport@gmail.com`**
(set up for v1.0). Use the same address as the support contact in App
Store Connect.

When v1.1 ships and you buy the `gitadaily.app` domain, update the
email reference in `privacy.md` and `support.md` and re-push to
GitHub Pages.

# Voltrix Games website

Static site for Voltrix Games LLC, hosted on GitHub Pages.

## Before going live, replace these placeholders
- `app-ads.txt`: `pub-0000000000000000` → your AdMob publisher ID (AdMob → Apps → View all apps → app-ads.txt, or Settings → Account information)
- `index.html`: `YOUR.PACKAGE.NAME` → the app's package name from Play Console
- `index.html` and `privacy.html`: `support@example.com` → your support email

## Custom domain (later)
1. Repo Settings → Pages → Custom domain → enter your domain (e.g. `voltrixgames.com`)
2. At your registrar, add the DNS records GitHub shows (A records for the root, CNAME `www` → `<username>.github.io`)
3. Tick "Enforce HTTPS" once it's available
4. Put the custom domain in Play Console → Store listing → Contact details → Website

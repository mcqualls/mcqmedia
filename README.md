# MCQ Media website (draft)

Static site for mcqmediallc.com, built for GitHub Pages. No build step is needed: upload the files as they are.

## Pages
- `index.html`: studio home
- `beards-of-iron.html`: game page
- `support.html`: support email and FAQ (Apple requires a support URL)
- `privacy.html`: privacy policy (Apple and Google require a privacy policy URL)
- `abaddon-all-hope-privacy.html`: Abaddon All Hope privacy and security page (13+), linked from privacy.html and the game page
- `tome-tender-privacy.html`: Tome Tender's own privacy policy, written for an all-ages (child-directed) game
- `style.css`, `img/`: shared styles and art taken from the game
- `CNAME`: tells GitHub Pages to serve the site at mcqmediallc.com

## Check before going live
- [ ] Fill in `[EFFECTIVE DATE]` in privacy.html.
- [ ] The privacy policy describes the planned launch setup: Google AdMob rewarded ads, the iPhone tracking prompt, and Apple in-app purchases. If the game launches without ads or purchases, remove those parts. Don't publish claims the game doesn't match yet.
- [ ] The support FAQ mentions a Restore Purchases button in the Shop. Add that button before launch, or edit the FAQ.
- [x] Age: Chris confirmed (2026-11-19) Beards of Iron and Abaddon All Hope are not directed to children under 13. Pick a matching App Store age rating.
- [x] Age: Chris confirmed (2026-12-06) Upper Valley is for all ages (Apple 4+, Google "Everyone"), as a general-audience app, not the Kids category or Designed for Families.
- [ ] Sotter: the policy says it sends Firebase Analytics play stats with no ad ids, has a Share play stats switch, and has no ads or purchases yet. Update the Sotter section before ads or purchases ship.
- [x] Tome Tender effective date set to January 31, 2027 (planned launch, Dec 2026). Change it if the launch moves.
- [ ] Tome Tender's policy says ads are child-directed and non-personalized with no tracking prompt, and that Firebase Analytics and Crashlytics send anonymous play stats and crash reports with no ad ids, matching the game's code (Dec 2026). Recheck it if the ad setup changes.
- [ ] Optional: have a lawyer look over the privacy policy.

## Putting it on GitHub Pages
1. Create a new **public** repository, for example `mcqmedia-site`, and upload everything in this folder to it.
2. In the repository, go to Settings, then Pages, choose "Deploy from a branch" with `main` and `/ (root)`, and set the custom domain to `mcqmediallc.com`.
3. In Porkbun DNS, replace the ALIAS record and the `*` CNAME record (both point at uixie.porkbun.com) with GitHub's records. Leave the iCloud email records (MX, TXT, DKIM) alone.
4. Once GitHub shows the domain as verified, tick "Enforce HTTPS".

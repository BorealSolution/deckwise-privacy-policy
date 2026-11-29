# Deckwise Privacy Policy & Support Website

Single-page Privacy Policy and Support site for the **Deckwise** app (package `io.github.borealsolution.deckwise`), published on Google Play under **Boreal Solution** and hosted on GitHub Pages.

Live URL once published: `https://borealsolution.github.io/deckwise-privacy-policy/`

## Before publishing

1. The contact address in both cards is the shared Boreal Solution support address (supportsleepbound@gmail.com).
2. Re-read the policy against the current app. It describes the app as of 2026-11-28: on-device progress only, Google Play Billing on the device for purchases (no purchase server), Google AdMob ads for free users only (section 3), Firebase Analytics and Crashlytics (section 4), opt-in local reminders, Google Play's rating window, no GPS location. If you add or remove a service, update sections 2 to 4, 7 and 12 first.
3. Make the Google Play Data safety form match this page (AdMob: device IDs, approximate location, app interactions, diagnostics; Firebase: app interactions, purchase history, device IDs, diagnostics and crash logs).

## Publish on GitHub Pages

1. On GitHub, create a new **public** repository named `deckwise-privacy-policy` under the `BorealSolution` account, without a README, license or `.gitignore`.
2. In this folder:
   ```bash
   git init
   git add .
   git commit -m "Deckwise privacy policy and support page"
   git branch -M main
   git remote add origin https://github.com/BorealSolution/deckwise-privacy-policy.git
   git push -u origin main
   ```
3. In the repository: **Settings → Pages → Build and deployment → Deploy from a branch → `main` / root → Save**.
4. After a minute the page is live at the URL above. Put that URL in the Play Console (App content → Privacy policy) and in the store listing's support section.

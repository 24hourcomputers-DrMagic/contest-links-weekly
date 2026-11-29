# Contest Links Weekly — PWA ($1/month)

Plain HTML/JS installable PWA. No build step.

## Run
    cd contest-app && python3 -m http.server 8080   # open http://localhost:8080
Install: Chrome/Edge "Install app" icon, or the Android Google Play app (Android-only release; no iOS build). Works offline after the first load (sw.js caches everything).

## Files
- index.html, app.js (all screens/logic), style.css
- contests.json: 298 links seeded from /workspace/newsletter/contest-links.csv (fields n,u,p,c,s,f,r)
- manifest.webmanifest, icon.svg, sw.js (bump `clw-v1` when you change files)
- Heroic_Age.mp3: "Heroic Age" Kevin MacLeod (incompetech.com), CC BY 4.0 https://creativecommons.org/licenses/by/4.0/ (music off by default)

## Modify
- Contests: regenerate contests.json from the CSV (see the python one-liner in the repo history) or edit it directly.
- Screens: the `V` object in app.js (onboarding, issue, library, track, subscribe, settings).
- Data is in localStorage key `clw`.

## Payments: Google Play Billing in the Android app; Stripe test checkout on the website
`billing.js` still uses the Digital Goods API and Payment Request API for the Play product `monthly_1cad` (C$1/month). This app's origin/main price is C$1/month only; there is no yearly plan in the live product, so this branch does not add one.
- **Inside the Android TWA** (Digital Goods API available, or `source=twa` / Android referrer): Play Billing is the only payment path. Stripe is never shown, per Play policy.
- **Plain browsers:** the Plan screen shows a Subscribe button that opens the Stripe test Payment Link for the C$1 monthly plan. After payment, Stripe redirects back to this site with `?stripe=success&plan=monthly&session_id=...`. The app then unlocks the paid plan on this device and shows a clear note that server-side verification is still missing.
- **Before going live:** deploy a webhook that verifies `checkout.session.completed` / `checkout.session.async_payment_succeeded`, switch the Payment Link to live keys only with an explicit yes, and do not rely on the local unlock. Stripe Tax is configured on the account but this test link does not enable automatic tax; there are no tax registrations yet, so GST/PST is not collected at checkout.
- **Do not merge this branch or put live keys on the site without that yes.**

## Deploy
Any static host. GitHub Pages: push to `main`, Settings > Pages > Deploy from branch `main` / root.

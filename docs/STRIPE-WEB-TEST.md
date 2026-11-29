# Stripe web checkout (TEST MODE only)

This branch adds Stripe Payment Links for website subscriptions. Nothing here is live.

## What was created (Stripe test mode, account helpandwin.ca, livemode=false)

### Butterfly Contests
- Product: `prod_ViOuAoF3tFVy1T`
- Monthly C$2: `price_1Ugy6dPqnYHgoJBLkPCjtiaI` — Payment Link `plink_1Ugy6wPqnYHgoJBLFcZdPeLy` — https://buy.stripe.com/test_fZu28t1osedDbQB20f3Nm00
- Yearly C$10: `price_1Ugy6jPqnYHgoJBLdnyQZDQy` — Payment Link `plink_1Ugy6xPqnYHgoJBLUG6vwAoz` — https://buy.stripe.com/test_3cI4gBgjm8Tj5sd6gv3Nm01
- Success redirect: `https://24hourcomputers-drmagic.github.io/butterfly-contests/?stripe=success&plan=monthly|yearly&session_id={CHECKOUT_SESSION_ID}`

### Contest Links Weekly
- Product: `prod_ViOuowgVY5JAtW`
- Monthly C$1 only (matches origin/main): `price_1Ugy6ePqnYHgoJBLsgA8VTmQ` — Payment Link `plink_1Ugy6zPqnYHgoJBLdrAyVAYo` — https://buy.stripe.com/test_14A7sN9UYfhH8EpeN13Nm02
- Success redirect: `https://24hourcomputers-drmagic.github.io/contest-links-weekly/?stripe=success&plan=monthly&session_id={CHECKOUT_SESSION_ID}`

Payment Links have no cancel URL. A customer who backs out of Checkout simply leaves the Stripe page.

An older unrelated test product also exists on this account (`prod_VeI5VrYwshUTE8` "Contest app." at C$4.99/month). It was not used.

## Open gaps before going live
1. Server-side verification: listen for `checkout.session.completed` and `checkout.session.async_payment_succeeded`, then grant access. The local unlock after redirect is for testing only.
2. Live keys / live Payment Links: do not switch until there is an explicit yes. This branch must not be merged to main until then.
3. Play policy: keep Stripe hidden whenever the app is running as the Android TWA (`Billing.available()` or `Billing.isPlay()`).
4. Stripe Tax: account Tax Settings are already active (default tax code `txcd_10103001`, head office in Sooke, BC). There are no Tax registrations, and these test Payment Links have `automatic_tax` off, so GST/PST is not collected at checkout.
5. Contest Links Weekly price: the live app and this branch use C$1/month (`monthly_1cad`). There is no yearly plan on origin/main. A comment in members.js previously said "$12/yr"; that comment was corrected to match the $1 monthly plan. Unpushed local docs that mention C$2 / C$10 were not used.

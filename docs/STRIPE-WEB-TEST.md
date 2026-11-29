# Stripe web checkout

Live Payment Links for website subscriptions on Butterfly Contests and Contest Links Weekly. Use the URLs returned by the Stripe API; do not drop `test_` from a test link (those suffixes collide with unrelated live donate/support links).

Account: helpandwin.ca (`acct_1UczIKPqnYHgoJBL`).

## Live (livemode=true)

### Butterfly Contests
- Product: `prod_ViPELxRarDCbUh`
- Monthly C$2: `price_1UgyQTPqnYHgoJBLSJ2AmpK0` — Payment Link `plink_1UgyQePqnYHgoJBLelOer69G` — https://buy.stripe.com/aFa8wR0ko1qR4o9dIX3Nm04
- Yearly C$10: `price_1UgyQZPqnYHgoJBLGKfumS0m` — Payment Link `plink_1UgyQfPqnYHgoJBLmwyZbMsI` — https://buy.stripe.com/aFabJ3aZ24D36wh6gv3Nm05
- Success redirect: `https://24hourcomputers-drmagic.github.io/butterfly-contests/?stripe=success&plan=monthly|yearly&session_id={CHECKOUT_SESSION_ID}`

### Contest Links Weekly
- Product: `prod_ViPEprhveBKRwE`
- Monthly C$1: `price_1UgyQUPqnYHgoJBL3gqjhQM1` — Payment Link `plink_1UgyQhPqnYHgoJBLXJHVceyE` — https://buy.stripe.com/9B6bJ31os3yZ3k58oD3Nm06
- Success redirect: `https://24hourcomputers-drmagic.github.io/contest-links-weekly/?stripe=success&plan=monthly&session_id={CHECKOUT_SESSION_ID}`

Payment Links have no cancel URL.

## Earlier test-mode objects (not used on the live sites)
- Butterfly monthly: `plink_1Ugy6wPqnYHgoJBLFcZdPeLy` — https://buy.stripe.com/test_fZu28t1osedDbQB20f3Nm00
- Butterfly yearly: `plink_1Ugy6xPqnYHgoJBLUG6vwAoz` — https://buy.stripe.com/test_3cI4gBgjm8Tj5sd6gv3Nm01
- Contest Links Weekly monthly: `plink_1Ugy6zPqnYHgoJBLdrAyVAYo` — https://buy.stripe.com/test_14A7sN9UYfhH8EpeN13Nm02

## Open gaps
1. Server-side verification: listen for `checkout.session.completed` and `checkout.session.async_payment_succeeded`. The local unlock after redirect is not a substitute.
2. Play policy: keep Stripe hidden whenever the app is running as the Android TWA.
3. Stripe Tax: Tax Settings are active, but there are no Tax registrations and these Payment Links have `automatic_tax` off, so GST/PST is not collected at checkout.

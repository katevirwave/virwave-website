# VirWave Yoga booking (Stripe Payment Links)

Written 2 Dec 2026. Nothing below exists in Stripe yet: it is created only after Kate says yes.

## Why Payment Links, not a checkout on the site
virwave.com is a static site with no server, so a site-built Stripe Checkout would need a new
backend function just to take £10–£120 payments. Payment Links are hosted by Stripe, take cards,
Apple Pay and Google Pay, collect the extra fields we need, and can be edited or switched off in the
Dashboard without a site change. The site only holds the three link URLs and the timetable.

## Account
VirWave OAM UK Ltd (`acct_1UFFJaL9laiAiHY6`), GBP, live. Charges and payouts are enabled.

## Product and prices
One product, "VirWave Yoga, spring term 2027", with three one-off GBP prices:

| Price | Amount | Nickname |
|---|---|---|
| Term (10 classes) | £120.00 | `yoga-spring27-term` |
| Drop-in | £15.00 | `yoga-spring27-dropin` |
| Trial | £10.00 | `yoga-spring27-trial` |

No VAT is added (the prices are what families pay).

## Payment Links (one per price)
All three:
- Quantity adjustable 1–4 (one place per child, so siblings book together).
- Custom field 1, dropdown, required: "Which class?" with one option per confirmed class
  ("Kids yoga: Football (Tue)", "Kids yoga: Garden (Thu)" and "Family yoga").
  The labels carry no venue or time, so they only change if a class is added; they must
  match the names in `BOOKING.classes` in `yoga/index.html`.
- Phone number collected (for class-day messages). Email is always collected by Stripe.
- Text above the Pay button: "By booking you agree to the [booking terms](https://virwave.com/yoga/booking-terms).
  You'll fill in a consent and health form for each child before their first class."
- After payment: redirect to `https://virwave.com/yoga/booked`.
- Promotion codes allowed (for sibling or re-enrol discounts later).
- Metadata `programme=virwave-yoga`, `term=spring-2027`, `type=term|dropin|trial`.

Term link only:
- Custom field 2, text, optional: "VirWave app account email (for free app)".

Live links (2 Dec 2026): term https://buy.stripe.com/aFafZifsieID8py3FebjW00,
drop-in https://buy.stripe.com/cNi28sa7Y9oj21aa3CbjW01, trial https://buy.stripe.com/eVq9AU3JA0RNaxG5NmbjW02.
Dropdown values in payment exports are left over from earlier labels:
`familyclassmon415pmbetterswisscottage` = Kids yoga: Football (Tue),
`kids69thu345pmcastlehaven` = Kids yoga: Garden (Thu), `familyyoga` = Family yoga.
The text above Pay is not set (the dashboard has no field for it); /yoga/booked carries it instead.

Children's names, ages and health details are not collected in Stripe. They go on the consent
and health form, which is matched to the booking by the grown-up's email.

## Free app for term bookings (RevenueCat)
For each paid term booking with an app email: grant the Premium promotional entitlement in
RevenueCat to that account, ending 26 Mar 2027 (the day after the last class). Do this within two
working days (the booked page promises that). Manual to start; it can become a Stripe webhook
into Supabase later if bookings grow.

## Going live checklist
1. Kate updates Stripe public business details (Settings > Business > Public details): the
   description still describes AIKEI, which now belongs to Kithfold. Add VirWave app and
   in-person children's yoga classes. Set the support email to info@virwave.com.
2. Turn on email receipts for successful payments (Settings > Customer emails).
3. Create the product, prices and links above.
4. Put the link URLs in `BOOKING.links`, set the booked classes to `confirmed: true`.
5. Put the consent and health form URL in `FORMS_URL` in `yoga/booked/index.html`.
6. One real £10 trial purchase, then refund it.

## Changing things later
- Venue or time changes: edit `BOOKING.classes` and the "Which class?" dropdown options.
- A class is full: set `full: true` and remove its dropdown option.
- Close booking: deactivate the link in Stripe (the page button still points to it, so also clear the URL).

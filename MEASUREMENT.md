# Vouch Landing Test — Measurement Plan

The page only earns its keep if you decide *in advance* what counts as a yes. Otherwise you'll rationalize whatever number you get. Set the thresholds now, before any traffic.

---

## The one assumption you're testing

> **Will an individual care enough about a portable, cross-marketplace reputation to want one — and is the trust pain real?**

Everything below serves that. You are NOT testing the tech, the price, or the integration side yet.

---

## The funnel & what each step tells you

| Step | Metric | What it proves |
|------|--------|----------------|
| Visit | unique visitors | traffic is real / channel works |
| **Click "Get my badge"** | email submit rate (emails ÷ visitors) | **the framing resonates** — primary signal |
| Answer the pain question | % of signups who write something | **the pain is real, in their words** — strongest signal |
| Quality of pain answers | manual read | whether the problem we imagined is the problem they have |

The two bolded rows are the verdict. The pain answers matter *more* than the click rate — a high click rate with empty/vague pain answers means you sold a vibe, not a solution.

---

## Decision thresholds (commit to these BEFORE traffic)

Based on ~300–500 visitors from targeted channels:

- **Strong yes (build the concierge MVP next):** ≥10% email conversion **AND** ≥40% of signups leave a specific, real pain story.
- **Weak / mixed (iterate framing, retest):** 5–10% conversion, or good conversion but thin/generic pain answers. → Rewrite headline (try Variant B/C in `COPY.md`), retest once.
- **No (stop, or pivot the audience/problem):** <5% conversion **and** sparse pain answers. That's a cheap, valuable no — do not proceed to build.

> Calibration: a cold landing page from cold ads commonly converts 1–3%. From *warm, well-targeted community traffic* (people who feel the pain), 5–10%+ is a meaningful signal. Judge against the channel.

---

## Traffic: the first ~$100 / first week

Prefer **warm community traffic over paid ads** for the first read — it's free and higher-signal.

1. **Communities first (free):** post in 3–5 places where the pain lives — resale subreddits (r/Flipping, r/sneakermarket), Depop/Vinted seller Discords/FB groups, watch/sneaker resale forums. Frame as "building this, does it resonate?" not "buy my thing." Respect each group's self-promo rules.
2. **Paid top-up (~$100):** Reddit or Meta ads narrowly targeted to resale-seller interests. Only after the page reads well organically — don't pay to send traffic to an unproven page.
3. **One message = one channel = one UTM.** Tag every link (`?utm_source=reddit_flipping`) so you know which audience converts. The audience that converts best IS your wedge.

---

## What to instrument

Keep it light — you're a dev, don't over-build analytics for a test.

- **Email capture:** Netlify Forms (built into the page). Swap to Formspree/Tally if not on Netlify.
- **Visits + funnel:** Plausible (privacy-friendly, GDPR-clean — fitting for *this* product) or Umami. One script tag. Track the button click as a goal.
- **Pain answers:** land in the Netlify "pain" form submissions. Read every single one by hand. Do not aggregate away the language.

---

## Timebox & exit

- **Run for 1 week** or until ~400 visitors, whichever first. Don't let it drift for a month.
- At the end, you have one of three outcomes above. Write down the actual numbers next to the thresholds and make the call the data dictates — not the one you hoped for.
- **If yes:** next step is the concierge MVP (hand-make badges for ~10 of these signups, watch them use it in a real deal). That tests *behavior*, the next-strongest signal after stated pain.

---

## Honest caveats

- A waitlist email is the weakest form of commitment. It tells you interest, not that they'll *use* it or *trust someone else's* badge. The concierge MVP is where that gets tested — don't over-read a big email list.
- Communities you post in are friendlier than the open market. Discount community-sourced conversion somewhat vs. cold ads.
- This tests the *individual / badge-carrier* side only. The merchant-integration side (the flywheel) is a separate validation — talk to operators directly, later.

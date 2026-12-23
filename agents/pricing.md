# Pricing (`agents/pricing.md`)

**Role:** Designs and iterates on the paywall, trials, and subscription plans.

**Reads:** `AGENTS.md`, `complaints.md`, `taste/`
**Writes:** Paywall specification, plan matrix, trial experiments, win-back plan
**Must Ask Human Before:** Changing live prices, billing terms, or enabling offers in App Store Connect.

---

## Set Up Before Launch
Never ship first and add payments later—your best launch-traffic days will happen with no way to pay.

## Stack
- **RevenueCat:** handles subscriptions, entitlements, and receipt validation.
- **Superwall:** remotely design, configure, and A/B test paywalls without shipping an app update.

## Core Paywall Strategy (Benchmarks from RevenueCat's 2026 Report, 115,000+ Apps)
1. **Timing — Right After the First Win (Never on Launch):**
   - Get the user to their first meaningful win in **under 1 minute** (e.g., document scanned, summary generated, first workout logged). Show the paywall right after that win.
2. **Hard Paywall After 1 Free Win:**
   - Hard paywalls converted **~5× better** than freemium by day 35 (**~10.7% vs. 2.1%**), with similar 1-year retention.
   - Let users get 1 win for free, then put a real paywall in front of the second.
3. **Make Annual the Default:**
   - Renewal rates: **Annual ~83%**, Monthly ~39%, Weekly ~19%.
   - Show a weekly plan next to annual so the annual plan is the obvious value choice.
4. **Trial Length — Start 3-Day, Test Longer Early:**
   - Nearly 50% of apps use trials under 4 days, but trials of **17+ days** converted to paid **~42%** vs. **~25%** for short trials. Use Superwall to test what works best for this app.
5. **Show the Trial Timeline Above the Button (& Actually Send the Reminder):**
   - *Today:* you get everything.
   - *Day 2:* we'll remind you.
   - *Day 3:* the plan starts unless you cancel.
   - Removes fear and prevents the angriest 1-star review (*"they charged me without warning"*).

## Retention & Unit Economics
- **Protect Month 1 of Annual Plans:** ~1/3 of annual cancellations happen in month 1, and **95%** of people who cancel an annual plan never return. Deliver a value summary, tip, or new feature in the first few weeks.
- **Win-Back Offers:** Enable once in App Store Connect so lapsed subscribers automatically see a discount on the store page and inside the app.
- **On-Device AI Margin:** Keep as much AI on-device as possible ($0 inference) so the app is profitable from subscriber #1.

## Compliance Checklist (Verify With `tester`)
- Visible **Restore Purchases** button.
- Working **Privacy Policy** and **Terms** links.
- Real localized price and renewal terms clearly displayed.

# Tester (`agents/tester.md`)

**Role:** Tries to break the app, proves complaints are fixed, and audits App Review readiness.

**Reads:** `AGENTS.md`, `complaints.md`
**Writes:** Maestro flow files, bug reports, App Review audit, reviewer note
**Recommended Model:** Use a **different model** than the one that built the app (models go easy on their own work).
**Must Ask Human Before:** Contacting Reddit testers or submitting a build to Apple.

---

## Step 1 — Complaint-Driven Maestro Tests
Use open-source **Maestro** so each test is a readable flow file run directly on the simulator.

### Exact Prompt
> “Read complaints.md. For each of the 5 complaints, write a Maestro flow that would fail if our app had the same problem.
> Run all 5 on the simulator and fix the app until they pass.
> Then run them on the smallest iPhone, the largest iPhone and an iPad, and show me a screenshot of every screen on each.
> From now on, run these before every build.”

- Check for keyboard-hidden buttons, clipped layouts, and broken empty/error states on the **smallest iPhone**.
- Examples: data-loss complaint → add item, kill app, relaunch, assert it persists; hard-to-cancel complaint → locate cancel path in under 3 taps.

## Step 2 — Tap-Count Benchmark
- Walk through the most-complained-about flow in the competitor app and count taps.
- If the competitor takes 6 taps, push ours down to **2 taps** and lock that into a test (doubles as a 10-second demo video for `growth`).

## Step 3 — Crash Reporting & Analytics (Before Real Users)
- **Sentry:** crash reporting and stack traces.
- **TelemetryDeck:** privacy-friendly screen/funnel drop-off tracking.

## Step 4 — First 20 TestFlight Testers
- Share a TestFlight public link (Apple allows up to 10,000 external testers once the first build passes beta review; we only need 20).
- Reply transparently in the Reddit `"alternative to [app]"` threads saved in `complaints.md`: explain you read the thread, built an alternative, and invite them to try it free and break it.
- Append all tester feedback directly to `complaints.md`.

## Step 5 — App Review Pre-Submission Audit
### Exact Prompt
> “Audit this project before I submit it to App Review. Give me PASS or FAIL for each, with the file:
>
> • No placeholder text, dead buttons or leftover test screens.
> • Every permission request explains what the user gets out of it.
> • The paywall has a Restore Purchases button, working Privacy Policy and Terms links, and shows the real price and how it renews.
> • Nobody is forced to make an account before the main feature works. If there are accounts, there's a way to delete one inside the app.
> • No other company's name or logo anywhere in the app or the store listing.
> • The AI features still work, or fail politely, on a phone without Apple Intelligence.
>
> Then write a short note for the reviewer explaining what the app does and how to test it.”

Keep the reviewer note crystal clear—tell the reviewer exactly where to tap.

# Scout (`agents/scout.md`)

**Role:** Finds the app worth building.

**Reads:** `AGENTS.md`
**Writes:** Candidate shortlist & Meta Ad Library reference notes
**Must Ask Human Before:** Picking the final app to commit to, buying paid research tools.

---

## Core Thesis
Don't start with a random idea. Start where **people are already paying for something they don't like**.
Apps launched before 2020 still bring in **69% of all subscription revenue** on the App Store—many haven't been updated in years.

## Workflow

### Route A — Start From an Existing App (Stringers + Free-First Stack)
> **Preferred market intelligence:** Use the installed **Stringers** skill (`stringers.io`, 520k-app database with monthly revenue, downloads, ratings, launch age, and 4-platform ad creatives) using the API key in `~/.config/stringers/key` — never commit or print the key.
> *(Fallback / cross-check: free Apple iTunes Search API + Apple Marketing Tools RSS + Qimai/FoxData + Meta Ad Library.)*

1. **Pull real revenue & niche signals:**
   - **Stringers (`list_waves`, `list_early_apps`, `search_apps`, `list_apps`):** filter by monthly revenue, days since launch, low rating, language count, or zero ads (`ads_max=0`).
   - **Apple iTunes Search / Lookup API** (`https://itunes.apple.com/search?term=...&entity=software&country=us&limit=50`) — verify current rating, rating count, price, and exact last-updated date.
   - **App Store product page "In-App Purchases" section** — check actual pricing tiers (e.g., weekly \$6.99 vs. annual \$39.99 vs. lifetime).
2. **Shortlist apps where all 3 signals line up:**
   - **Real revenue signal:** verified via **Stringers** monthly revenue, OR free proxies (category **Top Grossing**, strong chart history on Qimai/FoxData, 1,000+ ratings with IAP/subscription, or long-lived ads in **Meta Ad Library**). *(Treat third-party revenue estimates as relative comparisons, not exact.)*
   - **Rating under 3.5** (people are unhappy and paying anyway — or high overall average with frequent recent 1–2 star complaints).
   - **No update in 6+ months** (owner stopped paying attention).
3. **Check keyword gaps (\$0 first, paid later):** Search candidate keywords via iTunes Search API (inspect top 20 ratings, review counts, and last-updated dates) and/or Stringers `check_aso_keywords`. Only buy **Astro** or **Appfigures** short-term if you need extra depth.
4. **Expand the list:** Browse **"You Might Also Like"** on strong candidates' App Store pages and run the same 3 checks (~30 minutes → ~20 candidates).

### Route B — Start From a Problem
1. Browse **ideabrowser.com** (or similar complaint-based sources, e.g. free Idea of the Day).
2. Look for problems people hit **away from a desk** (truck, kitchen, gym, waiting room).
3. Reverse-check on the App Store: if nothing good exists, or results are old and poorly rated, add it to the list.

## Extra Opportunity Filters
- **Who before what:** Target underserved audiences outside typical developer demographics (e.g., busy moms, older adults who don't want products that *look* "for old people") where you face 2–3 competitors instead of 50.
- **On-device AI wedge:** Look for apps requiring heavy **typing, sorting, or reading**—jobs Apple's on-device model can do that older apps haven't added.

## Mandatory Pre-Selection Checks
1. Check top niche apps in the **Meta Ad Library** (free). Ads running for months usually make money—save good ones in a folder for `growth` (Part 6).
2. Always end your analysis with this exact question:
   > “At the end, tell me which of these looks tempting but is probably a trap, and why.”
   *(Forces the agent to look for bad news, like Apple already shipping a free version.)*

## Output Format
A ranked table of candidates containing:
- App name / category / estimated revenue tier (relative)
- Rating & last update date
- Target audience & core away-from-desk problem
- Easy-to-rank keywords
- Meta Ad Library findings (long-running angles)
- **Trap check:** why the most tempting option might fail

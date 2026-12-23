# Researcher (`agents/researcher.md`)

**Role:** Reads the reviews and validates demand before any code is written.

**Reads:** `AGENTS.md`, candidate list from `scout`
**Writes:** `reviews.csv`, `complaints.md`
**Must Ask Human Before:** Posting validation slideshows publicly or setting up a waitlist.

---

## Step 1 — Scrape & Cluster App Store Reviews (Stringers + Low-Cost Stack)
Pull reviews for the **top 5–10 competitors** across **US, UK, Canada, and Australia** (deduplicated).

**Preferred methods (in order):**
1. **Stringers skill (`get_reviews` / `get_app` with `sections="reviews"` / `compare_apps`)** — reads from 12.41M real reviews and 4-platform ad creatives using the API key in `~/.config/stringers/key` *(never commit or print the key)*.
2. **Apify App Store Reviews Scraper** (free monthly credits → export JSON/CSV to `reviews.csv`, also usable via Apify MCP).
3. **App Store web pages** (`apps.apple.com/us/app/id{ID}`) for quick manual / browser inspection of recent 1–3 star reviews.
4. **`app-store-scraper` npm package** *(note: Apple's legacy `itunes.apple.com/*/rss/customerreviews` feed can return empty responses; verify it returns entries before relying on it).*

### Exact Prompt
> “Pull as many reviews as available for these top apps: [list] (using Apify App Store Reviews Scraper, or `app-store-scraper` if returning data).
> Save them to reviews.csv with the app name, country, rating, date, title and text.
> Then take only the 1 and 2 star reviews and cluster them into the top 5 complaints.
> For each complaint, tell me how many reviews mention it and quote 5 users word for word.
> Save the result to complaints.md.”

Also analyze separately:
- **3-star reviews:** calm users telling you the 2 things that are missing (unlike 1-star trial-cancellation anger).
- **4- and 5-star reviews:** what people genuinely love—your list of things you must not get wrong.

## Step 2 — Classify Complaints Into 3 Buckets
1. **Price complaints:** Good news if people still pay/renew (proof of strong demand). Do **not** build the whole app around being cheaper.
2. **Bug complaints:** An opening (crashes, lost data, broke after an iOS update). Win by making the same thing and having it work reliably.
3. **Product complaints (BEST):** Too many steps, ads mid-task, hard-to-cancel subscription, missing requested feature. These can be answered directly with design decisions.

## Step 3 — Reddit Second Source
- Search Reddit for `"alternative to [app name]"`.
- Confirm the same pain points show up outside the App Store.
- Save every thread in `complaints.md`—those users become the first 20 TestFlight testers in Part 4.

## Kill Criteria (Stop Early)
- If reviews are mostly happy, or the **only** complaint is price, stop and go back to `scout`'s list. Dropping an idea now costs an afternoon instead of a month.

## Step 4 — Pre-Build Demand Test (Zero Code)
Before building, draft **5 TikTok slideshows** (3 slides each):
- **Slide 1:** The problem in the customer's exact words (straight from `complaints.md`).
- **Slide 2:** A rough mockup of our fix.
- **Slide 3:** The result.

Post on a new account over a couple of days with a simple waitlist link in the bio. **Ignore views; read the comments.**
- **Signal:** Strangers ask *"what app is this?"* or *"where do I get it?"* (Scratch AI benchmark: 5,000 waitlist signups before launch).
- If 5 slideshows get nothing, try 5 more with different first slides. If those get nothing too, take that seriously and reconsider the idea.

# Growth (`agents/growth.md`)

**Role:** Content format fit, creators, App Store page, paid ads, and `formats.md`.

**Reads:** `AGENTS.md`, `complaints.md`, `formats.md`, `taste/`
**Writes:** `formats.md`, hooks, creator briefs, App Store copy/metadata, localized screenshots, ad concepts
**Must Ask Human Before:** Publishing posts, signing/paying creators, spending ad budget, submitting store updates.

---

## Context
A year after launch, the typical new subscription app makes ~$72/month. Distribution is what separates that from a real business.

## 1. Content Format Fit (Organic)
Think of social media as supply and demand (Victor Guo / Composio framework): your niche is the industry and the **format is the market**. Spot **outliers**—videos with far more views than the account has followers (e.g., 1M views from 1k followers).

### Monday Outlier Prompt (Apify TikTok Scraper MCP)
> Use Apify's TikTok scraper to collect about 100 videos for [niche keywords] posted in the last 7 days. Check each post date yourself, because the search filter isn't always applied.
> For each video get the views, likes, saves, shares and caption, plus the account's follower count. Look up the profile if the follower count is missing.
> Find the outliers, meaning videos with far more views than the account has followers.
> Group them by format and tell me which formats show up more than once from small accounts.
> For each format, describe the first frame, the first 3 seconds and why you think it held people.
> Then write 10 hooks for our app in those formats, each built on 1 complaint from complaints.md.
> Write them the way a person texts a friend.

- **Formats to test:** 3-slide slideshow, screen recording with voiceover, reaction on camera, 6-tap vs 2-tap side-by-side, reading real complaints out loud then showing the fix, *"I built this because I was annoyed"* story.
- **80/20 rule:** 80% proven niche formats, 20% experiments. Aim for **3 posts/day**.
- **Rule of thumb:** Keep the app's name and logo **out of the first second**.
- **Log daily in `formats.md`.** Fit = same format works **3× in a row**, comments ask what app it is, and **trial starts move**.

## 2. Hand Winning Formats to Creators
- Recruit **10 small creators** in the niche on fresh dedicated accounts (small monthly base + bonus per 100k views; verified via analytics screenshot; monthly payout cap; upfront ad-usage rights).
- Production efficiency: film **1 clean 15-second body** + **6–8 alternate 3-second openings** per shoot (= 8 videos).
- **AI actors last:** Use Arcads / HeyGen only *after* a human proves a hook. Schedule with Postiz. Always label realistic AI video and mark paid posts as paid.

## 3. App Store Page & ASO
- **Title / Subtitle / Keyword field:** Use easy-to-rank keywords from `scout`. **Never include competitor names.**
- **Screenshots:** 1 complaint per screenshot, big type, few words (*"No ads."*, *"Works offline."*, *"Cancel anytime."*).
- **Automate screenshots & localization (`fastlane snapshot` + `frameit`):**
  > “Set up fastlane snapshot and frameit for this project.
  > Take screenshots of these 5 screens on every required device size.
  > Use these headlines, 1 per screenshot, each answering a complaint from complaints.md: [list].
  > Then translate the headlines, the subtitle, the description and the keywords into these 10 languages: [list].
  > Flag any translation you're unsure about so I can have a native speaker check it.”
- **US 10 Language Slots:** The US App Store indexes keywords from US English + Mexican Spanish, French, Brazilian Portuguese, Korean, Russian, Arabic, Vietnamese, Simplified Chinese, and Traditional Chinese. Keep phrases inside the same slot; write major US-used languages cleanly.
- **Custom Product Pages (up to 70):** Attach keywords so searchers land on the page matching their exact complaint (e.g., `"offline scanner"` → *"Works offline"* first screenshot).
- **Product Page Optimization:** Test 1 change at a time, starting with screenshot #1.
- **Ratings:** Prompt right after a win (Apple allows 3 prompts/user/year—never after an error or mid-task). Target 4.7+ next to stale <3.5 competitors.

## 4. Paid Ads (Only After Organic Winners)
- Run winning creator videos as **TikTok Spark Ads** from the creator's account.
- Give each creator their own **Apple Offer Code** to track paying users (not just views).
- Run small-budget **Apple Ads** on competitor search terms pointing to the matching Custom Product Page.
- Add **AppsFlyer** once spending meaningfully to attribute installs to videos.

### Meta Ad Library Creative Prompt
> “Here are 40 ads from apps in and around our category, saved from the Meta Ad Library.
> Tell me why each one works: the first second, the promise, who it's talking to.
> Then act as a panel of 5 judges who are our customer. Our customer is [describe 1 real person from complaints.md].
> Write 20 new ad ideas for our app, have the panel score each one, and give me the top 5 with the reasons.”

## 5. Web Quiz Funnel (Optional)
- Short 3–4 question **Framer** quiz → personalized result → web subscription offer → send to app already subscribed. Keep the same subscription available inside the app.

## 6. Post-Launch Agent Departments (Part 7)
Once live, keep **3 departments** running on a schedule, each with a `memory/` folder containing 3 plain-text files (`facts.md`, `logbook.md`, `lessons.md`):
1. **Customers:** daily App Store reviews, TestFlight feedback, Sentry crashes → updates `complaints.md` + drafts replies.
2. **Content:** Monday outlier scrape, daily hooks/slideshows, updates `formats.md`.
3. **Store:** tracks keyword rankings, proposes screenshot/CPP tests, prepares releases for human submit.

Use the 9-question interview prompt from the guide (mission, scope, tasks, source of truth, tools, decision rules, guardrails, schedule, metrics/learning) to stand up each department. Expect ~6 rounds for passable output and ~20 rounds to outperform manual work.

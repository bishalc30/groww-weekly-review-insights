# Groww Weekly Review Insights

Turns raw Groww Play Store reviews into a weekly internal **product pulse** and a ready-to-use **fee explainer** for support, with a human approval step before anything is saved or emailed.

**Live demo:** https://groww-weekly-review-insights.vercel.app

Built for NextLeap PM Fellowship, Milestone 5 (RAGs and Context Engineering). Concept project, not affiliated with Groww.

---

## The problem

Groww gets hundreds of reviews a week. Product teams need to know what is going wrong and what is trending. Support teams keep answering the same confusion about charges. This workflow does both from the same reviews.

## Fee issue identified from reviews

**Brokerage and per-trade charges: users can't tell what makes up the total deduction.**

Most fee reviews say "brokerage is too high", but the confusion underneath is that users see one total deduction and call all of it brokerage. In reality it combines brokerage, DP charges on selling, GST and statutory charges (STT, stamp duty, exchange and SEBI fees). Examples from reviews: brokerage "charged on buy, sell and withdrawal", "a month's charges taken in one day", "P&L showed profit but charges made it a loss".

The fee explainer breaks down what is charged on a trade and where to see it, using only verified facts from Groww's official pages.

---

## How it works

1. **Scrape:** about 12 weeks of Groww Play Store reviews (all star ratings, English and Hindi) with `google-play-scraper`
2. **Clean:** strip emojis, drop emoji-only, very short (under 5 words) and duplicate reviews, add a week label. 10,470 raw reviews become 2,468 clean ones. Every language is kept, including Hinglish.
3. **Tag with AI:** each week's reviews go to the LLM in batches of 40. Each review gets: keep or drop, one of 5 fixed themes, a fee flag, a fee name and a frustration level. Results are cached per week.
4. **Pick facts (no AI):** Python selects the top 3 themes, one real quote per theme, the week-over-week trend and the fee issue
5. **Write the pulse:** the LLM writes a note of 250 words or fewer, using only those facts
6. **Fee explainer:** the LLM rewrites verified Groww facts into at most 6 neutral bullets, with 2 official links and a "Last checked" date
7. **Approval gate:** the entry is shown and nothing happens until a human types `yes`
8. **Actions after approval:** append the entry to a Google Doc and create a Gmail draft (never auto-sent)

**Design principle:** code handles the facts, AI handles the language, and code checks the AI.

**Fixed themes:** App bugs and performance, Charges and fees, Customer support, Payments and withdrawals, Trading and investing experience

---

## Where the approval happens

- **Real approval:** in the Jupyter notebook. The "Approval gate: ask for approval" cell waits for `yes`. On `no`, nothing is written. On `yes`, it appends to the Google Doc (readable entry plus a structured JSON record) and creates a Gmail draft through the Google Docs and Gmail APIs.
- **Website:** the approval panel is a **demo**. It previews the Doc entry and the Gmail draft, but does not write anything, because a public write button would let any visitor write to the owner's Doc and Gmail.

Public log of approved entries: https://docs.google.com/document/d/1Zkz-KbOexXYCUeibw-cjNzAg7ajUOzweaS822ijjw7I

**MCP note:** this uses MCP-style tool actions with approval gating (function calls to the Google Docs and Gmail APIs behind a human approval step), which the brief accepts. It is not a standalone MCP server.

---

## Evals (quality checks in code)

Every pulse is checked by Python, not by the AI itself. If a check fails, the AI is asked to fix only that problem, up to 3 times.

| Check | Rule |
|---|---|
| Length | 250 words or fewer |
| Quotes | Every quote matches the original review word for word; non-English quotes carry an English translation |
| Numbers | Every number must come from the data, so no invented figures |
| Causes | No cause stated as fact (for example "regression" or "due to the update"); the pulse says how many reviews mention it instead |
| Fee explainer | 1 to 6 bullets, every number present in the verified facts |

**Results:** all 11 weekly pulses pass every check.

**What the evals caught while building:**
- Pulses at 265 to 275 words, so the word target was lowered and quote length capped
- Invented numbers such as "24-hour" and "under 5 minutes" in action ideas, which were removed
- "Regression after the recent release" stated as fact, when only 5 of 31 bug reviews mentioned an update, reworded to say how many reviews mention it
- A false positive: the cause-word rule flagged a real user's quote. The rule was scoped to the AI's own text, since user quotes must stay exact.
- Quotes changed by the AI, so the quotes section is now written by code, not the LLM

---

## Tech stack

- **Data:** Python, pandas, google-play-scraper
- **LLM:** `openai/gpt-oss-120b` on Groq (free tier), low reasoning effort, JSON output for tagging
- **Actions:** Google Docs API and Gmail API (OAuth)
- **Website:** static HTML with Tailwind, designed in Google Stitch, hosted on Vercel. It reads `weeks.json`, so visitors trigger no AI calls.

## Repo contents

| File | What it is |
|---|---|
| `index.html` | The dashboard (desktop and mobile) |
| `weeks.json` | All 11 weeks of results: stats, themes, quotes, trend, pulse, fee explainer, sources |
| `code_mobile.html` | Mobile design reference from Stitch |
| `review_pulse_design_system.md` | Colours, type and spacing |

The notebook (scrape, clean, tag, pulse, fee explainer, approval) runs locally because it needs private Google and Groq keys. No keys are stored in this repo.

## How to run

**Website locally:**
```bash
python -m http.server
```
Open http://localhost:8000 (opening the file directly will not load `weeks.json`).

**Pipeline (notebook):**
1. Install: `pip install google-play-scraper pandas groq python-dotenv google-api-python-client google-auth-oauthlib`
2. Put your Groq key in `groq.env` as `GROQ_API_KEY=...`
3. Create a Google Cloud project, enable the Docs and Gmail APIs, create a Desktop OAuth client and save it as `credentials.json`
4. Run the cells top to bottom: scrape, clean, sign in, tag, pulse, fee explainer, approval
5. Run "Build all weeks" to regenerate `weeks.json`

---

## Sources

- Groww app on Google Play (review source): https://play.google.com/store/apps/details?id=com.nextbillion.groww
- Groww pricing, stocks: https://groww.in/pricing/stocks
- Groww help, charges in the contract note and report: https://groww.in/help/stocks,-f&o,-ipo-&-mtf/discoverable/what-are-the-different-charges-mentioned-in-the-report
- Groww help, charge for a delivery buy order: https://groww.in/help/stocks,-f&o,-ipo-&-mtf/sx-pricing/what-is-the-charge-for-buy-order-delivery
- Groww help, what fees Groww charges: https://groww.in/help/payments/payments-charges/what-fees-does-groww-charge--58
- Groww pricing, futures and options (pledge charges): https://groww.in/pricing/futures-and-options

Last checked: 18 Dec 2026. Facts are copied from these pages, not fetched live, so the date is updated by hand after re-checking.

---

## Known limits

- Groww's own pages disagree on the minimum brokerage (Rs 2 on one page, Rs 5 on others), so the explainer only uses facts that match across pages and leaves out exact STT and stamp duty rates
- Counts are raw review counts. Review volume changes week to week, so shares would be a fairer comparison.
- With about 200 reviews a week, changes of 2 or 3 are normal noise. Only bigger jumps are worth acting on.
- The number check allows 1, 2 and 3 for list numbering, so a small invented number in an action idea could slip through
- Only Google Play reviews, no App Store

## Next steps

- Weekly auto-scrape with GitHub Actions
- Fetch the fee pages live and retrieve the fee section (true RAG) instead of copied facts
- Real approval backend on the website, behind an owner passcode
- Tagging accuracy eval: hand-label 30 reviews and compare with the AI
- Show theme share alongside counts in the trend chart

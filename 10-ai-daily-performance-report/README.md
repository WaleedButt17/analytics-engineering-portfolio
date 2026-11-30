# AI Daily Performance Report (Claude + BigQuery + Slack)

**Stack:** BigQuery, GA4 BigQuery export, Google Ads Data Transfer, Stripe, Heap, SQL views, Claude (project, scheduled task, BigQuery and Slack connectors), Slack canvases

A US ecommerce brand with heavy Google Ads spend needed one consistent answer every day: did yesterday go well, why, and what should we do about it. GA4, Google Ads, Stripe and Heap each count orders differently and land at different times, so the same day looked different depending on where you checked.

I built an AI report that answers that every day, from one BigQuery reporting layer, with every claim tied to a source.

> Client name, product names, campaign names and all values are blurred in the screenshots. The prompt files are not shared because they describe the client's data in detail.

## How it works

Every day at 1:30pm ET a scheduled Claude task:

1. Reads yesterday from the BigQuery reporting layer: GA4 orders and checkout funnel, Google Ads spend by campaign and hour, Stripe payments, declines and refunds, and Heap checkout events.
2. Compares the day with the same weekday over the last 5 weeks. Special days (holidays) are left out and replaced with an earlier week, so a normal Saturday is never judged against Halloween.
3. Writes the full report to a Slack canvas and posts a summary of at most 8 lines to the review channel, with a link to the canvas.
4. If the previous day's report was provisional, adds a "Final numbers" section to it once GA4's daily table has landed, showing provisional vs final and which findings still hold.

The Claude project holds three files: the report instructions, BigQuery instructions and a data dictionary of every table and column it may use. Every change to them is versioned locally before it goes into the project.

## What the report contains

- **Header:** overall status and data confidence (Provisional or Final) with the reason
- **Business result:** orders, revenue, Stripe payments and amount, ad spend, cost per order against target, brand-named share and refunds, each with a status
- **8-week trend** with the known events in those weeks, so a change isn't blamed on the wrong cause
- **Data confidence** per source: what each one covers and when it landed
- **Largest drivers:** size of each change and its evidence, labelled Confirmed, Likely or Not found
- **Incidents:** an outage scan with a fixed rule (5+ users, 10+ minutes, no progress), cross-checked against Stripe
- **Actions:** owner team, deadline and a "Done when" test, carried forward until closed
- **Appendix A1 to A10:** orders, funnel, browser and device, campaigns, products, checkout steps, payments, site errors, Heap checkout details, dropship conversion
- **Definitions** of every measure

## Rules that keep it trustworthy

- Every number comes from a named table, and no cause is claimed beyond the evidence.
- GA4 intraday numbers are marked provisional and corrected in place when the daily table lands.
- GA4 orders are cross-checked against Stripe successful payments, so missing tracking shows up instead of looking like lost sales.
- Deliberate ad changes (seasonality adjustments, bid changes) are read from the bidding change log, so a planned spend cut isn't reported as a problem.

## What it caught (values removed)

- A holiday weekend spend drop traced to a deliberate seasonality adjustment, and most of the cut landing on non-brand campaigns.
- Mobile payments falling in line with mobile ad spend while desktop held steady.
- A best-selling product almost disappearing from view as seasonal products took over the site.
- Paid orders in Stripe with no GA4 purchase in the same minutes, which showed GA4 was missing purchase events.

## Screenshots

One daily run produces both: the short summary in the Slack channel, which links to the full report in a Slack canvas.

**Daily run: Slack summary and the full report it links to**

![Slack summary and full report](screenshots/01_summary_and_report.png)

**Full report, continued: trend and data confidence**

![Trend and data confidence](screenshots/02_trend_and_data_confidence.png)

**Full report, continued: drivers, incidents and actions**

![Drivers, incidents and actions](screenshots/03_drivers_incidents_actions.png)

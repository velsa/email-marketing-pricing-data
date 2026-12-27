# Email marketing pricing data

What 22 email marketing platforms charge, at list sizes from 500 to 150,000 contacts, plus their price history since 2023. Every price comes from the platform's own pricing page, or the price file that page loads.

**Snapshot: 2026-12-27**, updated monthly. Live prices, updated daily: [emailprices.com](https://emailprices.com).

## What does email marketing cost at 1,000 and 10,000 contacts?

The middle price at 1,000 contacts is **$19 a month**, across the 21 platforms with a monthly fee. This is the cheapest paid plan on each, in USD, billed monthly unless marked:

| Platform | 1,000 contacts | 10,000 contacts |
|---|---|---|
| [Brevo](https://emailprices.com/pricing/brevo) | $9 | $46 |
| [EmailOctopus](https://emailprices.com/pricing/emailoctopus) | $13.50 | $44.50 |
| [Sender](https://emailprices.com/pricing/sender) | $15 | $69 |
| [Moosend](https://emailprices.com/pricing/moosend) | $16 | $88 |
| [Systeme.io](https://emailprices.com/pricing/systeme) | $17 | $47 |
| [Ghost(Pro)](https://emailprices.com/pricing/ghost) | $18 | $105 |
| [SendPulse](https://emailprices.com/pricing/sendpulse) | $18 | $78 |
| [ActiveCampaign](https://emailprices.com/pricing/activecampaign) | $19 | $189 |
| [Benchmark Email](https://emailprices.com/pricing/benchmark) | $19 | $89 |
| [GetResponse](https://emailprices.com/pricing/getresponse) | $19 | $79 |
| [MailerLite](https://emailprices.com/pricing/mailerlite) | $19 | $89 |
| [Omnisend](https://emailprices.com/pricing/omnisend) | $20 | $132 |
| [AWeber](https://emailprices.com/pricing/aweber) | $25 | $100 |
| [Constant Contact](https://emailprices.com/pricing/constant-contact) | $25.50 (billed yearly) | $102 (billed yearly) |
| [Mailchimp](https://emailprices.com/pricing/mailchimp) | $26.50 | $110 |
| [HubSpot Marketing Hub](https://emailprices.com/pricing/hubspot) | $30 | no listed price |
| [Klaviyo](https://emailprices.com/pricing/klaviyo) | $30 | $150 |
| [Drip](https://emailprices.com/pricing/drip) | $39 | $154 |
| [Kit](https://emailprices.com/pricing/kit) | $39 | $139 |
| [Flodesk](https://emailprices.com/pricing/flodesk) | $46 | $46 |
| [beehiiv](https://emailprices.com/pricing/beehiiv) | $59 | $139 |

No monthly fee: Substack, which keeps a share of paid subscriptions instead. Free plans aren't counted in the table; their limits are in `platforms.csv`.

## Files

| File | Rows | What it holds |
|---|---|---|
| [`data/prices.csv`](data/prices.csv) | 997 | Every plan's price at every list size we read, billed monthly and yearly |
| [`data/platforms.csv`](data/platforms.csv) | 22 | What each platform bills by, free plan limits, official pricing page |
| [`data/price_changes.csv`](data/price_changes.csv) | 22 | Each lasting change to the cheapest price at 1,000 or 10,000 contacts since January 2023 |
| [`data/monthly_history.csv`](data/monthly_history.csv) | 939 | Cheapest price per month since January 2023, with the Internet Archive page it was read from |

`platform_id` links the files. An empty price means the platform doesn't publish one.

## How the prices are read

- **Current prices** come from each platform's official pricing page. `checked_on` is the day the price was read.
- **History** comes from one Internet Archive copy a month. Months that couldn't be read are left out, never estimated, so some platforms have gaps or no history.
- Prices are list prices, without taxes, add-ons or limited-time deals.
- `priced_at_contacts` is the size bracket the price belongs to: 1,200 contacts may be billed as 1,500.
- **HubSpot** bills seats and emails sent, so its prices assume four emails per contact a month.

More detail: [how we check prices](https://emailprices.com/method).

## Use it

- **API:** [emailprices.com/agents](https://emailprices.com/agents) has a free API and an MCP server, no key needed.
- **Charts and comparisons:** [price index](https://emailprices.com/price-index), [price changes](https://emailprices.com/price-changes), [cost report](https://emailprices.com/email-marketing-cost).

## License and citation

[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/): use it for anything, with credit and a link.

> Email Prices (emailprices.com), prices checked 2026-12-27

This dataset is made by the people who run emailprices.com. Some links on that site are affiliate links; they don't affect the prices. Platform names belong to their owners.

Found a wrong price? Open an issue with a link to the platform's page.

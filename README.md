# Copilot Credits Price Optimizer

A single-page calculator that compares the ways to buy Microsoft Copilot Credits over a 12-month term and flags the cheapest.

Open `index.html` in a browser. There's nothing to install or build. Click **? How to use this tool** at the top of the page for the same instructions in the app.

> [!WARNING]
> **P3 changes on January 1, 2027.** The P3 rows in this calculator use the tiered discounts, which only apply to plans bought before that date. See [Licensing changes from January 1, 2027](#licensing-changes-from-january-1-2027).

## Countries, languages and currencies

Pick a country at the top of the page. The page switches to that country's language and currency, and formats numbers the local way (for example, `1 200 000,00 €` in France).

- **31 countries:** the United States, Canada, Mexico, the United Kingdom and all 27 EU member states.
- **22 languages.** Countries with more than one official language get a Language list: Canada (English/French), Belgium (Dutch/French/German), Finland (Finnish/Swedish), Luxembourg (French/German) and Cyprus (Greek/English). Ireland and Malta use English.
- **Sharing:** the choice is saved in the browser and added to the address, for example `?country=CA&lang=fr`, so a link opens in the same language and currency.

### Exchange rates

- Prices are Microsoft's USD list prices. For other currencies, the page loads the day's USD rates from [ExchangeRate-API](https://www.exchangerate-api.com) (updated daily at about 00:00 UTC), with [fawazahmed0/currency-api](https://github.com/fawazahmed0/exchange-api) as a backup. If both fail, it shows USD.
- Converted amounts are **estimates**, and the USD amount appears under each one. Microsoft bills Azure (PAYG and P3) at a monthly exchange rate and capacity packs at local Microsoft 365 prices, so the customer's invoice will differ a little.
- The MACC shortfall and "amount off" promotion are entered in the selected currency and converted to USD for the math.

### Editing translations

Translations live in `index.html`, in the `<script id="i18n">` block: one `I18N.xx` object per language. A missing key falls back to English. The translations were machine-drafted; have a native speaker check licensing terms before showing the page to customers.

## How to use it

1. **Pick a country** (and language, if the country has more than one).
1. **Enter average monthly usage.** The Copilot Credits the customer uses in a typical month. Find it in the Power Platform admin center (Licensing → Copilot Studio) or the Azure cost report for the Copilot Studio meter.
1. **Set the months.** 12 for a full year, or fewer for part of the term (a 6-month pilot, say).
1. **Add P3 special pricing (optional).** Click **+ Add P3 special pricing**, pick the type and enter the value. See [P3 special pricing](#p3-special-pricing).
1. **Enter the MACC shortfall (optional).** If the customer expects to miss their Azure Consumption Commitment, enter the dollars they'd still owe. PAYG and P3 spend burns that down at no extra cost; capacity packs don't count. A **Net cost after MACC** column appears and **Best** is picked from it.
1. **Click Compute.** The cheapest option is tagged **Best**.

### Reading the results

| Column | Meaning |
|---|---|
| Credits used | What the customer consumes |
| Credits bought | What they pay for; a gap means credits expire unused |
| Term cost | Total spend for the months entered |
| Net cost after MACC | Shown only with a shortfall entered: term cost minus spend that burns down MACC money owed anyway |
| $/credit used | Real price per credit consumed, including waste, after MACC if entered (PAYG is $0.0100) |
| Notes | Packs per month, P3 tier chosen, any PAYG overflow |

Before quoting a customer, confirm current prices with Microsoft or your distributor. If usage swings a lot month to month, P3 may be worth more than the table shows. Confirm with Microsoft that the customer's MACC covers Copilot Credit spend.

## Options compared

| Option | How it's priced |
|---|---|
| Pay-as-you-go | $0.01 per credit |
| Capacity packs | $200 per month for 25,000 credits, rounded up to whole packs; unused credits expire monthly |
| Capacity packs + PAYG | The mix of whole packs and PAYG with the lowest cost, net of MACC if entered |
| P3 commit | Smallest Pre-Purchase Plan tier that covers the term's usage; one year, paid up front |
| P3 commit + PAYG | Every P3 tier tested with PAYG for any overflow; the cheapest is shown |

## P3 special pricing

Click **+ Add P3 special pricing** to apply a promotion to every P3 tier:

- **Percent off**: 10 = 10% off each tier's price.
- **Bonus credits**: extra credits at the same price. 100 = buy one, get one free.
- **Dollar amount off**: subtracted from each tier's price.

PAYG and capacity pack prices aren't affected.

## P3 tiers

These discounts apply to P3 plans bought **before January 1, 2027**. See the next section.

| Tier | Credits | Discount | $/credit | Price |
|---|---|---|---|---|
| 1 | 300,000 | 5% | 0.0095 | $2,850 |
| 2 | 1,500,000 | 6% | 0.0094 | $14,100 |
| 3 | 3,000,000 | 7% | 0.0093 | $27,900 |
| 4 | 15,000,000 | 8% | 0.0092 | $138,000 |
| 5 | 30,000,000 | 10% | 0.0090 | $270,000 |
| 6 | 75,000,000 | 12% | 0.0088 | $660,000 |
| 7 | 150,000,000 | 14% | 0.0086 | $1,290,000 |
| 8 | 225,000,000 | 17% | 0.0083 | $1,867,500 |
| 9 | 300,000,000 | 20% | 0.0080 | $2,400,000 |

## Licensing changes from January 1, 2027

Microsoft announced these P3 changes in December 2026:

- **New P3 purchases only through an Enterprise Agreement (EA).** MCA-E, CSP partners and direct online purchases are no longer offered.
- **No renewals.** Existing P3 plans can't be renewed through any channel, EA included.
- **No tiered discounts on new purchases.** The 5–20% discounts in the table above end.
- **Existing plans stay valid until they expire.** Any balance left at expiry is lost.
- **AI Flex Plan is the suggested alternative for eligible MCA-E customers.** It's one monetary commitment (one or three years, paid up front or monthly) that covers Copilot Credits plus Microsoft Foundry, GitHub AI and Security Copilot usage. Microsoft hasn't published Flex Plan pricing or discounts in the sources below.

**Flex Plans in CSP (not yet confirmed for Copilot Credits).** Partner Center documents Flex Plans for CSP partners: a 1- or 3-year spending commitment billed monthly, with optional promotional discounts. As of November 25, 2026, they're in the Partner Center sandbox (from September 1, 2026). In production, the only Flex Plan offer is free Copilot Credit usage for up to six months, with a qualifying purchase of 300 or more ME7 seats on or after November 17, 2026. Microsoft hasn't said whether a paid AI Flex Plan for Copilot Credits will be sold through CSP. Tracked in [issue #1](https://github.com/MichaelKMorrison/Copilot-Credits-Price-Optimizer/issues/1).

**What this means for the calculator:** the P3 rows are accurate only for plans bought before January 1, 2027. For a purchase after that date, P3 costs list price (the same as PAYG), so it no longer wins on price. Only the MACC drawdown benefit remains, and only for EA customers. The calculator doesn't model AI Flex Plan yet.

Earlier versions of Microsoft's documents (the November 2026 v4 guide, and Microsoft Learn as quoted by LicenseQ on November 24, 2026) still describe P3 as available through EA or CSP, with tiered discounts. The v5 guide and the Learn page updated December 2, 2026 carry the change.

## Sources

Checked December 14, 2026. Pricing and licensing terms change; verify before quoting a customer.

### Microsoft

- [Copilot Credit pre-purchase plan (Microsoft Learn)](https://learn.microsoft.com/en-us/azure/cost-management-billing/reservations/copilot-credit-p3). The "Important" notice on the January 1, 2027 changes. Last updated December 2, 2026.
- [Copilot Credits Guide (Microsoft Licensing)](https://www.microsoft.com/licensing/guidance/CopilotCreditsGuide). P3 tier table and AI Flex Plan details.
- [Copilot Credits (Microsoft Licensing)](https://www.microsoft.com/licensing/guidance/Copilot-Credits)
- [Microsoft Copilot Studio (Microsoft Licensing)](https://www.microsoft.com/licensing/guidance/Microsoft-Copilot-Studio)
- [What is a Flex Plan? (Microsoft Learn)](https://learn.microsoft.com/en-us/azure/cost-management-billing/benefits/flex-plan/flex-plan-overview)
- [Flex spend plans (Microsoft Learn, Partner Center)](https://learn.microsoft.com/en-us/partner-center/pricing/flex-spend-plans). Flex Plans for CSP partners: terms, discount types, and sandbox versus production availability. Last updated November 25, 2026.
- [Copilot Credits overview (Microsoft Learn)](https://learn.microsoft.com/microsoft-copilot-studio/copilot-credits-overview). PAYG and capacity pack prices.
- [Introducing Copilot Credit Pre-Purchase Plan (Microsoft Copilot Blog)](https://www.microsoft.com/en-us/microsoft-copilot/blog/copilot-studio/scale-your-agent-rollout-with-confidence-introducing-copilot-credit-pre-purchase-plan/). P3 launch announcement, October 27, 2025.
- [Unlock savings with Copilot Credit Pre-Purchase Plan (Tech Community FinOps Blog)](https://techcommunity.microsoft.com/blog/finopsblog/unlock-savings-with-copilot-credit-pre-purchase-plan/4464511)

### Third party

- [Copilot Credits Guide, November 2026 v5 (PDF, hosted by Licensing School)](https://www.licensingschool.co.uk/wp-content/uploads/2026/11/Copilot-Credits-Guide-November-2026-v5.pdf). Footnote under the P3 tier table: the tiered discounts no longer apply from January 1, 2027.
- [Copilot Credits Guide, November 2026 v4 (PDF, hosted by Licensing School)](https://www.licensingschool.co.uk/wp-content/uploads/2026/11/Copilot-Credits-Guide-November-2026-v4.pdf). Earlier version, before the change.
- [Microsoft Ignite 2026 licensing (LicenseQ)](https://licenseq.com/microsoft-ignite-2026-licensing/). Quotes the older EA-or-CSP wording from Microsoft Learn as it read on November 24, 2026.
- [Copilot licensing changes in 2027 (Solv Systems)](https://solv-systems.com/resources/copilot-licensing-changes-2027). Consultancy summary, December 6, 2026: the end of tiered discounts, AI Flex Plan through MCA-E, and CSP changes to Microsoft 365 Copilot (end of sale for the add-on offers, and usage-based billing from January to March 2027). Check its claims against Microsoft's own pages.

### Exchange rates

- [ExchangeRate-API](https://www.exchangerate-api.com), with [fawazahmed0/currency-api](https://github.com/fawazahmed0/exchange-api) as a backup.

## Limits

- Uses one average monthly figure; it doesn't model seasonal usage.
- Doesn't model stacking multiple P3 plans, or combining P3 with capacity packs.
- Treats the MACC shortfall as one figure for the term; it doesn't model other Azure spend changing during the year.
- Uses pre-2027 P3 tiered discounts and doesn't model AI Flex Plan. See [Licensing changes from January 1, 2027](#licensing-changes-from-january-1-2027).

## Last compiled date

The "Last compiled" line at the bottom of the page is filled in by a GitHub Action (`.github/workflows/stamp-build-date.yml`). On every push to `main`, it writes today's date (Pacific time) into `index.html` and commits it back. The page shows the date in the visitor's language. Run `git pull` before your next push to pick up that commit.

## License

GPL-3.0

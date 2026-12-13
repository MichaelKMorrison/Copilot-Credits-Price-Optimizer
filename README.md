# Copilot Credits Price Optimizer

A single-page calculator that compares the ways to buy Microsoft Copilot Credits over a 12-month term and flags the cheapest.

Open `index.html` in a browser. There's nothing to install or build. Click **? How to use this tool** at the top of the page for the same instructions in the app.

## How to use it

1. **Enter average monthly usage.** The Copilot Credits the customer uses in a typical month. Find it in the Power Platform admin center (Licensing → Copilot Studio) or the Azure cost report for the Copilot Studio meter.
2. **Set the months.** 12 for a full year, or fewer for part of the term (a 6-month pilot, say).
3. **Add P3 special pricing (optional).** Click **+ Add P3 special pricing**, pick the type and enter the value. See [P3 special pricing](#p3-special-pricing).
4. **Enter the MACC shortfall (optional).** If the customer expects to miss their Azure Consumption Commitment, enter the dollars they'd still owe. PAYG and P3 spend burns that down at no extra cost; capacity packs don't count. A **Net cost after MACC** column appears and **Best** is picked from it.
5. **Click Compute.** The cheapest option is tagged **Best**.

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

## Pricing sources

Checked December 2026. Verify before quoting a customer.

- [Copilot Credits overview (Microsoft Learn)](https://learn.microsoft.com/microsoft-copilot-studio/copilot-credits-overview)
- [Copilot Credits licensing guide (Microsoft)](https://www.microsoft.com/licensing/guidance/Copilot-Credits)

## Limits

- Uses one average monthly figure; it doesn't model seasonal usage.
- Doesn't model stacking multiple P3 plans, or combining P3 with capacity packs.
- Treats the MACC shortfall as one figure for the term; it doesn't model other Azure spend changing during the year.

## Last compiled date

The "Last compiled" line at the bottom of the page is filled in by a GitHub Action (`.github/workflows/stamp-build-date.yml`). On every push to `main`, it writes today's date (Pacific time) into `index.html` and commits it back. Run `git pull` before your next push to pick up that commit.

## License

GPL-3.0

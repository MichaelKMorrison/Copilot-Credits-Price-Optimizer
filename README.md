# Copilot Credits Price Optimizer

A single-page calculator that compares the ways to buy Microsoft Copilot Credits over a 12-month term and flags the cheapest.

Open `index.html` in a browser. There's nothing to install or build.

## Options compared

| Option | How it's priced |
|---|---|
| Pay-as-you-go | $0.01 per credit |
| Capacity packs | $200 per month for 25,000 credits, rounded up to whole packs; unused credits expire monthly |
| Capacity packs + PAYG | Whole packs, then PAYG or one more pack for the remainder, whichever costs less |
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
- Ignores MACC drawdown, which can make P3 worth more to a customer than the price alone shows.

## License

GPL-3.0

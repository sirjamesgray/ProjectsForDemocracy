[All projects](../../README.md)

# UBI Simulator

Move the sliders on public spending and taxes, and see how much money each person would get.

## Original idea (2017)

A tool to visualize how we could redistribute current expenditures (military spending, etc.) to provide a universal basic income for all citizens.

Data points:

- (p) number of citizens
- (c) existing spending ($ / time unit)
- % of existing spending (c) to redirect to each citizen (p)

![Sliders for the defense budget and estate tax, and a tax curve you can drag](sliders.png)

![Taxing corporate profits to pay for UBI or social programs](redistribute-corporate-profits.png)

## Notes from the old project board

- Compare the income with the cost of living in your own town, to answer "how could my life change?"
- Account for programs a UBI might replace, such as food stamps, since some people could lose out.
- It could connect to [Cost vs. Price](../cost-vs-price/README.md), to bring down the cost of basics.
- A commenter pointed to Austin Budget Party, a web app for exploring a city budget. The site no longer loads.
- A board game version was suggested too, along with a "statistically accurate" Monopoly where players start with unequal wealth.

## On WeWrite

- [UBI](https://www.getwewrite.app/bIk3Soz10lDBzFzJT8Vg)
- [If robots do all the work](https://www.getwewrite.app/YhSIOKZUs9UhsI6Wd3GS)
- [Post-scarcity](https://www.getwewrite.app/TYcwv2tBSFOFKEBN7TnD)

> Everything from here down is a first draft added in December 2026, to be corrected and argued with.

## How it could work

> yearly amount per person = money redirected ÷ number of people

For scale: $100 billion a year shared by about 340 million people is about $294 a year each, or about $5.65 a week. The first thing this tool teaches may be how big the numbers have to be.

## Smallest first version

One page, no accounts:

1. A few sliders: defense budget, estate tax, corporate profit tax.
2. The weekly amount per person, updating as you drag.
3. A county picker comparing that amount with the local cost of living.
4. A link that shares your settings.
5. Every number links to its source and year.

## Data to start from

- [Treasury Fiscal Data](https://fiscaldata.treasury.gov/): federal spending and revenue
- [Census population estimates](https://www.census.gov/data/tables/time-series/demo/popest/2020s-national-total.html)
- [MIT Living Wage Calculator](https://livingwage.mit.edu/): cost of living by county (check its terms before copying data)
- [Alaska Permanent Fund Dividend](https://pfd.alaska.gov/): a real yearly payment to eligible residents

## Similar work

- [PolicyEngine](https://www.policyengine.org/us): open source simulator for tax and benefit changes. More detailed and more technical. This one should be simpler, or build on it.

## Risks and open questions

- Raising a tax changes behavior, so a simple slider overstates what it brings in. Say so on the page.
- Citizens, residents or adults only? Each gives a different number.
- Does the income replace existing programs or add to them? Show who would lose out.

## Draft viability

| Effort | Impact | Biggest blocker |
|---|---|---|
| Small | Medium, easy to share | Being honest about what a simple model leaves out |

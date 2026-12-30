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
- [Free Energy](https://www.getwewrite.app/FyK3uWB8p78dA11mcHT4): a basic income could free up people's own energy
- [Andrew Yang was Right](https://www.getwewrite.app/AJQTEotvGrD7PZQUIhJC): on automation
- [Technological unemployment](https://www.getwewrite.app/YV6V94PztEAlUNOqH6gu)
- [Technological deflation](https://www.getwewrite.app/qfELPVKQNClHhvuxmUq9): falling prices as the other half of a higher income
- [Cost of living](https://www.getwewrite.app/i7fcgsOO4nSaVS5po7VY)
- [Robot ownership](https://www.getwewrite.app/mPkfL1fofbT0ysXAi60C)
- [Help others to help others](https://www.getwewrite.app/XkekgiZi1W2pD7M38bct)
- [Administration of things](https://www.getwewrite.app/r2qXDlmRFUkNGuMxcDzk)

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

## New ideas

- **Run it backward too.** Start with the income you want and ask what would pay for it. $1,000 a month for 340 million people is about $4.1 trillion a year. Seeing that number, then trying to reach it, is the real lesson.
- **Show both sides of the household.** Many people would receive money and also pay more tax. Show the amount left over, so nobody can say the tool hid it.
- **Income has two levers.** Sending people more money is one. Making basics cheaper is the other. A second slider for rent and food links this to [Cost vs. Price](../cost-vs-price/README.md).
- **Ask what they would do with it.** After the number, one question: "What would you do with this?" The answers may be more moving than the math.

## Who to start with

People who already argue about this online, and teachers who need a lesson on public budgets.

## How it could spread

- **The thing people share:** "My plan pays everyone $X a week. Beat it." The link opens with those exact settings.
- **The argument:** offer a few starting plans from different political directions. People share a tool that lets them prove a friend wrong.
- **Proof that scale can travel:** in 2020, [a page that drew Jeff Bezos' wealth at one pixel per $1,000](https://kottke.org/20/05/0036693-a-visualization-of-wealth) spread widely with one simple idea.
- **On the street:** hand people a tablet, let them drag the sliders, film the reaction with permission.
- **The moment:** US tax day in April.
- **Offline:** the board game suggested on the old board, where players start with unequal wealth. It needs its own name and design, since Monopoly is a trademark.

## How it could pay for itself

- **It is cheap to run.** One page with no accounts costs very little, so it needs the least money of all eleven.
- **Free forever:** the simulator, shared links, embeds and formulas.
- **Paid:** custom versions for nonprofits and newsrooms, classroom workshops, and the printed board game.
- **Who has done something close:** [PolicyEngine](https://www.policyengine.org/us/donate) is a nonprofit that builds free, open tools and takes donations to pay for them.
- **First test:** offer one paid classroom workshop after the page has been public for a month.

## Lines it should not cross

- No campaign, party or sponsor can choose the starting numbers.
- Every formula is public, and every known weakness is listed on the page.
- What people type about their own income stays on their device.

## Next three steps

1. Build the one-page version with three sliders and a share link.
2. Ask someone who supports a basic income and someone who opposes it to find the unfair parts.
3. Launch with the "Beat it" challenge.

Shared rules and examples for all projects: [How these projects could pay for themselves](../../FUNDING.md)

## Draft viability

| Effort | Impact | Biggest blocker |
|---|---|---|
| Small | Medium, easy to share | Being honest about what a simple model leaves out |

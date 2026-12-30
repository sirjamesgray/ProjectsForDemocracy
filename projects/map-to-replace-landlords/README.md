[All projects](../../README.md)

# Map to Replace Landlords

See what your building would cost to live in if the tenants ran it, and find the neighbors who want to try.

## Original idea (2017)

Landlords are a cost inefficiency. Profiteering and rent-seeking are not cool. Buildings can be democratically managed by their tenants (to form [housing cooperatives](https://en.wikipedia.org/wiki/Housing_cooperative)).

The concept has three parts:

- a "Zillow" interface to visualize rent prices
- a [B.I.M.](https://en.wikipedia.org/wiki/Building_information_modeling) (building information modeling) simulator to estimate potential savings under a housing cooperative model
- a "Nextdoor" social media aspect to help tenants organize together and make collective demands

![Building software for tenant-controlled co-ops, with a monthly cost per tenant](tenant-co-op-building-software.png)

The $32.73 in the sketch is a made-up example.

## Notes from the old project board

- Called "Map to Abolish Landlords" there.
- Show the share of rent that could be cut if profit were removed and tenants managed the building.
- A commenter shared [this article](https://www.investors.com/etfs-and-funds/personal-finance/surprise-paying-a-mortgage-is-cheaper-than-renting-in-42-states/) comparing mortgage payments with rent by state. It is old, and rates and prices have changed since.

## On WeWrite

- [Economic Rent](https://www.getwewrite.app/mjMRlvANsiu61kVMcG4X)
- [Map view](https://www.getwewrite.app/N7Pg3iJ0OQhkpw16MTZW)

This project has no WeWrite page of its own yet.

> Everything from here down is a first draft added in December 2026, to be corrected and argued with.

## How it could work

Monthly cost per home under a co-op:

> (loan payment + property tax + insurance + repairs + utilities + management + savings for big repairs) ÷ number of homes

The gap between that and today's rent is the most tenants could save.

## Smallest first version

A calculator for one building. Tenants enter the rent, the number of homes and what they know about costs. It gives a low, middle and high estimate and names the numbers worth finding out. No map and no accounts yet.

## Data to start from

- [HUD Fair Market Rents](https://www.huduser.gov/portal/datasets/fmr.html): typical rents by area
- [American Community Survey](https://www.census.gov/programs-surveys/acs): rent, income and housing costs
- County assessor records: owner, value and tax for each property

## Similar work

- [Who Owns What](https://whoownswhat.justfix.org/): shows New York City tenants what else their landlord owns

## Risks and open questions

- A co-op still has to buy the building. The loan can be larger than the landlord's profit, so some buildings will show no saving. The tool must say so.
- Tenants who organize can face retaliation. Groups should be private by default.
- Rules for tenant purchase and co-ops differ by city and state.

## Draft viability

| Effort | Impact | Biggest blocker |
|---|---|---|
| Small for the calculator, large for the full map | High | Honest cost numbers for each building |

# Projects for Democracy

Projects for a more democratic society: participatory democracy, full transparency and shared abundance.

The list began on December 29, 2017. Each project now has its own folder with the original idea, sketches, related writing and a small first version to build.

**Read and discuss on WeWrite:** [Projects for Democracy](https://www.getwewrite.app/UkplG6JKQfDbVOGqyNOT)

## Projects

| Project | What it does | Smallest first version | Effort for that version | Impact if it works |
|---|---|---|---|---|
| [Diagram of Power](projects/diagram-of-power/README.md) | Map who holds power and how they connect | One city council | Medium | High |
| [Demands Progress Tracker](projects/demands-tracker/README.md) | Follow a demand from idea to law | One demand in one city | Small | High |
| [Automate All Jobs](projects/automate-all-jobs/README.md) | Map every task so machines can take it over | One job, mapped by someone who used to do it | Small | High |
| [Cost vs. Price Analysis](projects/cost-vs-price/README.md) | Show where the money in a price goes | Ten everyday products | Small | Medium to high |
| [Democratically Planned Economy](projects/democratically-planned-economy/README.md) | A modern Project Cybersyn | One food co-op or pantry | Medium | Very high |
| [Map to Replace Landlords](projects/map-to-replace-landlords/README.md) | See what a building costs if tenants run it | A calculator for one building | Small | High |
| [Source Code Availability Diagram](projects/source-code-availability/README.md) | Map which software is open | A table of 50 apps (may be out of date) | Medium | Low to medium |
| [UBI Simulator](projects/ubi-simulator/README.md) | Redirect spending and see the income per person | One page with sliders | Small | Medium |
| [General Purpose Map-Based Wiki](projects/map-based-wiki/README.md) | A map anyone can add knowledge to | One neighborhood, one layer | Medium | Medium to high |
| [Prison Oversight](projects/prison-oversight/README.md) | Show who runs prisons and who profits | One county jail | Medium | High |
| [Rebuild from Wireframes](projects/rebuild-from-wireframes/README.md) | Rebuild closed apps in the open | One simple tool | Small | Medium |

Effort and impact are first guesses from December 2026, meant to start the discussion about what to build first.

**New:** each project now has ideas for who to start with, how it could spread and how it could pay for itself. The shared rules, real examples and a suggested order are in [How these projects could spread and pay for themselves](FUNDING.md).

## How they fit together

```mermaid
flowchart LR
  jobs[Automate All Jobs] --> plan[Democratically Planned Economy]
  cost[Cost vs. Price] --> plan
  map[Map-Based Wiki] --> plan
  cost --> ubi[UBI Simulator]
  jobs --> ubi
  power[Diagram of Power] --> demands[Demands Tracker]
  demands --> plan
  power --> prison[Prison Oversight]
  map --> homes[Map to Replace Landlords]
  source[Source Code Availability] --> rebuild[Rebuild from Wireframes]
```

## How to choose what to build

1. List what the project needs.
2. Estimate the effort for the smallest useful version.
3. Weigh how achievable it is against how much it would change.
4. Find one person or group who would use it now.
5. Name who could pay for part of it without changing what it says.

## Contributing

- Open an issue or a pull request to add ideas, sources or corrections.
- Take any of these ideas and build your own version. Please link back here so it can be shared.
- Or write about one on [WeWrite](https://www.getwewrite.app/) and link to its page.

## Related

- [JumpStart HackPack](https://github.com/jcklpe/Jumpstart-HackPack): another person's project to help civic groups get started at hackathons
- [Open Source Ideas](https://www.getwewrite.app/vGKTd8WVRoG7ajYD5l9B) on WeWrite

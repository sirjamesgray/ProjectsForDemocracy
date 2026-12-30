[All projects](../../README.md)

# Diagram of Power

A collaborative map of who holds power, how they are connected, and where people can organize to win some of it back.

## Original idea (2017)

A collaborative diagram to identify power structures. An investigative journalism tool.

![Power from the top down compared with groups linked to each other](power.png)

![Existing power structures compared with democracy](existing-power-vs-democracy.png)

![A seating chart of a parliament, with a profile and past votes for each member](parliament-view.png)

![What presses down on you, and how to fight back](bad-stuff-fight-back.png)

## Notes from the old project board

- Map state power, private capital and the institutions of people's power, so we can move toward democratic power over all parts of society.
- Think of it as an improved [LittleSis](https://littlesis.org/), possibly importing its data.
- Take in existing studies, and allow continued investigation of undocumented power structures.
- Published maps of corporate structures could be a place to start. The harder problem is power that is hidden from public view.
- Uses: labor union organizing, tenant union organizing, community organizing, and tracking local, state and federal corruption.
- A second card, "Map of the Ruling Class", was the same idea and is merged here.
- [2017 thread](https://x.com/sirjamesgray/status/941916617512022016)

## On WeWrite

- [Diagram of Power](https://www.getwewrite.app/8EGnUGV3Lu8gD3M1SFfz): notes that power mapping could happen on WeWrite itself, through writing and the graph view
- [BribeMap](https://www.getwewrite.app/tFAeZsI29fD0UTzLb1ET)
- [Open source investigations](https://www.getwewrite.app/rfIqUcXzrqaTBvzqCggX)
- [Citizen journalism](https://www.getwewrite.app/HBpLnX7bbzRq6CdX06Oj)
- [Graph view](https://www.getwewrite.app/0DO8ljYSnIG8viIgXHNo)
- [Bounty Hunter Journalism](https://www.getwewrite.app/zLyJmpGC49rWxuMUwL6U): readers fund the person who digs up the answer
- [Investigative journalism](https://www.getwewrite.app/ukEjxWfuTO7ohGomrlWL): names forensic accounting, and the need for libel advice
- [WeWrite for Investigative Writers](https://www.getwewrite.app/eaPkTHQKDV58tKgFblsu): timelines, source logs and written breakdowns others can check
- [Connect all observations](https://www.getwewrite.app/9yDmcdJSNQwidjGiGltC)
- [Information asymmetry](https://www.getwewrite.app/z5EujkeylOSUY58scSR1): one side of a deal knows more than the other
- [Org chart](https://www.getwewrite.app/wuGohvY5SDFr1jydRnz6): makes the chain of command clear
- [Degrees of separation](https://www.getwewrite.app/olaCJOdYXEtvKr6I2Ejw)
- [Seek primary sources](https://www.getwewrite.app/OFPTytiLzjwiUXywPM3I)
- [Back up your claims](https://www.getwewrite.app/vC8fkV6hWXUVUpXoQyEn)

> Everything from here down is a first draft added in December 2026, to be corrected and argued with.

## How it could work

- **Things:** people, companies, agencies, committees, unions, tenant groups.
- **Links between them:** owns, funds, employs, regulates, appointed, voted for, lobbied.
- **Every link has a source, a date and a confidence level.** No source, no link.
- **Three views:** a network graph, a seating chart for legislatures, and a page for each person or organization.

## Smallest first version

One city council. Show each member, their recent votes, their top donors and the next election. Make every line clickable through to its source.

## Data to start from

- [LittleSis bulk data](https://littlesis.org/bulk_data) (Creative Commons Attribution-ShareAlike, so credit it and share alike)
- [Congress.gov API](https://api.congress.gov/): members, bills, votes
- [OpenFEC API](https://api.open.fec.gov/developers/): federal campaign money
- [Lobbying disclosures](https://lda.gov/api/)
- [USAspending API](https://api.usaspending.gov/): federal contracts and grants
- City council votes and donations usually have to be collected city by city.

## Risks and open questions

- Getting a claim about a real person wrong can hurt them and is a legal risk. It needs sourcing rules, corrections and a right of reply.
- Private people should stay out. Where is the line between a powerful person and a private one?
- Should this be its own app, or a structured layer on top of WeWrite pages?

## New ideas

- **Start from a decision.** "Who can say yes to this?" is more useful than a web of every connection. Draw the chain for one real decision, such as a contract or a zoning change.
- **Show the shortest path.** Pick any two names and see the shortest chain of sourced links between them. This turns a tangled graph into one sentence.
- **Level the field.** People who lobby for a living already keep maps like this. The point is to give everyone else the same view.
- **Show what is missing.** A gap marked "nobody has found this yet" invites help. Hiding gaps makes the map look finished when it isn't.

## Who to start with

A local reporter or a tenant group preparing for one council vote.

## How it could spread

- **The thing people share:** a path card. Two names, the links between them, a source under each link.
- **The moment:** publish "Who decides?" a week before a contested vote, while people are already looking.
- **Built-in reach:** newsrooms can embed a live chart in a story, and every embed links back.
- **A launch stunt:** print the chart for one vote as a poster with a QR code, and hand it out at the meeting.
- **A reason to help:** small bounties for missing links, paid only when the source checks out.

## How it could pay for itself

- **Free forever:** every public map, source and export.
- **Paid:** private workspaces for newsrooms and watchdog groups before they publish, training, and commissioned maps whose findings are published in full.
- **Who has done something close:** [MuckRock](https://www.muckrock.com/financial/) says its running costs are mainly paid by user payments and subscriptions, with grants on top.
- **First test:** ask three local newsrooms whether they would pay for one private investigation workspace.

## Lines it should not cross

- Nobody can pay to be added, removed or softened. Corrections are always free.
- No money from anyone on the map, including parties and candidates.
- No home addresses, families or private people.

## Next three steps

1. Pick one upcoming decision in one city.
2. Draw its chain by hand, with a source on every link.
3. Show it to one reporter and one organizer before building any software.

Shared rules and examples for all projects: [How these projects could pay for themselves](../../FUNDING.md)

## Draft viability

| Effort | Impact | Biggest blocker |
|---|---|---|
| Medium for one city, large for a country | High | Sourcing and corrections |

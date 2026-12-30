[All projects](../../README.md)

# Demands Progress Tracker

Project management for mass movements: follow a demand from idea to law, and see exactly what is blocking it.

## Original idea (2017)

To track the progress of popular demands. A pipeline from ideas to legislation. Visualize milestones, obstacles, possible pathways, alternatives, etc.

Gantt chart interface, horizontal timeline interface with branching and color coding.

![Demands as branching timelines with milestones, obstacles and goals](demands.png)

![Categories, blockers, a roadmap and dependencies between demands](roadmap-and-dependencies.png)

## Notes from the old project board

- "Protests don't work. Voting barely works. We must focus on maintaining our demands and not losing sight of our goals, while exploring different paths to success."
- Sort demands into categories. Record milestones and blockers, such as key individuals and missing endorsements.
- Track the same demand across local, state and national government. Example from a comment: where a state passes a voter ID law, a city can offer free IDs while people keep fighting the state law.
- [2017 thread](https://x.com/sirjamesgray/status/943332344638922752)

## On WeWrite

- [Digital Town Hall](https://www.getwewrite.app/FXOvzbA0aMTvHvF5htQ2): where the arguments for and against a demand could live
- [E-democracy](https://www.getwewrite.app/RdctGu4TIYSaOlIxeXEC)
- [Assembly](https://www.getwewrite.app/Pxh05OIPSDUbmUf2bouM)
- [Policy ideas](https://www.getwewrite.app/kpa4Nzl2XPNf264kGuZS)

> Everything from here down is a first draft added in December 2026, to be corrected and argued with.

## How it could work

- **A demand** has a plain statement, a category and a level of government.
- **Paths** are the different ways to win it: a bill, a ballot measure, a lawsuit, a contract, a city rule.
- **Milestones** sit along each path, with a date and a source when reached.
- **Blockers** name what is in the way and what would move it.
- Colors follow the sketch: green for the goal, blue for the current step, red for an obstacle, white for a milestone.

## Smallest first version

One demand, one city, one page. Draw the timeline by hand from a simple data file, with a source on every milestone. If an organizing group finds it useful, add editing.

## Data to start from

- [Congress.gov API](https://api.congress.gov/): federal bill status
- [Open States API](https://docs.openstates.org/api-v3/): state bills and votes
- City agendas and minutes, collected by hand at first

## Similar work

- [Decidim](https://decidim.org/): open source software for participatory democracy, used for proposals and assemblies

## Risks and open questions

- Who decides the wording of a demand, and who can mark a milestone as done?
- A tracker that goes out of date is worse than none. Each demand needs a named keeper.
- Publishing strategy also shows it to opponents. Some notes may need to stay private to a group.

## Draft viability

| Effort | Impact | Biggest blocker |
|---|---|---|
| Small for one demand, medium with public editing | High | Finding a group that will keep it current |

[All projects](../../README.md)

# Automate All Jobs

Map the tasks inside every job, then work out together how to hand them to machines, without throwing people into poverty.

## Original idea (2017)

In order to abolish wage slavery and to reach a better stage of human society, we should automate our jobs. This tool will be used to map out all tasks and processes involved with each job, so we can reduce human labor.

Solutions to mass unemployment will be considered only after sufficient unemployment is reached. Proposed solutions include a universal income (UBI) and democratic command of the economy, abolition of profit, and a moneyless post-scarcity society.

Solutions can be facilitated with the [Demands Progress Tracker](../demands-tracker/README.md).

![One step of human labor replaced in a process](automation.png)

![Diagram each process, then automate each step](diagram-each-process.png)

## Notes from the old project board

- Workers understand their own daily tasks best, so workers should draw the diagrams.
- Why do it: it is inevitable, because a machine is cheaper than a person. And reaching a higher stage of society means separating "employment" from "survival".
- Who will own the robots? Under current ownership, workers would be thrown into poverty. To prevent that, workers must organize to take command of industry and share the wealth.
- Import lists of jobs from other sites, add a "how to automate this job" field, and give every step in a diagram its own discussion.
- Start with a case study of a single industry.
- [2018 thread](https://x.com/sirjamesgray/status/971919608335732736)

The ownership argument, redrawn from the board:

```mermaid
flowchart TD
  subgraph B[Where the bosses are in charge]
    B1[New technology] --> B2[Work gets easier] --> B3[More workers compete for each job] --> B4[Lower wages, poverty]
    B1 --> B5[Full automation] --> B6[Unemployment] --> B7[No wages, poverty]
  end
  subgraph W[Where the workers are in charge]
    W1[New technology] --> W2[Work gets easier] --> W3[Shorter hours]
    W1 --> W4[Full automation] --> W5[Full-time paid vacation]
  end
```

## On WeWrite

- [Automate all jobs](https://www.getwewrite.app/hwg8pmRcyjivBTxVtLIe): argues that jobs won't be fully automated until workers gain from automating them
- [Automate Your Previous Job](https://www.getwewrite.app/UYM0d9v7e7tZqaLyMLNt)
- [Automate your boss out of their job](https://www.getwewrite.app/Xl1ZRXjYsCi1kAxH1WRG)
- [Automate other people's jobs](https://www.getwewrite.app/hPvrSKSqUNjt4PqtJjAs)
- [If robots do all the work](https://www.getwewrite.app/YhSIOKZUs9UhsI6Wd3GS)
- [Automation](https://www.getwewrite.app/kOvD5MpVcVaMTF1nbWun)
- [Annotated time-lapse video of work](https://www.getwewrite.app/uBVWrAIZAM5Hl6gbJHi0): one way to capture how a task is really done
- [Diagram of the whole economy](https://www.getwewrite.app/OLGCezJXhm7X1dnMMJ6z)

> Everything from here down is a first draft added in December 2026, to be corrected and argued with.

## How it could work

- **A job** is a set of tasks. **A task** has inputs, steps, outputs, tools and time spent.
- Each step is marked red (done by a person), yellow (partly automated) or green (automated).
- Each step has a discussion and a list of tools that already do it.
- A job page shows how much is still human, and who gains if that changes.

## Smallest first version

One job, mapped by someone who used to do it. Asking people about a *previous* job avoids putting their income at risk. Publish the diagram and see whether others in that job correct it.

## Data to start from

- [O*NET database](https://www.onetcenter.org/database.html): task lists for hundreds of US occupations
- [Occupational employment and wages](https://www.bls.gov/oes/) from the Bureau of Labor Statistics

## Risks and open questions

- An employer could use a worker's own diagram to replace them. What does the worker get, and who controls the diagram?
- Workplace processes may be confidential. Contributors need clear guidance on what not to share.
- The 2017 text waits for mass unemployment before considering solutions. Is that still right?

## Draft viability

| Effort | Impact | Biggest blocker |
|---|---|---|
| Small for one job, large for all of them | High | Giving workers a reason to take part |

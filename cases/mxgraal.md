# mxGraal: an AI workbench for finance consultants

*Built at Murex, 2026. Internal tool: this page explains what it does and how, without code, screens or client data.*

## The work it changes

The finance team supports a capital-markets platform. A typical question from a client looks simple: "this trade has no accounting entries after end of day, why?". Answering it is not. The consultant reads the case and its attachments, searches earlier cases and known defects, finds the code change behind the behaviour, checks the data on a test environment, and writes the answer up. Each step is a different tool, and most of the product knowledge needed to connect them lives in people's heads.

mxGraal puts that whole loop in one conversation. I started it as a proof of concept inside the team and lead the initiative. The team now uses it for its daily work.

<img src="../assets/mxgraal-before-after.svg" alt="Before: a consultant works across six separate tools. With mxGraal: one conversation reaches all of them and returns a grounded answer." width="100%">

## What the team uses it for

<img src="../assets/mxgraal-use-cases.svg" alt="Six uses: analyse a case, trace code and versions, analyse data, test a new feature, document, debug an environment." width="100%">

## One investigation, step by step

<img src="../assets/mxgraal-investigation.svg" alt="The question, then four checks: the support case, what the team already knows, the code, the data. Then a grounded answer with evidence and the next action." width="100%">

## Examples from real use

- **Did the batch run?** Asked whether a batch ran on an environment, it locates the environment, checks that the services are healthy, queries the database read-only and reports each session with its status.
- **Does the new feature meet its acceptance criteria?** This is how we test features of the P&L Attribution module. Given a story and a deployment, it reads the criteria, inspects the code change, calls the live API and reports which criteria pass and which one fails, down to the line of code responsible.
- **Is this difference expected?** It reads the result files of a regression pack and separates the differences explained by a known fix from the ones caused by something else.
- **Why is the web client down?** It found the root cause in the startup logs in about five minutes, without restarting or changing anything.

## Why the team adopted it

- **It knows the domain.** The team's own know-how is packaged as skills, one per finance domain: accruals, accounting, hedge accounting, P&L validation, P&L attribution, market risk and others. Anyone on the team can add one.
- **It works in the tools they already use.** Cases, tickets, source code, test environments, databases and documentation are all reachable from the same conversation.
- **It can be trusted with real access.** It works with each person's own rights, reads by default, and shows an exact preview before any write. Every reference it cites is checked against the source it came from.

## How it is built

```mermaid
flowchart TB
    subgraph S[Two ways in]
        IDE["<b>In the IDE</b><br/>a coding assistant guided by<br/>the repository's instructions"]
        GW["<b>In the browser</b><br/>a chat with a supervisor that routes<br/>each request to a specialist"]
    end
    F["<b>Shared foundation</b><br/>domain skills and connector scripts"]
    K["Domain knowledge<br/>skills, solved cases, known defects"]
    C["Corporate systems<br/>cases, tickets, code, documentation"]
    E["Platform environments<br/>services, logs, read-only databases"]
    IDE --> F
    GW --> F
    F --> K
    F --> C
    F --> E
```

The browser side runs on LangGraph with a Chainlit interface. Specialists cover investigating, verifying, comparing, documenting, planning and answering. Both entry points share the same skills and scripts, so an improvement lands in both.

## What is next

Reaching the right answer more often, in fewer steps: decision trees encoded in the agent, ranked search over prior cases, and targeted retrieval over validated solutions.

A live walk-through is available in interview.

# mxGraal: an AI workbench for finance consultants

*Built at Murex, 2026. Internal tool: this page describes what it does, not the code or any client data.*

## What it is

mxGraal is a workbench for the finance consultants who support a capital-markets platform. It started as a citizen-developer proof of concept inside the finance team, and it speeds up the routine work of a consultant: analysing a case, reading code, checking data and running tests.

Three ideas hold it together: it leverages the team's domain expertise, it is connected to the tools we use every day, and it is safe by design.

<img src="../assets/stats-mxgraal.svg" alt="12 domain skills, 20 connectors and tools, 68 solution notes in the shared base, 848 automated regression tests" width="100%">

## Domain skills

Twelve skills carry the team's product know-how: accruals, effective yield, accounting, hedge accounting, transfer pricing, P&L validation, P&L attribution, book of record, market risk, XVA and PFE, finance logs and navigation templates.

Each skill packages curated knowledge, known defects, routing signals and scripts. New domains can be added by the team.

## Connectors and tools

What a consultant touches in a day, reachable from one conversation:

- **Cases and tickets.** Case extraction including attachments (Excel, Word, screenshots through OCR), search over historical cases, Jira search, read, create and update, support articles, upgrade-impact notes drafted from defects.
- **Code and environments.** Perforce changelists, history and diffs, code discovery to locate source, environment versions and deployments, SSH access to services and logs, trace diffs.
- **Data and testing.** Read-only SQL on platform databases (Sybase, Oracle), the P&L validation API, a universal test runner with seven test suites, a test-case reader for Excel and screenshots.
- **Documentation and knowledge.** Wiki and Confluence search, read and publish, documentation authoring, Word, Excel and PowerPoint reading and generation, local knowledge bases and solution notes.

## Use cases

- **Analyse a case.** Extract the case and its attachments, check prior solutions and defects, ground the answer in the domain skill. *"Investigate this case: what is the root cause?"*
- **Trace code and versions.** Go from a defect to the changelist, the diff and the version that carries it.
- **Analyse data.** Write and run read-only SQL and explain what the data shows. *"This trade has no accounting entries after end of day: why?"*
- **Test and validate.** Read test cases and configurations, run tests, check services and logs on an environment.
- **Document.** Draft upgrade impacts and documentation updates from Jira and wiki sources, published only after confirmation.
- **Navigate and configure.** Find a screen in the navigation tree with its rights, analyse a client's navigation template.

## Architecture

Two surfaces on one shared foundation.

```mermaid
flowchart TB
    subgraph S[Two surfaces]
        IDE["<b>IDE agent</b><br/>GitHub Copilot + repository instructions<br/>5 specialised agents"]
        GW["<b>Web gateway</b><br/>Chainlit UI + LangGraph supervisor<br/>6 specialists"]
    end
    F["<b>Shared foundation</b><br/>skills (SKILL.md) and connector scripts<br/>PowerShell and Python"]
    K["Domain knowledge<br/>12 skills, solution notes, defects"]
    C["Corporate systems<br/>tickets, cases, code, wiki, docs"]
    E["Platform environments<br/>services, logs, read-only databases"]
    IDE --> F
    GW --> F
    F --> K
    F --> C
    F --> E
```

In the gateway, tools are scoped per task and per deployment profile, with a read-only mode and a dev mode.

## Built to be trusted

- **Your own credentials.** Per-user tokens, encrypted at rest, with no fallback to a shared token.
- **Read-only by default.** The shared profile is read-only for tickets, wikis, documentation and databases.
- **Writes need a human.** Any write is shown as an exact preview and runs only after explicit confirmation.
- **Evidence-checked answers.** Cited ids, versions and paths are verified against tool outputs: 119 of 119 injected fabrications were caught in tests.
- **Isolated users.** Separate history, evidence and memory per user, secrets redacted from logs and traces.

## What it looks like in practice

- **Database analysis.** Asked whether a batch ran on an environment, it locates the environment, checks service health, queries the database read-only and reports each session with its status.
- **End-to-end API testing.** Given a story and a deployment, it reads the acceptance criteria, inspects the code change, calls the live API and reports which criteria pass and which one fails, with the line of code responsible.
- **Case investigation.** One question takes a support case to a grounded answer with likely causes and next actions.
- **Test-pack impact analysis.** It reads the result files of a regression pack and separates the differences explained by a known fix from the ones caused by something else.
- **Full test automation.** It drives the API and a browser tool to test a feature on a live environment.
- **Services debugging.** Asked why a web client would not start, it found the root cause in the startup logs in about five minutes, without restarting or changing anything.

## How we develop it

In sprints, with a small backlog shared across the team: workflow coverage from the technical team's wiki, automation scripts, a case-learning replay baseline on a labelled set of cases with a hold-out split, decision-tree design and a retrieval study.

## What is next

The goal is to reach the right answer more often, with fewer misdirected steps: investigator calibration and ranked prior-case search, decision trees encoded in the agent, targeted RAG over validated solutions, and a shared hosted gateway for the whole finance team.

A live walk-through is available in interview.

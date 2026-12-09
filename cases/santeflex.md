# Santeflex

*Side project, 2025 to now. [santeflex.com](https://santeflex.com)*

## Problem

In France, finding the right practitioner and knowing what a visit will cost you after the public scheme and your top-up insurance is hard. The information exists, but it is spread across administrative sites, insurer contracts and open datasets.

## What it does

- **Practitioner search** on official directories.
- **Out-of-pocket simulation**: what you pay for a given act with a given practitioner and contract.
- **Coverage analysis**: reads an insurance contract and explains what it covers.
- **Document understanding**: reads quotes, statements and letters and says what to do next.

It ships as a patient-facing app and as a white-label API for insurers and employers.

## How it is built

```mermaid
flowchart LR
    A["Official sources<br/>administrative pages, directories, contracts"] --> B["Extraction<br/>structure and metadata kept"]
    B --> C["Entity recognition<br/>healthcare terms and bodies"]
    C --> D["Index<br/>French embeddings + keywords"]
    D --> E["Agent<br/>answers with sources"]
    E --> F(["Patient app"])
    E --> G(["White-label API"])
```

The hard part is the data. French healthcare administration is written for humans, in HTML, with its own vocabulary.

- Semantic extraction from administrative pages, chunked with structure and metadata kept.
- Entity recognition for healthcare terms and bodies.
- Embeddings from a French sentence model, with hybrid semantic and keyword retrieval.
- An agent layer on top that answers with sources.

One product decision worth noting: a public dataset on industry payments to doctors would have been a strong feature, but its licence restricts commercial reuse. I link out to the official portal instead of ingesting it.

## Stack

TypeScript, Python, PostgreSQL, Anthropic API · Vercel and Railway

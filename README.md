# AFP — Autonomous Financial Planner (2022, archived)

> 🗄️ **Archived.** This was the first sketch of the idea that later became **[Harpy Aerie](https://github.com/leomachadop/harpy-aerie)**.

This repository holds a single [draw.io](https://app.diagrams.net/) diagram from March 2022, **`AFP - Architecture`**: an event-driven architecture on AWS for an autonomous financial planner.

## What the diagram shows

- **Ingestion:** `s3-file-storage` triggers `lambda-read-parser`.
- **Routing:** the parser publishes to `mks-event-router` (Amazon MSK), which fans out to domain topics: `afp-stock-exchange-topic`, `afp-crypto-topic`, `afp-financial-planning-topic` and others.
- **Services:** one service per domain (`afp-stock-exchange`, `afp-crypto`, `afp-financial-planning`), running on Amazon EKS / AWS Fargate, each with its own DynamoDB table.
- **Analytics:** the databases feed a `kinesis-lake`.

Note on the diagram itself: *"Learning to draw this architecture and components for autonomous analysis."*

To view or edit it, open the file in [diagrams.net](https://app.diagrams.net/) or with the draw.io extension for VS Code.

## Successor

The idea was redesigned in 2026 as **[Harpy Aerie](https://github.com/leomachadop/harpy-aerie)**, a personal financial planner with a behavioral foundation.

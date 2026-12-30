# Phone orders

English | [Español](README.es.md)

**A voice agent that takes catering orders for a person to confirm.**

<picture><source media="(prefers-color-scheme: dark)" srcset="assets/orders-en-dark.svg"><img src="assets/orders-en-light.svg" width="100%" alt="A voice agent that takes catering orders for a person to confirm"></picture>

> The source code is private. This page explains the project without client data or infrastructure details.

A catering business receives long orders by phone, with quantities, dates and tax exemptions that are easy to get wrong. This agent answers the call in English, tells the caller it is an AI assistant, looks up dishes and availability, and leaves a draft order. A person reviews and confirms every one.

The project is in development.

## How it works

```mermaid
flowchart LR
    C["Caller"] <--> T["Phone line"]
    T <-->|encrypted audio| B["Voice backend"]
    B <--> M["Real-time voice model"]
    B --> O[("Orders, menu, tax rules")]
    O --> I["Draft order"]
    I --> R{"Human review"}
    R --> F["Confirmed order"]
    B -->|"complaint or request"| P["Staff member"]
```

## What makes it interesting

- **The agent cannot confirm an order.** Its work always ends as a draft, and confirmation happens in the dashboard.
- **Every call has a budget.** Cost is measured live. At the spending or time limit, the agent says goodbye and hangs up.
- **It knows when to step aside.** Complaints and payment problems go to a member of staff.
- **Transcripts are cleaned.** The order keeps the contact details it needs; the transcript has personal data scrubbed.
- **Built to be watched.** Metrics, logs and dashboards cover calls, token use and server health.

## Engineering

The repository holds 484 tests, with security checks on every change.

## Stack

TypeScript, Node.js, Express, Asterisk, Twilio, Gemini Live, PostgreSQL, Prisma, Next.js, Docker Compose, Prometheus, Grafana, Loki.

[More projects by Andrey Gonzalez](https://github.com/vaskiax)

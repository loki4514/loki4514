<h1>
  Lokesh Ravi
  <img src="https://raw.githubusercontent.com/Tarikul-Islam-Anik/Animated-Fluent-Emojis/master/Emojis/Hand%20gestures/Waving%20Hand.png" alt="" width="34" />
</h1>

<a href="https://www.lokeshr.in">
  <img src="https://readme-typing-svg.demolab.com?font=IBM+Plex+Mono&weight=500&size=18&pause=1400&color=F2683C&vCenter=true&width=600&lines=Backend+engineer+in+Bengaluru;Route+planning+and+payments+at+RangeNow;From+an+empty+repo+to+production;Payments+that+survive+retries" alt="Backend engineer in Bengaluru" />
</a>

<p>
  <a href="https://www.lokeshr.in"><img src="https://img.shields.io/badge/Portfolio-lokeshr.in-F2683C?style=for-the-badge&labelColor=161614" alt="Portfolio: lokeshr.in" /></a>
  <a href="https://www.linkedin.com/in/lokesh-r-4b892a16b/"><img src="https://img.shields.io/badge/LinkedIn-Lokesh_R-0A66C2?style=for-the-badge&labelColor=161614" alt="LinkedIn" /></a>
  <a href="https://medium.com/@lokeshrk89"><img src="https://img.shields.io/badge/Medium-Writing-efede8?style=for-the-badge&labelColor=161614" alt="Medium" /></a>
</p>

I build backends at early-stage startups, usually from the first commit to
production. Over three years that has meant EV trip planning, a commerce
platform that runs entirely inside WhatsApp, payment systems that have to stay
correct when requests are retried, and internal tools that replaced work people
were doing by hand.

**[Work](#work) · [Projects](#projects) · [How I work](#how-i-work) · [Stack](#stack) · [Writing](#writing)**

|  |  |
|---|---|
| **Now** | Backend Engineer at RangeNow, Bengaluru |
| **Good at** | Building products end to end: APIs, payments, integrations, AI features |
| **Interested in** | Distributed systems, storage, platform work |
| **Studied** | B.E. Computer Science, K S Institute of Technology (2018 to 2022) |

## Work

<details open>
<summary><b>RangeNow</b>, Backend Engineer &nbsp;·&nbsp; Oct 2025 to present</summary>

<br>

EV charging and trip planning across India. I own the route planning service
that decides where a driver should stop to charge.

- Built the route planner: it picks charging stops for a trip anywhere in India,
  works out how much charge each leg needs, and returns realistic arrival times.
- Cut planning time from about 15 seconds to 6 to 8 by filtering candidate
  stations before the expensive scoring pass, caching in Redis, and tightening
  the geospatial queries.
- Payments for charging sessions, with refunds run through Cloud Tasks and
  Cloud Scheduler. Idempotency checks stop a retried refund from paying out twice,
  and a fallback job fetches charge records that never arrived.
- OCPI integration that brings stations from separate charging networks into one
  app, including operators that describe the same physical site differently.
- Cheaper station data: predicting likely amenities from Google Places instead of
  polling every field, and reindexing only changed stations in Algolia.

**Current work:** moving range estimates from a distance model to a physics model.
The estimate now accounts for the actual vehicle, road gradient (energy spent
climbing, energy recovered on the way down) and weather, with the third-party
terrain and weather calls run concurrently under a fixed limit.

`Node.js` `TypeScript` `PostgreSQL` `Redis` `Algolia` `GCP` `OCPI`

</details>

<details>
<summary><b>Versalence Infocomm</b>, Backend Engineer &nbsp;·&nbsp; May 2024 to Sep 2025</summary>

<br>

Built a commerce platform that ran entirely inside WhatsApp, from an empty
repository. Customers browsed, ordered food and booked beauticians without
leaving the chat.

- Each conversation was backed by a state machine tracking exactly where the
  customer stood.
- Payment layer with duplicate-charge prevention, capture verification instead of
  trusting callbacks, and a reconciliation pass for transactions that never settled.
- WhatsApp sign-in, merchant onboarding and an admin dashboard. New merchants were
  onboarded through Meta's APIs, so nobody had to configure their number by hand.
- A separate FastAPI system for civil engineering tenders, covering CAD uploads,
  review assignments, manager approval and change requests.

`Node.js` `Express` `FastAPI` `MySQL` `MongoDB` `Meta API` `Botpress` `n8n`

</details>

<details>
<summary><b>Critical AI</b>, Software Engineer &nbsp;·&nbsp; Jan 2023 to May 2024</summary>

<br>

Internal tools for HR and legal.

- Replaced a reimbursement process run on email and spreadsheets with a Flask
  portal that encoded the approval chain between employees, managers and HR,
  removing roughly 35% of the manual handling.
- Automated the recurring Word documents the HR and legal teams used to produce
  by hand.

`Flask` `MySQL` `MongoDB`

</details>

## Projects

<details open>
<summary><b><a href="https://github.com/loki4514/LeadLoop">LeadLoop</a></b> &nbsp;·&nbsp; an AI sales agent that knows when to hand over to a human</summary>

<br>

Qualifies inbound leads over chat, scores them, and hands the conversation to a
sales rep the moment one is needed. [Live demo](https://frontend-production-7d05.up.railway.app)

```mermaid
flowchart LR
    L["Lead writes in chat"] --> A["Agent loop<br/>(tool calls)"]
    A --> S["Scoring<br/>(plain Python, no model)"]
    S --> D{"Needs a rep?"}
    D -- no --> A
    D -- yes --> R["Rep takes over over SSE;<br/>agent stops replying"]
    Q["Quiet for 48h<br/>(Celery beat)"] --> F["Draft follow-up"] --> P["Rep approves or edits"]
```

- One agent loop written directly against the model's tool-use API, no LangChain.
- Scoring and rep assignment never call the model, so every placement can be explained.
- Property search is parameterised SQL on indexed Postgres; pgvector is kept for
  the document knowledge base, since similarity search is the wrong tool for
  filtering on price.

`Python` `FastAPI` `PostgreSQL` `pgvector` `Celery` `Redis` `Next.js` `Docker`

</details>

<details>
<summary><b><a href="https://github.com/loki4514/dynamo-db">Dynamo-DB</a></b> &nbsp;·&nbsp; the Dynamo paper, implemented in Go</summary>

<br>

A masterless key-value store covering the core of the paper.

```mermaid
flowchart LR
    C["Client"] --> N["Any node<br/>coordinates"]
    N --> R1["Replica 1"]
    N --> R2["Replica 2"]
    N -. "replica down" .-> H["Stand-in node<br/>keeps a hint"]
    H -. "hands the write back<br/>on recovery" .-> R3["Replica 3"]
```

- Consistent-hash ring with about 150 virtual nodes per machine: 500 keys over
  3 nodes land 183 / 162 / 155.
- Quorum reads and writes, with R + W > N checked when the config loads, so a
  setup that can't guarantee overlap fails at startup instead of serving stale reads.
- Hinted handoff and sloppy quorum keep writes available while a replica is down.
- Vector clocks on every value, compared before overwriting, and kept through WAL
  replay after a crash.

`Go` `BadgerDB` `Gin` `Docker`

</details>

<details>
<summary><b><a href="https://github.com/loki4514/connection-manager">Connection Manager</a></b> &nbsp;·&nbsp; a WebSocket server for clients that read slower than you write</summary>

<br>

- Separate read and write goroutines per connection, so one slow client can't
  block the others.
- A 3:1 weighted job queue, so heartbeats are never starved behind application traffic.
- Sends never block: each client gets a 100-message buffer, and messages beyond it
  are dropped rather than stalling the server.
- Clean shutdown on SIGINT and SIGTERM: clients are warned and in-flight jobs drain
  before the worker pool closes.

`Go` `WebSocket`

</details>

## How I work

- **I start with the problem, not the code.** What the business needs and what
  rules the system must enforce come before the API design.
- **I plan for what breaks.** Retries, duplicate requests and partial failures are
  designed in from the start, especially anywhere money moves.
- **I measure before I optimise.** The 55% speed-up came from tracing where the
  time actually went, not from guessing.
- **I stay with what I ship.** Monitoring it in production and improving it as the
  product grows is part of the job.

## Stack

| | |
|---|---|
| **Languages** | <img src="https://skillicons.dev/icons?i=go,py,ts,js" alt="Go, Python, TypeScript, JavaScript" /> |
| **APIs and services** | <img src="https://skillicons.dev/icons?i=nodejs,express,nestjs,fastapi,flask" alt="Node.js, Express, NestJS, FastAPI, Flask" /> |
| **Data** | <img src="https://skillicons.dev/icons?i=postgres,mysql,mongodb,redis" alt="PostgreSQL, MySQL, MongoDB, Redis" /> |
| **Cloud** | <img src="https://skillicons.dev/icons?i=gcp,docker" alt="Google Cloud, Docker" /> |
| **Frontend, when needed** | <img src="https://skillicons.dev/icons?i=react,nextjs,redux" alt="React, Next.js, Redux" /> |

Also: Celery, Pub/Sub, Cloud Tasks, Algolia, pgvector, OCPI, WhatsApp Business API, Google Maps.

## Writing

- [Indexing in SQL](https://medium.com/@lokeshrk89/indexing-in-sql-0e95eacd703c):
  what an index is on disk, when the query planner ignores the one you added, and
  what it costs on every write.

---

<sub>More detail, and how to reach me, at <a href="https://www.lokeshr.in">lokeshr.in</a>.</sub>

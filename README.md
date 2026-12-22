# System Design: From Fundamentals to LLM AI Systems

[![License: MIT](https://img.shields.io/badge/license-MIT-green.svg)](LICENSE)
[![Modules](https://img.shields.io/badge/modules-26-blue.svg)](#curriculum)
[![Lint](https://github.com/dnakhoa/system-design-playground/actions/workflows/lint.yml/badge.svg)](https://github.com/dnakhoa/system-design-playground/actions/workflows/lint.yml)
[![Learning paths](https://img.shields.io/badge/start-learning%20paths-orange.svg)](#learning-paths)

A free, self-paced course in 26 written modules. It starts at "what is a QPS
estimate" and ends at "how would you architect an LLM agent platform for a
hundred million users" — and it explains the reasoning at every step, not just
the conclusions.

**Read it as a website, with search: [dnakhoa.github.io/system-design-playground](https://dnakhoa.github.io/system-design-playground/)**

**New here? [Start with Module 01](01-fundamentals/README.md).** It takes about
two hours and teaches the framework every later module assumes.

---

## What you'll be able to do

Not "what topics are covered" — what you should actually be able to do when
you're finished:

- Take a vague prompt like *"design Twitter"* and turn it into a concrete,
  defensible architecture in 45 minutes, using a repeatable 9-step framework.
- Do back-of-the-envelope math out loud — QPS, storage, bandwidth, cost — and
  explain which number drives the design.
- Say *why* you picked Postgres over Cassandra, write-through over
  write-behind, gRPC over REST, in terms of the trade-off you accepted rather
  than the technology you like.
- Recognize the failure modes before they happen: cache stampedes, hot keys,
  retry storms, split brain, unbounded metric cardinality.
- Design an LLM system that survives contact with production — inference
  serving, retrieval, agents, guardrails, and the observability to run them.

**Prerequisites:** you can read code and you know roughly what a database and
an HTTP request are. No distributed systems background needed.

## What this is, and what it isn't

Being clear about this up front will save you time:

| This course **is** | This course **is not** |
|---|---|
| Written modules you read and think about | Video lectures |
| Architecture, trade-offs, and reasoning | A coding bootcamp — the code is illustrative, not a project you build |
| Runnable, checked Python snippets that show a mechanism | A framework tutorial (no Spring, no Django) |
| Interview-oriented *and* practice-oriented | Interview-question memorisation |
| Opinionated, with the reasoning shown so you can disagree | Neutral encyclopedia coverage |

The code blocks exist to make an idea concrete — a token bucket, a saga, a
circuit breaker in ~30 lines. They're checked for syntax by the linter, but
they are teaching aids, not libraries to deploy.

## Who it's for

- **Engineers preparing for system design interviews** — Path A below.
- **ML/AI engineers** who can build a model but haven't had to run one at
  scale — Path B below.
- **Backend engineers** who want the theory behind patterns they already use.
- **Teams** who want a shared vocabulary for design reviews.

---

## How to actually learn this

Reading a system design course front to back and retaining nothing is the
default outcome. A few things that make the difference:

**1. Answer before you read on.** Every module has a Case Study. When you hit
it, stop and spend two minutes sketching your own answer first. Being wrong
and then reading the right answer sticks; reading the right answer first
doesn't.

**2. The exercises are the course.** Each module ends with a Practice Exercise
and Discussion Questions. They're where the learning happens — the prose is
setup. Many exercises include a model answer; write yours down *before*
you look.

**3. Read the Common Mistakes table twice.** Once when you get to it, and
again a week later. It's a distilled list of the specific things people get
wrong under pressure, which makes it the highest-value-per-word section in
every module.

**4. Say it out loud.** System design is assessed verbally, in interviews and
in design reviews alike. Explaining a diagram to an empty room — or a
colleague — surfaces the parts you only *think* you understand.

**5. Don't skip the estimation math.** It feels like busywork and it is the
single most common thing candidates fumble. Do it by hand until 100M/month →
~38 QPS is instant.

### What every module looks like

Every module follows the same shape, so you can navigate one you've never
opened:

| Section | What it's for |
|---|---|
| **Learning Objectives** | Check these first — if you can already do all of them, skim |
| **Table of Contents** | Jump straight to a topic when you're using this as a reference |
| Core sections | Concepts, ASCII diagrams, trade-off tables, short code examples |
| **Case Study** | A real system (Netflix, Stripe, Uber, Dapper) applying the concepts |
| **Practice Exercise** | A design problem, usually with a model answer |
| **Common Mistakes** | Mistake → why it's wrong → what to do instead |
| **Discussion Questions** | Open-ended prompts for interview practice |
| **Related Modules** | How this connects to the rest of the course |
| **Summary** | Key takeaways, worth re-reading before an interview |

---

## Learning Paths

Choose your path based on your goals:

### Path A: System Design Interview Prep (~19 hours)

Focus on the most commonly asked topics:

```
Module 01 (Fundamentals) → Module 09 (URL Shortener) → Module 10 (Chat/News Feed)
    → Module 12 (Payments) → Module 23 (Search/Nearby) → Module 24 (Ticket Booking)
    → Module 25 (Crawler/Notifications) → Module 03 (Caching) → Module 04 (Load Balancing)
```

| Priority | Module | Why |
|----------|--------|-----|
| **Must** | 01 | 9-step framework, estimation, CAP theorem |
| **Must** | 09 | URL shortener is the #1 most-asked question |
| **Must** | 10 | Chat/news feed tests real-time design |
| **Must** | 12 | Payments tests consistency and idempotency |
| **Must** | 23 | Autocomplete and "find nearby" are among the most-asked questions |
| **Must** | 24 | Ticket booking is the standard contention question: double booking, flash crowds |
| **Should** | 25 | Web crawler and notification system are classic questions about rate-limited, outbound systems |
| **Should** | 03 | Caching comes up in every design |
| **Should** | 04 | Rate limiting is a common follow-up |
| Nice to have | 06 | Microservices for architecture discussions |
| Nice to have | 26 | Message queue and metrics system internals, for infrastructure-heavy roles |

### Path B: ML Systems and Recommenders (~15.5 hours)

For the ML system design interview, and for anyone whose system ranks things:

```
Module 01 (Fundamentals) → Module 17 (ML System Design) → Module 05 (Async)
    → Module 15 (Observability) → Module 21 (Evaluation)
```

| Priority | Module | Why |
|----------|--------|-----|
| **Must** | 17 | Funnel architecture, feature stores, training/serving skew, offline vs online |
| **Must** | 01 | Estimation and the framework; the ML version in Module 17 assumes it |
| **Should** | 05 | Streaming pipelines behind real-time features and impression logs |
| **Should** | 15 | Data health and prediction health need the telemetry from here |
| Nice to have | 21 | Evaluation rigour transfers directly from LLM systems to ML ones |

### Path C: Build LLM AI Systems (~12.5 hours)

Focus on LLM-specific architecture:

```
Module 18 (Inference Serving) → Module 19 (RAG at Scale)
    → Module 20 (Agents) → Module 21 (Evaluation) → Module 22 (Production AI)
```

| Priority | Module | Why |
|----------|--------|-----|
| **Must** | 18 | How to serve LLMs at scale (PagedAttention, batching) |
| **Must** | 19 | RAG is the most common LLM pattern |
| **Must** | 21 | Evals decide how fast you can improve anything else here |
| **Should** | 20 | Agents, context engineering, and tool design |
| **Should** | 22 | Putting it all together in production |
| **Should** | 15 | You cannot operate an AI system you cannot observe |
| Nice to have | 01 | Foundation concepts still apply |

### Path D: Full Curriculum (~66 hours)

Work through all 26 modules in order. Each builds on the previous —
except Modules 23-26, design cases that were added last and fit best straight
after Module 12.

### Path E: Fill Your Gaps

Modules are written to be readable on their own. If you have a specific hole,
go straight at it:

| Your Gap | Go to |
|----------|-------|
| Can't estimate QPS/storage | [Module 01 — Fundamentals](01-fundamentals/README.md) |
| Confused by CAP, or by "eventual consistency" | [Module 01 — Fundamentals](01-fundamentals/README.md) |
| Don't know when to use SQL vs NoSQL | [Module 02 — Databases](02-databases-storage/README.md) |
| Analytics queries slow down production | [Module 02 — Databases](02-databases-storage/README.md) |
| Large file uploads fail or overload servers | [Module 11 — File Storage & Streaming](11-case-storage-streaming/README.md) |
| Concurrent requests oversell stock or corrupt counters | [Module 02 — Databases](02-databases-storage/README.md) |
| Cache invalidation keeps breaking | [Module 03 — Caching](03-caching/README.md) |
| One key is melting one cache node | [Module 03 — Caching](03-caching/README.md) |
| Traffic spikes outrun the autoscaler | [Module 04 — Load Balancing](04-load-balancing/README.md) |
| Need real-time counts or windows over a stream | [Module 05 — Async Systems](05-async-systems/README.md) |
| Deploys and migrations cause outages | [Module 06 — Microservices](06-microservices/README.md) |
| Retries make outages worse, not better | [Module 07 — Reliability](07-reliability/README.md) |
| Failovers misfire or both nodes think they lead | [Module 08 — Distributed Systems](08-distributed-systems/README.md) |
| Need to design a chat system | [Module 10 — Chat/News Feed](10-case-chat-newsfeed/README.md) |
| Need search-as-you-type or full-text search | [Module 23 — Search & Proximity](23-case-search-proximity/README.md) |
| Need "find what's near me" | [Module 23 — Search & Proximity](23-case-search-proximity/README.md) |
| Need ticketing, reservations, or a flash-crowd queue | [Module 24 — Ticket Booking](24-case-ticket-booking/README.md) |
| Need a crawler, or push/SMS/email notifications | [Module 25 — Crawler & Notifications](25-case-crawler-notifications/README.md) |
| Need to know how Kafka or Prometheus work inside | [Module 26 — Message Queue & Metrics](26-case-message-queue-metrics/README.md) |
| Auth, encryption, password storage, or OWASP gaps | [Module 13 — Security](13-security/README.md) |
| APIs keep breaking clients | [Module 14 — API Design](14-api-design/README.md) |
| Outages take hours to diagnose | [Module 15 — Observability](15-observability/README.md) |
| Alerts are noisy and everyone ignores them | [Module 16 — Incident Response](16-incident-response/README.md) |
| On-call is burning the team out | [Module 16 — Incident Response](16-incident-response/README.md) |
| Postmortems produce documents, not change | [Module 16 — Incident Response](16-incident-response/README.md) |
| Need to design a recommender or search ranking | [Module 17 — ML System Design](17-ml-system-design/README.md) |
| Offline model wins never show up online | [Module 17 — ML System Design](17-ml-system-design/README.md) |
| Can't tell whether a prompt change helped | [Module 21 — AI Evaluation](21-ai-evaluation/README.md) |
| The model "hallucinates" and you can't measure it | [Module 21 — AI Evaluation](21-ai-evaluation/README.md) |
| Agent context fills up and quality degrades | [Module 20 — Agent Architecture](20-agent-architecture/README.md) |
| Need to serve LLMs at scale | [Module 18 — Inference Serving](18-llm-inference-serving/README.md) |
| Building a RAG system | [Module 19 — RAG at Scale](19-rag-at-scale/README.md) |
| Building autonomous agents | [Module 20 — Agent Architecture](20-agent-architecture/README.md) |
| Don't know how to monitor AI systems | [Module 22 — Production AI](22-production-ai-system/README.md) |

---

## Curriculum

### Phase 1: Foundations (Modules 01-04)

| Module | Topic | Key Concepts | Difficulty | Time |
|--------|-------|-------------|------------|------|
| [01](01-fundamentals/README.md) | [System Design Fundamentals](01-fundamentals/README.md) | 9-step framework, CAP theorem, estimation | ⭐ Beginner | ~2h |
| [02](02-databases-storage/README.md) | [Databases and Storage](02-databases-storage/README.md) | SQL vs NoSQL, B-tree vs LSM, sharding, replication, isolation levels, columnar and batch | ⭐ Beginner | ~3h |
| [03](03-caching/README.md) | [Caching Strategies](03-caching/README.md) | Cache patterns, Redis, CDN, stampede, penetration, avalanche | ⭐⭐ Intermediate | ~3h |
| [04](04-load-balancing/README.md) | [Load Balancing](04-load-balancing/README.md) | Algorithms, L4/L7, rate limiting, autoscaling, API gateway | ⭐⭐ Intermediate | ~3h |

### Phase 2: Intermediate (Modules 05-08)

| Module | Topic | Key Concepts | Difficulty | Time |
|--------|-------|-------------|------------|------|
| [05](05-async-systems/README.md) | [Async Systems](05-async-systems/README.md) | Kafka, CQRS, outbox and CDC, stream processing, ad-click aggregation, schema evolution | ⭐⭐ Intermediate | ~3.5h |
| [06](06-microservices/README.md) | [Microservices](06-microservices/README.md) | DDD, saga pattern, canary and blue-green deploys, zero-downtime schema migrations | ⭐⭐ Intermediate | ~2.5h |
| [07](07-reliability/README.md) | [Reliability Engineering](07-reliability/README.md) | Circuit breakers, backpressure, load shedding, bulkheads, SLOs | ⭐⭐ Intermediate | ~3h |
| [08](08-distributed-systems/README.md) | [Distributed Systems](08-distributed-systems/README.md) | Raft, leader election, failure detection, gossip, CRDTs, Dynamo-style KV store | ⭐⭐⭐ Advanced | ~3.5h |

### Phase 3: Design Cases (Modules 09-12, 23-26)

| Module | Topic | Key Concepts | Difficulty | Time |
|--------|-------|-------------|------------|------|
| [09](09-case-url-shortener-rate-limiter/README.md) | [URL Shortener & Rate Limiter](09-case-url-shortener-rate-limiter/README.md) | ID generation, token bucket, distributed counting | ⭐⭐ Intermediate | ~1.5h |
| [10](10-case-chat-newsfeed/README.md) | [Chat System & News Feed](10-case-chat-newsfeed/README.md) | WebSocket, fan-out, presence, ranking | ⭐⭐ Intermediate | ~1.5h |
| [11](11-case-storage-streaming/README.md) | [File Storage & Video Streaming](11-case-storage-streaming/README.md) | Chunking, sync, transcoding, adaptive bitrate, presigned and multipart uploads, erasure coding | ⭐⭐ Intermediate | ~2h |
| [12](12-case-payment-ecommerce/README.md) | [Payment System & E-commerce](12-case-payment-ecommerce/README.md) | Idempotency, inventory, flash sales, reconciliation | ⭐⭐⭐ Advanced | ~2h |
| [23](23-case-search-proximity/README.md) | [Search Autocomplete & Proximity Search](23-case-search-proximity/README.md) | Tries, inverted index, geohash, quadtree, live location | ⭐⭐ Intermediate | ~2h |
| [24](24-case-ticket-booking/README.md) | [Ticket Booking & Reservations](24-case-ticket-booking/README.md) | Double booking, conditional updates, holds, virtual waiting room | ⭐⭐⭐ Advanced | ~2h |
| [25](25-case-crawler-notifications/README.md) | [Web Crawler & Notification System](25-case-crawler-notifications/README.md) | URL frontier, politeness, SimHash, priority lanes, dedupe | ⭐⭐ Intermediate | ~2h |
| [26](26-case-message-queue-metrics/README.md) | [Message Queue & Metrics Monitoring](26-case-message-queue-metrics/README.md) | Segmented logs, ISR and high watermark, consumer groups, TSDB compression, alerting | ⭐⭐⭐ Advanced | ~2h |

Modules 23-26 were added after the rest of the course, so they are
numbered last; they assume only Modules 01-05 and are best read straight
after Module 12.

### Phase 4: Operating Systems in Production (Modules 13-16)

| Module | Topic | Key Concepts | Difficulty | Time |
|--------|-------|-------------|------------|------|
| [13](13-security/README.md) | [Security](13-security/README.md) | Auth, encryption, OWASP, prompt injection | ⭐⭐ Intermediate | ~2.5h |
| [14](14-api-design/README.md) | [API Design](14-api-design/README.md) | REST, gRPC, GraphQL, versioning, pagination | ⭐⭐ Intermediate | ~2.5h |
| [15](15-observability/README.md) | [Observability](15-observability/README.md) | Metrics, logs, tracing, cardinality, correlation, cost | ⭐⭐ Intermediate | ~3h |
| [16](16-incident-response/README.md) | [Incident Response and On-Call](16-incident-response/README.md) | Burn-rate alerting, runbooks, incident command, rotations, postmortems | ⭐⭐ Intermediate | ~3.5h |

### Phase 5: Machine Learning Systems (Module 17)

| Module | Topic | Key Concepts | Difficulty | Time |
|--------|-------|-------------|------------|------|
| [17](17-ml-system-design/README.md) | [ML System Design](17-ml-system-design/README.md) | Retrieval/ranking funnel, feature stores, training-serving skew, offline vs online | ⭐⭐⭐ Advanced | ~3.5h |

### Phase 6: LLM AI Systems (Modules 18-22)

| Module | Topic | Key Concepts | Difficulty | Time |
|--------|-------|-------------|------------|------|
| [18](18-llm-inference-serving/README.md) | [LLM Inference Serving](18-llm-inference-serving/README.md) | PagedAttention, batching, quantization, GPU clusters | ⭐⭐⭐ Advanced | ~2h |
| [19](19-rag-at-scale/README.md) | [RAG at Scale](19-rag-at-scale/README.md) | Chunking, two-stage retrieval, hybrid search, evaluation | ⭐⭐⭐ Advanced | ~2h |
| [20](20-agent-architecture/README.md) | [Agent Architecture](20-agent-architecture/README.md) | ReAct, context engineering, tool design, MCP, computer use, multi-agent | ⭐⭐⭐ Advanced | ~3h |
| [21](21-ai-evaluation/README.md) | [AI Evaluation and Quality](21-ai-evaluation/README.md) | Error analysis, LLM-as-judge, calibration, RAG and agent evals, CI gates | ⭐⭐⭐ Advanced | ~3.5h |
| [22](22-production-ai-system/README.md) | [Production AI System](22-production-ai-system/README.md) | Model routing, guardrails, observability, scaling | ⭐⭐⭐ Advanced | ~2h |

---

## Complementary Courses

This course pairs with **[Take One Agent to Production](https://dnakhoa.github.io/agent-to-production/)**, a hands-on course ([repository](https://github.com/dnakhoa/agent-to-production)):

| System Design (This Course) | Take One Agent to Production |
|---------------------------|-----------------|
| Module 18: LLM Inference Serving | [Deployment](https://dnakhoa.github.io/agent-to-production/appendix/deployment/index.html) and [Optimization](https://dnakhoa.github.io/agent-to-production/appendix/optimization/index.html) |
| Module 19: RAG at Scale | [RAG systems](https://dnakhoa.github.io/agent-to-production/appendix/rag/index.html) |
| Module 20: Agent Architecture | [The agent loop](https://dnakhoa.github.io/agent-to-production/spine/01-loop/index.html) and [Agent frameworks](https://dnakhoa.github.io/agent-to-production/appendix/agent-frameworks/index.html) |
| Module 22: Production AI | [Observability](https://dnakhoa.github.io/agent-to-production/appendix/observability/index.html), [EvalOps](https://dnakhoa.github.io/agent-to-production/appendix/evalops/index.html) and [Guardrails](https://dnakhoa.github.io/agent-to-production/appendix/guardrails/index.html) |

**System Design** teaches you *how to think about architecture*.  
**Take One Agent to Production** teaches you *how to build the implementations*.

**Recommended order**: Take the agent course first (build the skills), then System Design (learn to architect at scale). Or take them in parallel, using the table above.

For the structures underneath, **[Everything Data Structures](https://dnakhoa.github.io/everything-data-structures/)** is a free book by the same author. Its [chapter on system design as data structure composition](https://dnakhoa.github.io/everything-data-structures/volume-5/ch29-system-design-as-data-structure-composition.html) covers the ground closest to this course.

---

## Preparing for an interview specifically

The general study advice above still applies, but interviews reward a few
things that self-study doesn't naturally build:

1. **Run the clock.** Set a 45-minute timer and design out loud, on a
   whiteboard or blank doc, with no reference material. The constraint is the
   point — you're practicing the 9-step framework under the pressure it was
   designed for.
2. **Practise the first five minutes hardest.** Requirements clarification and
   estimation are the part candidates rush and interviewers weight heavily.
   Get those to the point of boredom.
3. **Rehearse the trade-off sentence.** "I'd choose X because Y, and the cost
   is Z." If you can't finish that sentence for a component, you don't
   understand it yet.
4. **Do Phase 3 twice.** The eight design cases (Modules 09–12 and 23–26) map
   onto most commonly asked questions. Second pass, do them from memory first.
5. **Expect the follow-up.** Interviewers push on scale ("now 100×") and
   failure ("now that region is gone"). The Discussion Questions in each
   module are written in that voice on purpose.
6. **Review with the flashcards.** [The deck](flashcards/README.md) has 100+
   cards across all modules: self-quiz on GitHub, or import the TSV into Anki
   and let spaced repetition schedule the reviews.

## Using this with a team

- Onboarding: assign Phases 1–2 as a reading track for new backend hires.
- Design reviews: the Glossary below is a ready-made shared vocabulary — much
  of the friction in a review is two people using "consistency" differently.
- Reference: link a specific module section from an architecture decision
  record instead of re-explaining the trade-off each time.
- AI teams: Modules 15–22 stand alone reasonably well for an ML group that
  already has backend fundamentals. Module 21 is the one to read first if the
  team cannot currently tell whether a change helped.

---

## Glossary

### Distributed Systems Fundamentals (Modules 01-12, 23-26)

| Term | Definition |
|------|-----------|
| **CAP Theorem** | During a network partition, a distributed system must give up either consistency or availability. Partition tolerance is not optional — "pick 2 of 3" is the common misstatement |
| **PACELC** | CAP plus the normal case: if Partitioned, choose A or C; Else, choose Latency or Consistency |
| **Autoscaling** | Adding and removing instances to track demand; new capacity takes minutes, so it needs headroom and load shedding alongside it |
| **Backpressure** | Rejecting work early when a bounded queue is full, so overload produces fast errors instead of runaway latency |
| **Bloom Filter** | Compact set that answers "definitely not present" or "probably present"; ~10 bits/key for a 1% false-positive rate |
| **Bulkhead** | A capped resource pool per dependency, so one slow dependency can't exhaust every thread |
| **Cache Penetration** | Requests for keys that exist nowhere bypass the cache every time; fixed with negative caching or a Bloom filter |
| **Canary Release** | Sending a small share of traffic to a new version and comparing it against a baseline before rolling out further |
| **CDC** | Change Data Capture — turning a database's replication log into a stream of events |
| **Columnar Storage** | Storing each column together so analytics reads only the columns it needs and compresses them well (Parquet, warehouses) |
| **Conditional Update** | A write whose WHERE clause re-checks the condition it depends on (`... WHERE status = 'available'`), so the check and the write cannot be separated by a race |
| **Consensus** | Agreement among distributed nodes on a single value (e.g., Raft, Paxos) |
| **CRDT** | Conflict-Free Replicated Data Type — data structure that merges without conflicts |
| **CQRS** | Command Query Responsibility Segregation — separate write and read models |
| **Circuit Breaker** | Pattern that stops calls to a failing service to prevent cascading failures |
| **Consistent Hashing** | Hash ring that minimizes reshuffling when nodes are added/removed |
| **DLQ** | Dead Letter Queue — queue for messages that fail processing |
| **Erasure Coding** | Splitting data into k fragments plus m parity fragments, any k of which rebuild it; cheaper than full replicas for equal or better durability |
| **Error Budget** | The failure allowance implied by an SLO (99.9% ⇒ ~43 min/month) |
| **Event Sourcing** | Store every state change as an immutable event, not just current state |
| **Expand/Contract** | Changing a schema or API in additive steps (add, migrate, remove) so old and new code both work at every step |
| **Fan-out** | Distributing one message to multiple consumers |
| **Feature Flag** | A runtime switch that separates deploying code from releasing behaviour to users |
| **Fencing Token** | Monotonically increasing token that prevents stale leaders from acting |
| **G-Counter** | Grow-only counter CRDT — can only increment |
| **Geohash** | Encodes a location as a string so that places sharing a prefix share a grid cell; nearby search checks a cell plus its 8 neighbours |
| **Gossip Protocol** | Peers exchange state with random peers each round; news reaches every node in O(log N) rounds |
| **High Watermark** | The highest log offset copied to every in-sync replica; only messages below it are visible to consumers and safe from leader failure |
| **Hinted Handoff** | A stand-in node accepts writes for a down replica and hands them over when it recovers |
| **HyperLogLog** | Approximate distinct-count structure; Redis's version counts billions of items in 12 KB within ~1% |
| **Idempotency** | Property where doing an operation multiple times has the same effect as once |
| **Inverted Index** | Map from each term to the documents containing it (its posting list) — the core of full-text search |
| **ISR** | In-Sync Replicas — the followers caught up with a partition leader; `acks=all` waits for all of them |
| **Kafka** | Distributed event streaming platform for high-throughput message queues |
| **Lamport Timestamp** | Logical clock that tracks causality in distributed systems |
| **Leader Election** | Process of selecting one node to coordinate actions |
| **Load Balancer** | Distributes incoming traffic across multiple servers |
| **Little's Law** | Requests in flight = throughput × latency — the arithmetic behind pool and concurrency-limit sizing |
| **Load Shedding** | Deliberately dropping the least valuable work first when demand exceeds capacity |
| **LSM-Tree** | Storage engine that appends to sorted immutable files and merges them later; fast writes, used by Cassandra and RocksDB |
| **Merkle Tree** | A tree of hashes over key ranges; replicas compare roots and descend only where they differ to find out-of-sync data |
| **MVCC** | Multi-Version Concurrency Control — writes create new row versions so readers see a snapshot and never block writers |
| **OLAP / OLTP** | Analytical processing (big scans, few columns) vs transactional processing (small reads and writes by key); they want different storage |
| **Phi Accrual Detector** | Failure detector that reports a suspicion level from the observed heartbeat distribution instead of a fixed timeout |
| **Presigned URL** | A time-limited URL signed by the server that lets a client upload or download one object directly from object storage |
| **Quorum** | Read/write overlap rule (W + R > N) that guarantees a read sees the latest write |
| **Quadtree** | Spatial index that splits a region into four only where it is dense, so every leaf holds a bounded number of points |
| **Raft** | Understandable consensus algorithm used by etcd, TiKV, CockroachDB |
| **RPO / RTO** | Recovery Point Objective (tolerable data loss) / Recovery Time Objective (tolerable downtime) |
| **SAGA** | Distributed transaction pattern using compensating actions instead of locks |
| **Schema Evolution** | Changing an event or message schema so old data and independently deployed readers keep working (backward/forward compatibility) |
| **SimHash** | Fingerprint where similar documents differ in only a few bits; used to find near-duplicate web pages |
| **SLI** | Service Level Indicator — what you measure (e.g., latency, error rate) |
| **SLO** | Service Level Objective — what you promise internally (e.g., 99.9% availability) |
| **Sloppy Quorum** | Counting writes to stand-in nodes toward W when home replicas are down; keeps writes available at the cost of guaranteed overlap |
| **Snapshot Isolation** | Each transaction reads a consistent snapshot; prevents lost updates but still allows write skew |
| **Split Brain** | Two sides of a partition each acting as leader; prevented by majority quorums and fencing tokens |
| **Time-Series Database** | Storage for (timestamp, value) samples per labelled series; compresses regular data to 1-2 bytes per sample |
| **Token Bucket** | Rate limiting algorithm that allows controlled bursts |
| **Tombstone** | A deletion marker in an LSM-tree; space is reclaimed only when compaction runs |
| **Transactional Outbox** | Writing an event to the database in the same transaction as the business change, then relaying it — fixes the dual-write problem |
| **Trie** | Prefix tree; with the top-k completions cached at each node, autocomplete becomes one walk of the prefix |
| **URL Frontier** | A crawler's queue of URLs to fetch: priority decides what comes next, per-host queues enforce politeness |
| **Vector Clock** | Logical clock that tracks causality more precisely than Lamport timestamps |
| **Virtual Waiting Room** | A queue in front of a system that admits users at a fixed rate with signed tokens, so a flash crowd waits outside instead of overloading it |
| **Watermark** | A stream processor's estimate that no older events remain, which decides when an event-time window is complete |
| **WebSocket** | Persistent bidirectional connection for real-time communication |
| **2PC** | Two-Phase Commit — blocking distributed transaction protocol with a coordinator |
| **Write Skew** | Two transactions read the same data and write different rows, together breaking a rule neither broke alone |

### Security, API Design, and Operations (Modules 13-16)

| Term | Definition |
|------|-----------|
| **ABAC** | Attribute-Based Access Control — policy decisions from subject/resource/environment attributes |
| **Argon2id** | Memory-hard password hashing function; OWASP's first recommendation for storing passwords |
| **Salt** | Per-user random value stored with a password hash so identical passwords hash differently |
| **DEK / KMS** | Data Encryption Key / Key Management Service — envelope encryption hierarchy |
| **JWT** | JSON Web Token — signed, self-contained bearer token (RFC 7519) |
| **mTLS** | Mutual TLS — both client and server authenticate with certificates |
| **OAuth 2.0** | Delegated authorization framework for third-party access (RFC 6749) |
| **OWASP Top 10** | The ten most critical web application security risks |
| **Problem Details** | Standard JSON error format for HTTP APIs (RFC 9457, formerly RFC 7807) |
| **RBAC** | Role-Based Access Control — permissions granted via roles |
| **Cursor Pagination** | Opaque-token paging that stays consistent under concurrent writes |
| **gRPC** | HTTP/2 + Protobuf RPC framework with native streaming |
| **GraphQL** | Query language where clients request exactly the fields they need |
| **HATEOAS** | Hypermedia links in responses — Level 3 of the Richardson Maturity Model |
| **N+1 Problem** | One query per related record instead of one batched query; fixed with DataLoader |
| **SSRF** | Server-Side Request Forgery — tricking a server into making attacker-chosen requests |
| **Burn Rate** | How fast you're consuming error budget; 1× exactly exhausts it over the SLO window |
| **Cardinality** | Distinct time series for a metric — the *product* of its label value counts, and what you pay for |
| **Exemplar** | A trace ID attached to a metric observation, linking "p99 spiked" to an actual slow request |
| **Four Golden Signals** | Latency, traffic, errors, saturation — the baseline for any user-facing service |
| **Head/Tail Sampling** | Deciding to keep a trace at ingress (cheap, blind to outcome) vs after completion (keeps all errors, needs stateful collectors) |
| **Histogram vs Summary** | Bucket counts aggregate across instances; client-side quantiles do not |
| **OpenTelemetry** | Vendor-neutral standard for metrics, logs, and traces (API, SDK, OTLP wire format) |
| **RED / USE** | Rate-Errors-Duration for services; Utilization-Saturation-Errors for resources |
| **Span** | One unit of work in a trace, carrying trace ID, span ID, parent ID, and duration |
| **Structured Logging** | Stable event name plus queryable fields, instead of an interpolated sentence |
| **Trace Context** | W3C `traceparent` header that carries trace ID and sampling decision across hops |
| **Blameless Postmortem** | Review that treats human action as a symptom of the system, because blame suppresses reporting |
| **Counterfactual Trap** | "Should have noticed" — describing a world where the responder had information they lacked |
| **Incident Command (ICS)** | Separated roles — Commander, Operations, Communications, Scribe — where the Commander fixes nothing |
| **MTTD / MTTA / MTTM / MTTR** | Time to detect, acknowledge, mitigate, resolve — decomposed because each has a different fix |
| **Multi-Window Burn Rate** | Pairing a long and short window so an alert fires on real burn and clears on recovery |
| **Page Budget** | ~2 pages per on-call shift; sustained breach is a detection defect, not an annoyance |
| **Runbook** | A decision procedure for a stranger at 3am, ordered to mitigate before diagnosing |

### Machine Learning Systems (Module 17)

| Term | Definition |
|------|-----------|
| **Calibration** | Whether predicted probabilities are true — required anywhere a score is multiplied, irrelevant if you only sort |
| **Cold Start** | New user or item with no engagement history; without intervention the feedback loop makes it permanent |
| **Concept Drift** | P(Y\|X) changes — the world's meaning shifted, and the model is now wrong rather than stale |
| **Feature Store** | One feature definition compiled to an offline store (point-in-time joins) and an online store (millisecond reads) |
| **Guardrail Metric** | A metric an experiment may not degrade even when the primary metric improves |
| **IPW** | Inverse Propensity Weighting — dividing out examination probability to de-bias click logs |
| **Log-and-Train** | Logging the exact feature vector served, then training on it — makes skew structurally impossible |
| **Multi-Stage Funnel** | Retrieval → pre-rank → rank → re-rank, each stage costlier per item and smaller in count |
| **Novelty Effect** | Early A/B lift from users engaging with change itself, which decays over weeks |
| **Point-in-Time Correctness** | Joining every feature as of the prediction timestamp, never as of query time |
| **Position Bias** | Top-ranked items get clicked regardless of relevance, so naive training learns your own ranker |
| **Randomised Logging Slice** | 1-2% of traffic ranked randomly — the only unbiased evaluation data you own |
| **Training/Serving Skew** | Batch and serving paths computing a feature differently, so production inputs are unlike training ones |
| **Two-Tower Model** | User and item encoded separately so item vectors can be precomputed and ANN-indexed |

### LLM AI Systems (Modules 18-22)

| Term | Definition |
|------|-----------|
| **A2A (Agent2Agent Protocol)** | Linux Foundation standard for cross-framework agent-to-agent task delegation and peer discovery |
| **Continuous Batching** | Sequences join and leave the GPU batch as they finish — raises utilization to 80-95% |
| **Contextual Chunking** | Prepending LLM-generated context to each chunk before embedding |
| **Cross-encoder** | Scores a query and document together — slow but precise; used for reranking |
| **Disaggregated Prefill/Decode** | Separate GPU pools for prompt processing vs. token generation, linked by KV-cache transfer |
| **GenAI Semantic Conventions** | OpenTelemetry's standard schema for LLM and agent spans, events, and metrics |
| **Guardrails** | Input/output safety layer: injection detection, PII redaction, content filtering |
| **Hybrid Search** | Combining dense (vector) and sparse (BM25) retrieval |
| **KV Cache** | Cached Key/Value tensors from prior tokens — the memory bottleneck in LLM serving |
| **Late Chunking** | Embedding the full document first, then splitting into per-chunk vectors — no extra tokens |
| **Lost in the Middle** | LLMs recall information at the start and end of long contexts better than the middle |
| **MCP (Model Context Protocol)** | Standard for how an agent discovers and calls external tools, data, and prompts |
| **Model Routing** | Sending each query to the cheapest model that can answer it |
| **PagedAttention** | KV cache paging (vLLM) that cuts allocation waste from 60-80% to under 4% |
| **Prompt Injection** | Attacker input that overrides system instructions (direct or via retrieved documents) |
| **Quantization** | Storing weights at lower precision (FP8, 4-bit) to cut memory and raise throughput |
| **RadixAttention** | Prefix-tree KV cache sharing (SGLang) for requests with a common system prompt |
| **RAG** | Retrieval-Augmented Generation — grounding LLMs in external knowledge |
| **ReAct** | Agent pattern interleaving Reasoning (thoughts) and Acting (tool calls) |
| **Reranking** | Second-stage precision pass over first-stage candidates |
| **RRF** | Reciprocal Rank Fusion — merges rankings via Σ 1/(k + rank), typically k=60 |
| **Semantic Cache** | Cache keyed by query embedding similarity rather than exact string match |
| **Speculative Decoding** | Small draft model proposes tokens, large model verifies — 2-3x speedup, no quality loss |
| **Tensor Parallelism** | Splitting each layer's weights across GPUs (low latency, high communication) |
| **Trajectory-Aware Evaluation** | Scoring an agent's tool calls, steps, and recovery behavior — not just its final answer |
| **Claim Decomposition** | Splitting an answer into atomic claims and entailing each — how small plausible hallucinations get caught |
| **Cohen's Kappa** | Agreement beyond chance; the honest version of "the judge agrees with humans 91% of the time" |
| **Context Engineering** | Managing the window as a budget: write, select, compress, isolate |
| **Context Rot** | Quality degrading as a window fills, well before the hard token limit |
| **Error Analysis** | Open-coding real traces into a failure taxonomy, so metrics measure how *your* system fails |
| **Faithfulness** | Fraction of an answer's claims supported by the retrieved context — grounding, not truth |
| **LLM-as-Judge** | A model scoring another model's output; needs a rubric, bias controls, and its own test split |
| **Observation Masking** | Storing a large tool result and putting a summary plus a handle in the context instead |
| **Position Bias (judging)** | Pairwise judges favouring the first or last option; controlled by running both orders |
| **Rogan-Gladen Correction** | Recovering a true pass rate from an observed one given the judge's TPR and FPR |
| **Wilson Interval** | Confidence interval for a pass rate; at n=50 it is roughly ±11 points |

---

## References

Each module has its own Key References section pointing at the primary sources
for that topic. The list below is the general reading behind the course.

### Essential Books

If you read only one, read *Designing Data-Intensive Applications* — it is the
depth this course points toward.

| Book | Author | Focus |
|------|--------|-------|
| Designing Data-Intensive Applications | Martin Kleppmann | Distributed systems depth |
| System Design Interview (Vol 1 & 2) | Alex Xu | Interview prep, breadth |
| Site Reliability Engineering | Google | Reliability practices, golden signals |
| The Site Reliability Workbook | Google | Practical SLO and burn-rate alerting |
| Observability Engineering | Majors, Fong-Jones, Miranda | High-cardinality debugging |
| Building Microservices | Sam Newman | Service architecture |
| Designing Machine Learning Systems | Chip Huyen | ML in production |

### Engineering Blogs
- Meta Engineering, Netflix Tech Blog, Uber Engineering
- Google AI Blog, OpenAI Blog, Anthropic Research
- vLLM Blog, LangChain Blog, Honeycomb Blog

### Key Papers and Standards
| Reference | Year | Topic |
|-----------|------|-------|
| Dapper (Google) | 2010 | Distributed tracing foundations |
| PACELC (Abadi) | 2012 | Consistency/latency trade-off beyond CAP |
| CAP Twelve Years Later (Brewer) | 2012 | Why "pick two of three" is a misreading |
| OWASP Password Storage Cheat Sheet | Living | Argon2id parameters and rationale |
| W3C Trace Context | 2021 | Interoperable trace propagation |
| PagedAttention (vLLM) | 2023 | KV cache optimization |
| Speculative Decoding | 2022 | Inference acceleration |
| ReAct | 2022 | Agent planning |
| RAG Survey | 2023 | RAG taxonomy |

## Contributing

Corrections and additions are welcome. Before opening a pull request, run:

```bash
python3 tools/lint.py
```

It checks seven things that are easy to break and hard to spot in review:

| Check | Catches |
|-------|---------|
| Python blocks compile | Typos and misplaced statements that make an example non-runnable |
| Diagram geometry | Box borders that drift out of alignment — invisible while editing, obvious once rendered |
| Relative links | Broken cross-module references, especially after renumbering |
| Anchor fragments | Table-of-contents and `#heading` links that point at nothing |
| Mermaid blocks | Malformed diagrams that GitHub renders as a red error box |
| Whitespace | Trailing spaces and missing final newlines — run `python3 tools/lint.py --fix` |
| Flashcards | `flashcards/README.md` drifting from `flashcards/cards.tsv` — run `python3 tools/build_flashcards.py` |

The same check runs automatically on every pull request, so a failing
check on your PR means the linter found something — run it locally to see what.

The website is built from these same files by `python3 site/build.py`, which needs
[mdBook](https://rust-lang.github.io/mdBook/) and fails on any dead link. A new
module also needs a title and description in `site/site.json`. The site counts visits
with [GoatCounter](https://www.goatcounter.com/), which sets no cookies.

Corrections to technical claims are especially welcome — please include a
primary source (paper, spec, or vendor docs) rather than a blog summary.

## License

[MIT](LICENSE) — use, modify, and share freely, including in commercial training material. Attribution is appreciated but not required.

---

## Ready?

[**Start with Module 01: System Design Fundamentals →**](01-fundamentals/README.md)

Take your time, do the exercises, and argue with the trade-off tables. Good luck.

<sub>**Keywords:** system design, system design course, distributed systems, LLM system design, AI architecture, system design interview, microservices, caching, load balancing, observability, distributed tracing, OpenTelemetry, SLO alerting, API design, security, RAG architecture, agent systems, vLLM, inference serving</sub>

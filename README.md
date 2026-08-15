# HLD Roadmap — Phase-wise, with Resources

**Resources:** 1 = ChatGPT · 2 = TechPrepZone · 3 = Alex Xu (book) · 4 = YouTube (ByteByteGo/Gaurav Sen)

Priority: 🔴 Must-know · 🟡 Should-know · 🟢 Nice-to-have

---

## Phase 0 — Bridge: connect what you already know

You're not starting from zero — you're starting from OS/DBMS/CN/OOP + MERN + 3 chapters of Database Internals. This phase just relabels that knowledge in HLD terms so new concepts attach to something familiar instead of floating.

- Process/thread/concurrency (OS) → how a server handles concurrent requests (1)
- TCP/UDP, HTTP request-response (CN) → the networking layer everything else sits on (1)
- ACID, indexing, normalization (DBMS) → the *single-node* version of what Phase 2 scales up (1)
- Client-server, REST APIs (MERN) → you already do this daily, just at small scale (1)
- B-Trees, file formats, WAL (your DB Internals chapters) → this is literally the internals of the databases you'll be choosing between in Phase 2 (1, 3)

---

## Phase 1 — Fundamentals & Networking 🔴

**Topics**
- Vertical vs horizontal scaling (1, 4)
- Latency vs throughput (1, 4)
- Availability vs reliability vs durability (1, 3)
- Back-of-envelope estimation — QPS, storage, bandwidth math (1, 3)
- The standard HLD answer framework: requirements → estimation → API → HLD → deep dive (3, 4)
- DNS resolution flow (1, 2)
- Load balancers — L4 vs L7, algorithms (2, 4)
- Reverse proxy vs API Gateway (2, 1)
- REST vs RPC vs GraphQL (2, 1)
- WebSockets vs long polling vs SSE (2, 4)

**Design Practice**
- Estimate QPS + storage for a URL shortener at 100M new URLs/month (1, 3)
- Design the delivery mechanism for live sports-score updates (2, 4)

---

## Phase 2 — Data Layer: Databases & Caching 🔴

*This is where your DB Internals reading gives you a real edge — you already understand indexing and storage at a level most beginners skip straight past.*

**Topics**
- SQL vs NoSQL — when each wins (2, 1)
- Indexing intuition — you've already read the B-Tree chapter, so map it to *why* an index speeds reads / slows writes (3, 1)
- Replication — leader-follower, multi-leader, leaderless (1, 4)
- Sharding/partitioning — horizontal vs vertical, consistent hashing, hot-partition problem (3, 4)
- Redis, Elasticsearch, DynamoDB — when to reach for each (2)
- Cache-aside vs write-through vs write-behind (2, 1)
- Eviction policies — LRU, LFU (1, 4)
- CDN — what it caches, edge vs origin (2, 4)
- Cache invalidation — the classic hard problem (1)

**Design Practice**
- Design schema + sharding key for a key-value store (3)
- Design the caching layer for a news feed system (2, 1)

---

## Phase 3 — Messaging & Async Processing 🟡

**Topics**
- Message queues (Kafka, RabbitMQ) — at-least-once vs exactly-once delivery (2, 1)
- Pub-sub pattern (1, 4)
- Event-driven architecture basics (2, 1)
- Batch vs stream processing (1)

**Design Practice**
- Design a notification system on a pub-sub backbone — walk through a subscriber going down mid-delivery (3, 1)

---

## Phase 4 — Distributed Systems Theory 🟡

*This is the most abstract phase — lean on ChatGPT here to force you to reason it out rather than just read it.*

**Topics**
- CAP theorem, and why PACELC is more useful in practice (1, 4)
- Quorum reads/writes — `W + R > N` (3, 1)
- Eventual vs strong consistency, with real examples (1, 4)
- Idempotency and why retries need it (1)
- Consensus basics (Paxos/Raft) — intuition only, not proofs (1, 4)

**Design Practice**
- Design a Dynamo-style key-value store with tunable consistency — explain `W=1,R=N` vs `W=N,R=1` (3, 1)

---

## Phase 5 — Scalability & Resilience Patterns 🔴

**Topics**
- Rate limiting — token bucket, leaky bucket, sliding window (3, 4)
- Circuit breaker pattern (2, 1)
- Backpressure and load shedding (1)
- Bulkhead pattern (1)

**Design Practice**
- Design a rate limiter, compare token bucket vs sliding-window log (3)
- Explain how a circuit breaker protects against a timing-out payment service (1)

---

## Phase 6 — Security, Reliability & Monitoring 🟢

**Topics**
- Auth — session vs JWT vs OAuth2 (2, 1)
- Health checks, failover, graceful degradation (2, 1)
- Logging vs metrics vs tracing (1)
- What makes a good alert vs a noisy one (1)

**Design Practice**
- Add an auth layer to your URL shortener design (2, 1)
- Describe a minimal monitoring plan for a chat system — pick the first 3 metrics to alert on (1)

---

## Phase 7 — Classic Problems: apply everything 🔴

**Topics** — work these end-to-end once Phases 1–5 feel solid
- URL Shortener (3, 4)
- Rate Limiter (3, 4)
- Key-Value Store / Consistent Hashing (3, 4)
- Web Crawler (3, 4)
- Notification System (3, 4)
- News Feed (3, 4)
- Chat System — real-world version: WhatsApp (3, 2, 4)
- Search Autocomplete (3, 4)
- Video Streaming — real-world version: YouTube (3, 2, 4)

**Design Practice**
- Pick 2 untouched problems, design them cold, out loud, framework-only, no notes (1)

---

## Bonus Phase — LLD (optional, but a near-free add given your OOP background) 🟢

TechPrepZone has 12 classic LLD problems with full Java implementations — parking lot, elevator, vending machine, cache system, etc. Since you already have OOP fundamentals, this is mostly about applying design patterns, not learning new theory.

**Topics**
- SOLID principles applied to real problems (2, 1)
- Common patterns: Factory, Strategy, Observer, Singleton (2, 1)

**Design Practice**
- Pick 2-3 of TechPrepZone's 12 LLD problems and implement them yourself before checking their solution (2)

---

## Sequencing note
Do Phase 0 in one sitting — it's short and just relabels existing knowledge. Then move linearly through Phases 1 → 5, threading Phase 7's classic problems in as soon as a phase's topics feel solid rather than saving them all for the end. Phase 6 and the Bonus LLD phase are the first things to cut if time runs short.

# HLD / System Design Roadmap

Priority tags: 🔴 Must-know (comes up in almost every fresher/entry HLD round) · 🟡 Should-know (comes up often enough to prep) · 🟢 Nice-to-have (senior-level depth, lower priority given your timeline)

---

## 1. Fundamentals 🔴

**Topics**
- Client-server model, request/response lifecycle
- Vertical vs horizontal scaling
- Latency vs throughput
- Availability vs reliability vs durability
- Back-of-envelope estimation (QPS, storage, bandwidth math)
- SLA / SLO / SLI basics
- The standard "framework" for answering any design question (requirements → estimation → API → high-level design → deep dive → bottlenecks)

**Design Practice**
- Estimate QPS and storage needed for a URL shortener handling 100M new URLs/month.
- Explain, out loud, why you'd scale a stateless web server horizontally but a single-leader database vertically first.

---

## 2. Networking & Communication 🔴

**Topics**
- DNS resolution flow
- Load balancers — L4 vs L7, algorithms (round robin, least connections, hashing)
- Reverse proxy vs API Gateway
- REST vs RPC vs GraphQL — when each wins
- WebSockets vs long polling vs Server-Sent Events (SSE)

**Design Practice**
- Design the delivery mechanism for a live sports-score update feature: justify WebSocket vs polling vs SSE.
- Sketch a request's full path from browser → DNS → load balancer → app server → DB.

---

## 3. Databases & Storage 🔴

**Topics**
- SQL vs NoSQL — when each wins (structured joins vs flexible schema/scale)
- Indexing — B-Tree index intuition, when an index hurts write throughput
- ACID vs BASE
- Replication — leader-follower, multi-leader, leaderless (quorum-based)
- Partitioning/sharding — horizontal vs vertical, consistent hashing, hot-partition problem
- Database federation, read replicas

**Design Practice**
- Design the schema + sharding key for a key-value store (Alex Xu Ch. 6) — justify your partitioning strategy.
- Given a read-heavy social app, decide: read replicas, caching, or both — and why.

---

## 4. Caching 🔴

**Topics**
- Cache-aside vs write-through vs write-behind
- Eviction policies — LRU, LFU
- CDN — what it caches, edge vs origin
- Distributed caching (Redis/Memcached) — where it sits in the architecture
- Cache invalidation strategies (the "hard problem")

**Design Practice**
- Design the caching layer for a news feed system (Ch. 11) — what's cached, at what layer, with what TTL/invalidation.
- Explain a scenario where caching makes consistency *worse*, and how you'd mitigate it.

---

## 5. Messaging & Async Processing 🟡

**Topics**
- Message queues (Kafka, RabbitMQ) — at-least-once vs exactly-once delivery
- Pub-sub pattern
- Event-driven architecture basics
- Batch vs stream processing

**Design Practice**
- Design a notification system (Ch. 10) using a pub-sub backbone — walk through what happens if a subscriber service goes down mid-delivery.

---

## 6. Consistency & Distributed Systems Theory 🟡

**Topics**
- CAP theorem (and why it's usually a false trichotomy in practice — PACELC is more useful)
- Quorum reads/writes (`W + R > N`)
- Eventual consistency vs strong consistency — real-world examples of each
- Idempotency — why it matters for retries
- Consensus basics (Paxos/Raft) — just the intuition, not the proofs

**Design Practice**
- Design a Dynamo-style key-value store with tunable consistency — explain what changes if you set `W=1, R=N` vs `W=N, R=1`.

---

## 7. Scalability & Resilience Patterns 🔴

**Topics**
- Rate limiting algorithms — token bucket, leaky bucket, sliding window
- Circuit breaker pattern
- Backpressure and load shedding
- Bulkhead pattern (fault isolation)
- Auto-scaling basics

**Design Practice**
- Design a rate limiter (Ch. 4) — compare token bucket vs sliding-window log on accuracy vs memory cost.
- Explain how a circuit breaker would protect your system if a downstream payment service starts timing out.

---

## 8. Security & Reliability 🟡

**Topics**
- Authentication — session-based vs JWT vs OAuth2
- Authorization (RBAC basics)
- Encryption in transit (TLS) vs at rest
- Health checks, failover, graceful degradation
- Disaster recovery basics (backup/restore, multi-region)

**Design Practice**
- Add an auth layer to your URL shortener design — where does the token get validated, and what happens on token expiry mid-request?

---

## 9. Monitoring & Observability 🟢

**Topics**
- Logging vs metrics vs tracing (the three pillars)
- Alerting basics — what makes a good alert vs a noisy one
- Distributed tracing across microservices

**Design Practice**
- Describe a minimal monitoring plan for a chat system — what 3 metrics would you alert on first, and why those three.

---

## 10. Classic System Design Problems — apply everything above 🔴

Work through these end-to-end (requirements → estimation → API → HLD → deep dive) once the categories above feel solid:

- URL Shortener
- Rate Limiter
- Key-Value Store / Consistent Hashing
- Unique ID Generator
- Web Crawler
- Notification System
- News Feed
- Chat System
- Search Autocomplete
- Video Streaming (YouTube-style)
- Google Drive / Cloud File Storage

**Design Practice**
- Pick 2 you haven't touched yet and design them cold, out loud, using only the Section 1 framework — no notes. This is the single highest-value rep for interview day.

---

## Suggested sequencing for a time-crunched pass
1. Sections 1, 2, 3, 4, 7 first — these cover ~80% of what gets asked in fresher/entry HLD rounds.
2. Sections 5, 6, 8 next — worth an hour each if time allows.
3. Section 9 last — lowest ROI at your level unless a specific company's JD calls it out.
4. Section 10 threaded throughout, not saved for the end — apply each category to a real problem the same day you learn it.

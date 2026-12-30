# System Design Roadmap (80/20)

> **Goal:** Learn to design scalable, reliable, maintainable, and
> cost-aware backend systems---not merely memorize interview answers.
>
> **Pace:** Self-paced. There is no deadline. Complete a topic when you
> can explain it, reason about trade-offs, and apply it in a small
> design or experiment.

## How to use this roadmap

For each topic, follow this learning cycle:

1.  **Understand the problem:** What problem does this concept solve,
    and why does it exist?
2.  **Build a mental model:** Explain the idea in your own words before
    memorizing terminology.
3.  **Draw the architecture:** Show the components and how requests or
    data flow between them.
4.  **Apply it:** Use a practical example with TypeScript, Node.js,
    Express, MongoDB, PostgreSQL, or Redis where appropriate.
5.  **Study trade-offs:** Understand benefits, costs, limitations, and
    alternatives.
6.  **Validate:** Answer review questions and solve a small design
    exercise.
7.  **Write notes:** Keep concise Markdown notes with examples and
    diagrams.

### Completion rule

Do not mark a module complete just because you have read it. Mark it
complete when you can:

- Explain its core concepts without copying notes.
- Identify when and why to use each important technique.
- Describe at least one trade-off or failure scenario.
- Apply the ideas to a practical system-design problem.

---

## Progress overview

- [ ] Module 01 --- System Design Fundamentals
- [ ] Module 02 --- Networking & Communication
- [ ] Module 03 --- Database Design & Scaling
- [ ] Module 04 --- Caching
- [ ] Module 05 --- Distributed Systems & Async Processing
- [ ] Module 06 --- Reliability & Fault Tolerance
- [ ] Module 07 --- Performance & Infrastructure
- [ ] Module 08 --- Real-world System Design

---

# Module 01 --- System Design Fundamentals

**Priority:** Highest\
**Outcome:** Given a product idea and its requirements, create a basic
architecture and estimate its rough capacity.

## Topics

- [x] What is System Design?
- [x] How to think like a system designer
- [x] Functional requirements
- [x] Non-functional requirements
- [x] Scalability: vertical vs. horizontal scaling
- [x] Monolith vs. microservices
- [ ] Basic architecture styles and component boundaries
- [x] Capacity estimation:
  - [x] Users vs. active users vs. concurrent users
  - [x] Requests vs. RPS
  - [x] Average RPS vs. peak RPS
  - [x] Read/write ratio
  - [x] Storage estimation
  - [x] Bandwidth estimation
- [ ] Latency vs. throughput
- [ ] Bottlenecks: CPU, memory, database, network, and external
      services
- [ ] Basic availability and reliability concepts
- [x] Basic High Level Design (HLD)
- [x] Basic Low Level Design (LLD)

## Practical validation

- [x] Estimate traffic for a website with 120K visitors during a
      five-hour peak window.
- [ ] Explain why visitor count does not directly equal RPS.
- [ ] Design a basic architecture for a simple course or product
      listing application.
- [ ] Identify likely bottlenecks and explain what information is
      still needed.

## Module notes

- [ ] Create `01-system-design-fundamentals.md`

---

# Module 02 --- Networking & Communication

**Priority:** Highest\
**Outcome:** Explain how a request travels from a client to an
application and its dependencies.

## Topics

- [ ] HTTP fundamentals: methods, headers, status codes,
      request/response
- [ ] HTTPS and TLS/SSL fundamentals
- [ ] TCP/IP fundamentals
- [ ] DNS resolution
- [ ] HTTP/1.1 vs. HTTP/2 vs. HTTP/3 (high-level differences)
- [ ] REST API design
- [ ] WebSockets and when to use them
- [ ] Reverse proxies
- [ ] Load balancers and traffic distribution
- [ ] Sticky sessions and session affinity
- [ ] CDN fundamentals
- [ ] Connection keep-alive and connection reuse

## Practical validation

- [ ] Trace a browser request from DNS lookup to the application
      response.
- [ ] Explain the roles of DNS, TLS, reverse proxy, and load balancer.
- [ ] Decide whether a feature needs HTTP polling, Server-Sent Events,
      or WebSockets.

## Module notes

- [ ] Create `02-networking-and-communication.md`

---

# Module 03 --- Database Design & Scaling

**Priority:** Highest\
**Outcome:** Choose and design data storage based on access patterns,
consistency needs, and workload.

## Topics

- [ ] SQL vs. NoSQL: strengths, limitations, and use cases
- [ ] Data modeling and schema design
- [ ] Indexes and query optimization
- [ ] Read-heavy vs. write-heavy workloads
- [ ] Database connection pooling
- [ ] Transactions and consistency
- [ ] Replication and primary/secondary architecture
- [ ] Read replicas
- [ ] Partitioning
- [ ] Sharding and shard keys
- [ ] High-level CAP theorem
- [ ] Consistency models (high-level)
- [ ] When to choose a relational or document database

## Practical validation

- [ ] Design data models for users, products, and orders.
- [ ] Explain how indexes affect reads and writes.
- [ ] Explain replication vs. sharding.
- [ ] Identify when a single database is no longer sufficient.

## Module notes

- [ ] Create `03-database-design-and-scaling.md`

---

# Module 04 --- Caching

**Priority:** Highest\
**Outcome:** Decide what to cache, where to cache it, and how to keep
cached data correct.

## Topics

- [ ] What caching solves---and what it does not solve
- [ ] Cache-aside pattern
- [ ] Write-through and write-behind (conceptual understanding)
- [ ] TTL and expiration
- [ ] Cache invalidation
- [ ] Cache eviction policies
- [ ] Cache hit ratio
- [ ] Cache stampede / thundering herd
- [ ] Distributed caching
- [ ] CDN and HTTP caching
- [ ] Redis data structures and practical use cases

## Practical validation

- [ ] Add cache-aside caching to a read-heavy API.
- [ ] Explain what happens when cached data becomes stale.
- [ ] Describe how to reduce a cache stampede.
- [ ] Decide which data should not be cached.

## Module notes

- [ ] Create `04-caching.md`

---

# Module 05 --- Distributed Systems & Async Processing

**Priority:** Highest\
**Outcome:** Design workflows that cross services or process work
asynchronously and safely.

## Topics

- [ ] Distributed systems fundamentals
- [ ] Synchronous vs. asynchronous communication
- [ ] Background jobs and workers
- [ ] Message queues
- [ ] Pub/Sub
- [ ] Event-driven architecture
- [ ] Queue delivery semantics (at-most-once, at-least-once, and
      exactly-once claims)
- [ ] Idempotency
- [ ] Retries and exponential backoff
- [ ] Dead-letter queues
- [ ] Eventual consistency
- [ ] Distributed locks (when needed)
- [ ] High-level Kafka and RabbitMQ use cases

## Practical validation

- [ ] Design an order workflow where email and invoice generation
      happen asynchronously.
- [ ] Explain why a queue consumer may receive the same message more
      than once.
- [ ] Design an idempotent payment or order-processing operation.
- [ ] Explain when a queue is useful and when it adds unnecessary
      complexity.

## Module notes

- [ ] Create `05-distributed-systems-and-async-processing.md`

---

# Module 06 --- Reliability & Fault Tolerance

**Priority:** Highest\
**Outcome:** Keep critical user journeys working when dependencies fail
or become slow.

## Topics

- [ ] Availability and reliability
- [ ] Redundancy and failover
- [ ] Health checks
- [ ] Timeouts and deadlines
- [ ] Retry policies and backoff
- [ ] Circuit breaker
- [ ] Rate limiting
- [ ] Graceful degradation
- [ ] Bulkheads (conceptual)
- [ ] Failure isolation
- [ ] Dependency failure handling
- [ ] High-level recovery and backup concepts

## Practical validation

- [ ] Decide what should happen when Redis becomes unavailable.
- [ ] Decide what should happen when an email provider is down during
      checkout.
- [ ] Explain why retries without limits can make an outage worse.
- [ ] Design a rate limit for a login endpoint.

## Module notes

- [ ] Create `06-reliability-and-fault-tolerance.md`

---

# Module 07 --- Performance & Infrastructure

**Priority:** Highest\
**Outcome:** Measure system performance, locate bottlenecks, and improve
capacity safely.

## Topics

- [ ] Node.js event loop and I/O concurrency
- [ ] Concurrency vs. parallelism
- [ ] CPU-bound vs. I/O-bound work
- [ ] Worker threads and process-level scaling (when appropriate)
- [ ] Load testing
- [ ] Stress testing
- [ ] Spike testing
- [ ] Soak testing
- [ ] Throughput, latency, p95, and p99
- [ ] CPU, memory, and database profiling
- [ ] Docker fundamentals for deployment
- [ ] Nginx as reverse proxy
- [ ] Horizontal scaling and autoscaling fundamentals
- [ ] Logs, metrics, and traces (observability fundamentals)
- [ ] Prometheus and Grafana (introductory practical use)

## Practical validation

- [ ] Run a k6 test against a safe test environment.
- [ ] Distinguish virtual users from requests per second.
- [ ] Find the point where latency and errors rise sharply.
- [ ] Identify whether the bottleneck is the application, database, or
      another dependency.
- [ ] Retest after making an optimization.

## Module notes

- [ ] Create `07-performance-and-infrastructure.md`

---

# Module 08 --- Real-world System Design

**Outcome:** Combine the earlier concepts to design complete systems and
explain the trade-offs.

## Design exercises

### 1. URL Shortener --- Beginner

- [ ] Gather functional and non-functional requirements.
- [ ] Estimate read/write traffic.
- [ ] Design the API.
- [ ] Design the database schema and indexes.
- [ ] Decide how short codes are generated.
- [ ] Add caching where justified.
- [ ] Draw the architecture and explain trade-offs.

### 2. E-commerce System --- Intermediate

- [ ] Product catalog and search
- [ ] Cart and checkout
- [ ] Order and inventory consistency
- [ ] Payment workflow and idempotency
- [ ] Background jobs and notifications
- [ ] Caching and database scaling
- [ ] Failure scenarios

### 3. Chat Application --- Intermediate

- [ ] WebSocket connections
- [ ] Message persistence
- [ ] Message delivery and acknowledgement
- [ ] Online presence
- [ ] Redis Pub/Sub or another fan-out approach
- [ ] Reconnection and duplicate handling
- [ ] Scaling across application instances

### 4. Scalable LMS --- Intermediate

- [ ] Student, instructor, and course domains
- [ ] Enrollment and access control
- [ ] Course content and video delivery
- [ ] Payments
- [ ] Notifications and background jobs
- [ ] Analytics and reporting
- [ ] Peak traffic planning

### 5. Social Media Feed --- Advanced

- [ ] Feed requirements and access patterns
- [ ] Fan-out on write vs. fan-out on read
- [ ] Feed generation and ranking (high-level)
- [ ] Caching
- [ ] Pagination
- [ ] Hot users and uneven workloads
- [ ] Data consistency and scaling trade-offs

## Final validation

- [ ] Clarify requirements before choosing technologies.
- [ ] Estimate traffic, storage, and bandwidth.
- [ ] Draw a high-level architecture.
- [ ] Explain the request and data flows.
- [ ] Identify bottlenecks and failure points.
- [ ] Explain trade-offs and alternative designs.
- [ ] Propose a testing and monitoring plan.

---

# Topics intentionally postponed

These subjects are valuable, but they are not prerequisites for the
initial 80/20 foundation. Study them when a real design problem requires
them or after completing the core roadmap.

- [ ] Deep Kubernetes internals
- [ ] Raft and Paxos consensus algorithms
- [ ] Implementing a distributed database from scratch
- [ ] Deep Kafka internals
- [ ] Multi-region distributed architecture
- [ ] Advanced service mesh internals
- [ ] Complex microservice patterns and orchestration
- [ ] Advanced distributed transactions

Do not treat this list as unimportant. It is a sequencing decision:
learn the fundamentals first, then go deeper where the problem demands
it.

---

# Reference tools

Use tools to answer a concrete engineering question---not as a
substitute for understanding.

- [k6 documentation](https://grafana.com/docs/k6/latest/) --- load and
  performance testing
- [Docker documentation](https://docs.docker.com/) --- containers
- [Nginx documentation](https://nginx.org/en/docs/) --- reverse proxy
  and web server
- [Prometheus documentation](https://prometheus.io/docs/) --- metrics
  and monitoring
- [Grafana documentation](https://grafana.com/docs/) --- dashboards
  and observability
- [Redis documentation](https://redis.io/docs/latest/) --- caching and
  data structures
- [MongoDB documentation](https://www.mongodb.com/docs/) --- database
  design and operations
- [PostgreSQL documentation](https://www.postgresql.org/docs/) ---
  relational database concepts

---

# Learning log

Use this section to keep a short record after each study session.

---

Date Module / Topic What I learned What is still Next step
unclear

---

YYYY-MM-DD

---

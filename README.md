# Kartikey Mishra

Carnegie Mellon University student in Mathematics (Operations Research & Statistics) and Business Administration, graduating May 2029.

**Seeking Summer 2027 software engineering internships** · [LinkedIn](https://linkedin.com/in/kartikeym1shra)

I work on backend systems and finance-focused software, with an emphasis on correctness, recovery from failure, and tests you can run locally.

## Featured projects

### [AI Code Review Assistant](https://github.com/kartikeymishra-droid/ai-code-review-assistant)

**Python · FastAPI · Celery · PostgreSQL · Redis · Next.js · TypeScript · Docker**

A GitHub App that reviews Python pull requests, checks every model claim against the changed code, and posts the findings that hold up.

- A transactional outbox, leased jobs, and reconciliation with GitHub recover reviews after crashes. Scripted drills stop Redis and kill a worker mid-review.
- 200 backend tests run on real PostgreSQL, and CI runs the full demo from a clean checkout.
- The demo needs only Docker. It uses a rule-based mock model and a local fake GitHub; live GitHub and model calls are not yet verified.

[Run the demo](https://github.com/kartikeymishra-droid/ai-code-review-assistant#try-the-demo) · [Architecture](https://github.com/kartikeymishra-droid/ai-code-review-assistant/blob/main/docs/ARCHITECTURE.md) · [Design decisions](https://github.com/kartikeymishra-droid/ai-code-review-assistant/tree/main/docs/adr)

### [Event-Driven Order Matching](https://github.com/kartikeymishra-droid/event-driven-order-matching)

**C# · .NET 10 · RabbitMQ · SQL Server · Redis · Docker · xUnit**

A simulated exchange with REST order entry, price-time matching, and live market data over SSE.

- Sorted price levels and FIFO queues handle limit and market orders, partial fills, and cancellations.
- SQL outboxes, idempotency keys, and deterministic replay handle retries and restarts.
- 31 test cases, including integration tests on real SQL Server, RabbitMQ, and Redis. CI also runs a scripted demo that restarts the engine and rebuilds Redis.

[Run locally](https://github.com/kartikeymishra-droid/event-driven-order-matching#run-locally) · [Code walkthrough](https://github.com/kartikeymishra-droid/event-driven-order-matching/blob/master/docs/walkthrough.md) · [Verification](https://github.com/kartikeymishra-droid/event-driven-order-matching/blob/master/docs/verification.md) · [Design decisions](https://github.com/kartikeymishra-droid/event-driven-order-matching/blob/master/docs/design-decisions.md)

### [SOFR Studio: Interest Rate Hedging Analytics](https://github.com/kartikeymishra-droid/interest-rate-hedging-analytics-platform)

![SOFR Studio overview: portfolio value, SOFR curve, and rate risk by maturity](https://raw.githubusercontent.com/kartikeymishra-droid/interest-rate-hedging-analytics-platform/main/docs/images/overview.png)

**C# · ASP.NET Core · React · TypeScript · SQL Server · Redis · Docker**

An interactive workbench for building SOFR curves, pricing swaps, caps, and floors, measuring portfolio risk, and fitting hedges.

- A pure C# library covers curve calibration, Bachelier option pricing, DV01, and least-squares hedge fitting.
- The React interface traces each price down to individual payments and compares scenario P&L.
- 73 backend tests and 14 frontend workflow tests, with integration tests on real containers.

[Run locally](https://github.com/kartikeymishra-droid/interest-rate-hedging-analytics-platform#run-it) · [Pricing code](https://github.com/kartikeymishra-droid/interest-rate-hedging-analytics-platform/blob/main/src/Hedging.Domain/Pricing/SwapPricer.cs) · [Risk and hedging code](https://github.com/kartikeymishra-droid/interest-rate-hedging-analytics-platform/tree/main/src/Hedging.Domain/Risk)

## Other work

- **Tether, AI group trip planner:** turns a group chat into a shared itinerary with TypeScript, React, Firebase, and the Grok API. Won Cursor's *Best API Use* award at HackCMU.
- **7-Stage Rubik's Cube Solver and Tutor:** an interactive Three.js cube that teaches solutions move by move, tested with Vitest and Cypress.

## Skills

| | |
|---|---|
| **Languages** | C#, Python, TypeScript, JavaScript, C, C++, SQL |
| **Applications** | .NET, ASP.NET Core, EF Core, React, REST APIs, event-driven systems |
| **Data and infrastructure** | SQL Server, Redis, RabbitMQ, Docker, GitHub Actions |
| **Testing and numerics** | xUnit, Moq, NSubstitute, Vitest, Cypress, NumPy, SciPy |

Jane Street Estimathon winner · 4× AIME qualifier

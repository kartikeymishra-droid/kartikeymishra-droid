# Hi, I’m Kartikey Mishra

I study **Mathematics (Operations Research & Statistics) and Business Administration at Carnegie Mellon University**, graduating in **May 2029**. I build software for quantitative finance and event-driven systems, with an emphasis on understandable models, durable data flows, and tests that exercise real infrastructure.

**Seeking Summer 2027 software engineering internships.** [Connect on LinkedIn](https://linkedin.com/in/kartikeym1shra)

## Featured engineering projects

### [SOFR Studio / Interest Rate Hedging Analytics](https://github.com/kartikeymishra-droid/interest-rate-hedging-analytics-platform)
**C# · ASP.NET Core · React · TypeScript · SQL Server · Redis · Docker**

An interactive workbench for building SOFR curves, pricing swaps/caps/floors, measuring portfolio risk, and fitting hedges.

- Pure C# numerical domain: curve calibration, Bachelier pricing, quote-bumped DV01, and pivoted-QR hedge fitting.
- React experiments expose payment traces, curve previews, scenario P&L, and residual risk; saved data uses EF Core and revisioned Redis caching.
- 75 backend tests and 14 frontend workflow tests; SQL/Redis/HTTP integration tests use real containers.

[Pricing implementation](https://github.com/kartikeymishra-droid/interest-rate-hedging-analytics-platform/blob/main/src/Hedging.Domain/Pricing/SwapPricer.cs) · [Risk and hedging](https://github.com/kartikeymishra-droid/interest-rate-hedging-analytics-platform/tree/main/src/Hedging.Domain/Risk) · [Run locally](https://github.com/kartikeymishra-droid/interest-rate-hedging-analytics-platform#run-the-workspace)

### [Event-Driven Order Matching](https://github.com/kartikeymishra-droid/event-driven-order-matching)
**C# / .NET · SQL Server · RabbitMQ · Redis · Docker**

A portfolio exchange simulator that separates command acceptance, price-time-priority matching, and market-data projections.

- SQL-backed command acceptance and an outbox connect the API, matching engine, and market-data service.
- Explicit idempotency, replay, duplicate-delivery handling, Redis projections, and SSE snapshots.
- Verification notes cover unit tests, isolated infrastructure tests, broker-outage recovery, and restart scenarios. It is a simulator; no production throughput claims are made.

[Architecture and demo](https://github.com/kartikeymishra-droid/event-driven-order-matching#readme) · [Verification evidence](https://github.com/kartikeymishra-droid/event-driven-order-matching/blob/main/docs/verification.md) · [Design decisions](https://github.com/kartikeymishra-droid/event-driven-order-matching/blob/main/docs/design-decisions.md)

## Other work

- **Tether / AI Group Trip Planner:** turns a group chat into a shared itinerary using TypeScript, React, Firebase, and the Grok API. Won Cursor’s *Best API Use* award at HackCMU.
- **7-Stage Rubik’s Cube Solver and Tutor:** an interactive Three.js cube that teaches solutions move by move, tested with Vitest and Cypress.

## Technical interests

**Languages:** C#, Python, TypeScript, JavaScript, C, C++, SQL  
**Application engineering:** .NET, ASP.NET Core, EF Core, React, REST APIs, event-driven systems  
**Data and infrastructure:** SQL Server, Redis, RabbitMQ, Docker, GitHub Actions  
**Testing and numerical tools:** xUnit, Moq, NSubstitute, Vitest, Cypress, NumPy, SciPy

Jane Street Estimathon winner · 4× AIME qualifier

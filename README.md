# Kartikey Mishra

Carnegie Mellon University student studying Mathematics (Operations Research & Statistics) and Business Administration, graduating May 2029. Seeking **Summer 2027 software engineering internships**.

I build C#/.NET backend systems and finance-focused software, with an emphasis on deterministic algorithms, reliable event processing, and tests you can run locally.

[LinkedIn](https://linkedin.com/in/kartikeym1shra)

## Featured projects

### [Event-Driven Order Matching](https://github.com/kartikeymishra-droid/event-driven-order-matching)

**C# · .NET 10 · RabbitMQ · SQL Server · Redis · Docker · xUnit · NSubstitute**

A simulated exchange with REST order entry, price-time matching, durable command processing, and live market data over SSE.

- Sorted price levels and FIFO queues implement limit, market, partial-fill, and cancellation behavior.
- SQL outboxes, idempotency keys, deterministic replay, and bounded failure handling address retries and restarts.
- 16 tests passed locally against a disposable Docker environment; the scripted demo checks matching, duplicate safety, engine recovery, and Redis rebuild.

[Architecture & demo](https://github.com/kartikeymishra-droid/event-driven-order-matching#run-locally) · [Verification evidence](https://github.com/kartikeymishra-droid/event-driven-order-matching/blob/master/docs/verification.md) · [Design tradeoffs](https://github.com/kartikeymishra-droid/event-driven-order-matching/blob/master/docs/design-decisions.md)

### [SOFR Studio / Interest Rate Hedging Analytics](https://github.com/kartikeymishra-droid/interest-rate-hedging-analytics-platform)
**C# Â· ASP.NET Core Â· React Â· TypeScript Â· SQL Server Â· Redis Â· Docker**

An interactive workbench for building SOFR curves, pricing swaps/caps/floors, measuring portfolio risk, and fitting hedges.

- Pure C# numerical domain: curve calibration, Bachelier pricing, quote-bumped DV01, and pivoted-QR hedge fitting.
- React experiments expose payment traces, curve previews, scenario P&L, and residual risk; saved data uses EF Core and revisioned Redis caching.
- 75 backend tests and 14 frontend workflow tests; SQL/Redis/HTTP integration tests use real containers.

[Pricing implementation](https://github.com/kartikeymishra-droid/interest-rate-hedging-analytics-platform/blob/main/src/Hedging.Domain/Pricing/SwapPricer.cs) Â· [Risk and hedging](https://github.com/kartikeymishra-droid/interest-rate-hedging-analytics-platform/tree/main/src/Hedging.Domain/Risk) Â· [Run locally](https://github.com/kartikeymishra-droid/interest-rate-hedging-analytics-platform#run-the-workspace)

## Other work

- **Tether / AI Group Trip Planner:** turns a group chat into a shared itinerary using TypeScript, React, Firebase, and the Grok API. Won Cursor’s *Best API Use* award at HackCMU.
- **7-Stage Rubik’s Cube Solver and Tutor:** an interactive Three.js cube that teaches solutions move by move, tested with Vitest and Cypress.

## Technical interests

**Languages:** C#, Python, TypeScript, JavaScript, C, C++, SQL  
**Application engineering:** .NET, ASP.NET Core, EF Core, React, REST APIs, event-driven systems  
**Data and infrastructure:** SQL Server, Redis, RabbitMQ, Docker, GitHub Actions  
**Testing and numerical tools:** xUnit, Moq, NSubstitute, Vitest, Cypress, NumPy, SciPy

Jane Street Estimathon winner · 4× AIME qualifier

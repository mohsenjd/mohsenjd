### Hi, I'm Mohsen 👋

Backend engineer, mostly Java and Spring. I'm interested in systems, edge cases and scale:
the behaviour that compiles fine, passes review, and then surprises you in production.

**Writing:** [Coffee Coded](https://blog.coffeecoded.dev/), notes on the surprises behind the defaults. A few posts:

- [Don't Hold a Database Lock While You Make an HTTP Call](https://blog.coffeecoded.dev/tech/db-locks-during-http-calls/)
- [Hibernate N+1: A Page of 20 Books, 21 Queries, and Fixes That Backfire](https://blog.coffeecoded.dev/tech/hibernate-n-plus-one/)
- [Virtual Threads: 5 Surprises Before You Flip the Switch](https://blog.coffeecoded.dev/tech/virtual-threads-surprises/)

**Building:** [payment-polling-temporal](https://github.com/mohsenjd/payment-polling-temporal), tracking payments at a
provider that has no webhooks, with durable [Temporal](https://temporal.io) workflows in Spring Boot. It covers
idempotent submission, crash recovery, a bulk "changed since" mode that cut provider calls by about 80 %, and
tests against real Postgres.

**Also building (private for now):** a real-time payment reconciliation engine that matches merchant orders, PSP
transactions, payouts and bank lines across providers, and turns whatever doesn't match into explained,
self-resolving breaks. Spring Boot core, Python parsers, and a shared contract both sides are tested against.

**Usually working with:** Java · Spring Boot · PostgreSQL · Hibernate/JPA · Temporal · Docker · Testcontainers

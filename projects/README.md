# Projects

[Home](../README.md)

This is where you actually learn Go.

**How:** read the brief, build your own version, and only then open the reference code. Reference code is one way to do it, not the answer.

## 1. To-do CLI
**Needs:** [01](../01-basics/README.md)

- Add, list, complete, delete
- Save to a JSON file

**Stretch:** subcommands and flags.

References (pick one):
- Start with [go-cli-todo](https://github.com/hossamelkady/go-cli-todo): JSON storage and tests.
- Alternative: [go-todo-cli](https://github.com/Ahmd-Sal/go-todo-cli), another JSON-backed CLI.

## 2. Expense tracker
**Needs:** [02](../02-types-and-errors/README.md)

- Categories, monthly totals, CSV export
- Storage behind an interface
- Reject bad input with clear errors

**Stretch:** table-driven tests for every calculation.

References (pick one):
- Start with [expense-tracker](https://github.com/GeorgiosLymperis/expense-tracker): categories, reports and CSV export.
- Alternative: [expense-tracker CSV](https://github.com/SukhsimarSingh/expense-tracker), a simpler CSV-backed monthly summary.

## 3. Site checker
**Needs:** [04](../04-concurrency/README.md)

- Take many URLs; report status, latency, error
- Check them concurrently
- Time out slow sites

**Stretch:** cap concurrency with a worker pool.

Reference: [SiteCheck](https://github.com/Anshit-Gupta/SiteCheck)

## 4. Chat server
**Needs:** [04](../04-concurrency/README.md)

- TCP server, many clients, broadcast messages
- Join and leave notices

**Stretch:** one slow client must not freeze the others.

References (pick one):
- Start with [golang-chat](https://github.com/kljensen/golang-chat): a minimal TCP server for telnet clients.
- Alternative: [Goftagu](https://github.com/Anshit-Gupta/Goftagu), with a client and server.

## 5. URL shortener
**Needs:** [05](../05-web-and-databases/README.md)

- Create a short code, redirect to the original
- Postgres storage
- Validate URLs, handle duplicate codes

**Stretch:** click counts and expiry.

References (pick one):
- Start with [URLite.go](https://github.com/Anshit-Gupta/URLite.go) for Postgres storage.
- Alternative: [Go URL Shortener](https://github.com/ThisCode09/url-shortener-service), using JSON storage instead.

## 6. Key-value store
**Needs:** [04](../04-concurrency/README.md), [05](../05-web-and-databases/README.md)

- `Set`, `Get`, `Delete`, safe for concurrent use
- Append-only log, recovery after a crash
- HTTP API

**Stretch:** log compaction.

References (pick one):
- Start with [Kairo](https://github.com/Anshit-Gupta/Kairo), a key-value storage engine.
- Alternative: [skv](https://github.com/rapidloop/skv), a small embedded persistent store.

## 7. Reverse proxy
**Needs:** [05](../05-web-and-databases/README.md)

- Round-robin across backends
- Health checks, skip dead backends

**Stretch:** load test it.

References (pick one):
- Start with [GoProxy](https://github.com/Anshit-Gupta/GoProxy), a Go proxy example.
- Alternative: [Go Load Balancer](https://github.com/singh-sidharth/load-balancer-go), for round-robin routing and active health checks.

## 8. Task queue
**Needs:** [06](../06-production/README.md)

- Submit tasks over HTTP, process with workers
- Track status, retry with backoff
- Survive a restart

**Stretch:** metrics and load testing.

References (pick one):
- Start with [Tasko](https://github.com/Anshit-Gupta/Tasko), a task queue example.
- Alternative: [go-task-queue](https://github.com/Bevilh2o/go-task-queue), an in-memory worker queue with retries.

## Want more?
- [More project ideas](https://x.com/AnshitGupta7x7/status/2129184028657905732)
- [59 Go projects playlist](https://www.youtube.com/playlist?list=PL5dTjWUk_cPYztKD7WxVFluHvpBNM28N9)
- [Gophercises](https://gophercises.com/)
- [Vidya Bodha builds](https://vidya-bodha.com/build): load balancer, AI agent loop, cache server, job queue, key-value store, MCP server, RAG pipeline, rate limiter
- [Build Your Own X](https://github.com/codecrafters-io/build-your-own-x)

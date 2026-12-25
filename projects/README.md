# Projects

[Home](../README.md)

This is where you actually learn Go.

**How:** read the brief, build your own version, and only then open the reference code. Reference code is one way to do it, not the answer.

## 1. To-do CLI
**Needs:** [01](../01-basics/README.md)

- Add, list, complete, delete
- Save to a JSON file

**Stretch:** subcommands and flags.

## 2. Expense tracker
**Needs:** [02](../02-types-and-errors/README.md)

- Categories, monthly totals, CSV export
- Storage behind an interface
- Reject bad input with clear errors

**Stretch:** table-driven tests for every calculation.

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

Reference: [Goftagu](https://github.com/Anshit-Gupta/Goftagu)

## 5. URL shortener
**Needs:** [05](../05-web-and-databases/README.md)

- Create a short code, redirect to the original
- Postgres storage
- Validate URLs, handle duplicate codes

**Stretch:** click counts and expiry.

Reference: [URLite.go](https://github.com/Anshit-Gupta/URLite.go)

## 6. Key-value store
**Needs:** [04](../04-concurrency/README.md), [05](../05-web-and-databases/README.md)

- `Set`, `Get`, `Delete`, safe for concurrent use
- Append-only log, recovery after a crash
- HTTP API

**Stretch:** log compaction.

Reference: [Kairo](https://github.com/Anshit-Gupta/Kairo)

## 7. Reverse proxy
**Needs:** [05](../05-web-and-databases/README.md)

- Round-robin across backends
- Health checks, skip dead backends

**Stretch:** load test it.

Reference: [GoProxy](https://github.com/Anshit-Gupta/GoProxy)

## 8. Task queue
**Needs:** [06](../06-production/README.md)

- Submit tasks over HTTP, process with workers
- Track status, retry with backoff
- Survive a restart

**Stretch:** metrics and load testing.

Reference: [Tasko](https://github.com/Anshit-Gupta/Tasko)

## Want more?
- [More project ideas](https://x.com/AnshitGupta7x7/status/2129184028657905732)
- [59 Go projects playlist](https://www.youtube.com/playlist?list=PL5dTjWUk_cPYztKD7WxVFluHvpBNM28N9)
- [Gophercises](https://gophercises.com/)
- [Vidya Bodha builds](https://vidya-bodha.com/build): load balancer, AI agent loop, cache server, job queue, key-value store, MCP server, RAG pipeline, rate limiter
- [Build Your Own X](https://github.com/codecrafters-io/build-your-own-x)

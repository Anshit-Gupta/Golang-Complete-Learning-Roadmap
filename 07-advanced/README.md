# 07. Advanced

[Home](../README.md) | [Previous](../06-production/README.md)

**Goal:** understand what happens underneath. Pick a track; don't do everything.

## Performance
- [ ] Benchmarks, `pprof`, execution traces
- [ ] Allocations, escape analysis, garbage collector

Resources: [Diagnostics](https://go.dev/doc/diagnostics), [GC guide](https://go.dev/doc/gc-guide)

## Correctness
- [ ] Memory model, atomics
- [ ] Common mistakes

Resources: [Go memory model](https://go.dev/ref/mem), [100 Go Mistakes](https://100go.co/), [Language spec](https://go.dev/ref/spec)

## Systems
- [ ] TCP and HTTP proxying, load balancing
- [ ] Persistence, crash recovery, compaction
- [ ] Queues, retries, idempotency

Build: [key-value store](../projects/README.md#6-key-value-store), [reverse proxy](../projects/README.md#7-reverse-proxy), [task queue](../projects/README.md#8-task-queue)

## Distributed systems and languages
- [Fly.io distributed systems challenges](https://fly.io/dist-sys/)
- [MIT 6.5840](https://pdos.csail.mit.edu/6.824/) (Raft, in Go)
- [Writing an Interpreter in Go](https://interpreterbook.com/) (paid book)

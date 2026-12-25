# 04. Concurrency

[Home](../README.md) | [Previous](../03-testing-and-tooling/README.md) | [Next](../05-web-and-databases/README.md)

**Goal:** run things at the same time without races or leaks.

## Syllabus
- [ ] Goroutines, `sync.WaitGroup`
- [ ] Channels: buffered, unbuffered, closing
- [ ] `select` and timeouts
- [ ] `sync.Mutex`, `RWMutex`, `Once`, `atomic`
- [ ] `context` for cancellation
- [ ] Worker pools, pipelines, fan-in and fan-out
- [ ] Race detector, deadlocks, goroutine leaks

## Resources
- [Tour: Concurrency](https://go.dev/tour/concurrency/1)
- [Go wiki: Learn Concurrency](https://go.dev/wiki/LearnConcurrency) (ordered reading list)
- [Pipelines and cancellation](https://go.dev/blog/pipelines)
- [The context package](https://go.dev/blog/context)

## Build
1. [Site checker](../projects/README.md#3-site-checker)
2. [Chat server](../projects/README.md#4-chat-server)

## Check yourself
- `go test -race ./...` is clean.
- You can say how every goroutine you start stops.

# 06. Production

[Home](../README.md) | [Previous](../05-web-and-databases/README.md) | [Next](../07-advanced/README.md)

**Goal:** someone else can run and use your service.

## Syllabus
- [ ] Configuration from environment variables
- [ ] Structured logging with `log/slog`
- [ ] Server timeouts and graceful shutdown
- [ ] Docker multi-stage builds, Compose
- [ ] CI: vet, test, race, vulnerability check
- [ ] Metrics and health checks
- [ ] Load testing
- [ ] Secrets kept out of Git

## Resources
- [Structured logging with slog](https://go.dev/blog/slog)
- [Tutorial: govulncheck](https://go.dev/doc/tutorial/govulncheck)
- [Code review comments](https://go.dev/wiki/CodeReviewComments)
- [hey](https://github.com/rakyll/hey): HTTP load testing

## Build
Take your URL shortener and deploy it. Done when a stranger can use it and you can read the logs when it breaks.

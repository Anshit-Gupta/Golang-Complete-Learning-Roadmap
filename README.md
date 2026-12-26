# Learn Go by Building

If this roadmap helps you, consider starring the repo to support it.

Zero to advanced, in order. Every stage ends in something that runs.

New to the syntax? Start at [01](01-basics/README.md). Already comfortable? Jump to [the projects](projects/README.md).

## The path

| Stage | You learn | You build |
|---|---|---|
| [01 Basics](01-basics/README.md) | Setup, syntax, slices, maps, structs | To-do CLI |
| [02 Types and errors](02-types-and-errors/README.md) | Methods, interfaces, errors, generics | Expense tracker |
| [03 Testing and tooling](03-testing-and-tooling/README.md) | Tests, modules, linting | Tests for both |
| [04 Concurrency](04-concurrency/README.md) | Goroutines, channels, sync, context | Site checker, chat server |
| [05 Web and databases](05-web-and-databases/README.md) | net/http, JSON, SQL | URL shortener |
| [06 Production](06-production/README.md) | Logging, shutdown, Docker, CI | Deploy it |
| [07 Advanced](07-advanced/README.md) | Profiling, memory, distributed systems | Key-value store, proxy, task queue |

## The one rule

Read a little, then build. If you've watched three videos and written no code, stop watching.

## All the links

### General

- [Install Go](https://go.dev/doc/install)
- [A Tour of Go](https://go.dev/tour/)
- [Go docs](https://go.dev/doc/)
- [Effective Go](https://go.dev/doc/effective_go) (great for idioms, but dated)
- [Standard library](https://pkg.go.dev/std)
- [Playground](https://go.dev/play)
- [Go blog](https://go.dev/blog/)
- [Go by Example](https://gobyexample.com/)
- [Learn Go with Tests](https://quii.gitbook.io/learn-go-with-tests/)
- [Go basics video](https://www.youtube.com/watch?v=tgGNwG_UxFo)
- [Let's Go](https://lets-go.alexedwards.net/) (paid book, web development)
- [Exercism Go track](https://exercism.org/tracks/go)
- [Gophercises](https://gophercises.com/)
- [59 Go projects playlist, Akhil Sharma](https://www.youtube.com/playlist?list=PL5dTjWUk_cPYztKD7WxVFluHvpBNM28N9)
- [Vidya Bodha builds](https://vidya-bodha.com/build)
- [Build Your Own X](https://github.com/codecrafters-io/build-your-own-x)
- [CodeCrafters](https://codecrafters.io/) (paid)
- [Go roadmap](https://roadmap.sh/golang)
- [Awesome Go](https://github.com/avelino/awesome-go)

### [01. Basics](01-basics/README.md)

- [Tutorial: Getting started](https://go.dev/doc/tutorial/getting-started)
- [Slices: usage and internals](https://go.dev/blog/slices-intro)

### [02. Types and errors](02-types-and-errors/README.md)

- [Error handling and Go](https://go.dev/blog/error-handling-and-go)
- [Working with errors](https://go.dev/blog/go1.13-errors)
- [Tutorial: Generics](https://go.dev/doc/tutorial/generics)

### [03. Testing and tooling](03-testing-and-tooling/README.md)

- [Tutorial: Create a module](https://go.dev/doc/tutorial/create-module)
- [How to write Go code](https://go.dev/doc/code)
- [Organizing a Go module](https://go.dev/doc/modules/layout)
- [Tutorial: Fuzzing](https://go.dev/doc/tutorial/fuzz)
- [golangci-lint](https://golangci-lint.run/)

### [04. Concurrency](04-concurrency/README.md)

- [Tour: Concurrency](https://go.dev/tour/concurrency/1)
- [Go wiki: Learn Concurrency](https://go.dev/wiki/LearnConcurrency) (ordered reading list)
- [Pipelines and cancellation](https://go.dev/blog/pipelines)
- [The context package](https://go.dev/blog/context)

### [05. Web and databases](05-web-and-databases/README.md)

- [Writing web applications](https://go.dev/doc/articles/wiki/)
- [Routing in the standard library](https://go.dev/blog/routing-enhancements)
- [Tutorial: Accessing a database](https://go.dev/doc/tutorial/database-access)
- [Tutorial: REST API with Gin](https://go.dev/doc/tutorial/web-service-gin)
- [chi](https://github.com/go-chi/chi): a small router
- [sqlc](https://sqlc.dev/): type-safe Go from SQL

### [06. Production](06-production/README.md)

- [Structured logging with slog](https://go.dev/blog/slog)
- [Tutorial: govulncheck](https://go.dev/doc/tutorial/govulncheck)
- [Code review comments](https://go.dev/wiki/CodeReviewComments)
- [hey](https://github.com/rakyll/hey): HTTP load testing

### [07. Advanced](07-advanced/README.md)

- [Diagnostics](https://go.dev/doc/diagnostics)
- [GC guide](https://go.dev/doc/gc-guide)
- [Go memory model](https://go.dev/ref/mem)
- [100 Go Mistakes](https://100go.co/)
- [Language spec](https://go.dev/ref/spec)
- [Fly.io distributed systems challenges](https://fly.io/dist-sys/)
- [MIT 6.5840](https://pdos.csail.mit.edu/6.824/) (Raft, in Go)
- [Writing an Interpreter in Go](https://interpreterbook.com/) (paid book)

### [Projects](projects/README.md)

- [go-cli-todo](https://github.com/hossamelkady/go-cli-todo)
- [go-todo-cli](https://github.com/Ahmd-Sal/go-todo-cli)
- [expense-tracker with JSON](https://github.com/GeorgiosLymperis/expense-tracker)
- [expense-tracker with CSV](https://github.com/SukhsimarSingh/expense-tracker)
- [SiteCheck](https://github.com/Anshit-Gupta/SiteCheck)
- [Goftagu](https://github.com/Anshit-Gupta/Goftagu)
- [golang-chat](https://github.com/kljensen/golang-chat)
- [URLite.go](https://github.com/Anshit-Gupta/URLite.go)
- [Go URL Shortener (JSON storage)](https://github.com/ThisCode09/url-shortener-service)
- [Kairo](https://github.com/Anshit-Gupta/Kairo)
- [skv (embedded store)](https://github.com/rapidloop/skv)
- [GoProxy](https://github.com/Anshit-Gupta/GoProxy)
- [Go Load Balancer](https://github.com/singh-sidharth/load-balancer-go)
- [Tasko](https://github.com/Anshit-Gupta/Tasko)
- [go-task-queue (in-memory)](https://github.com/Bevilh2o/go-task-queue)
- [More project ideas](https://x.com/AnshitGupta7x7/status/2129184028657905732)

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md).

---

Maintained by [Anshit Gupta](https://x.com/AnshitGupta7x7).

## Stargazers

[![Stargazers](STARGAZERS.svg)](https://github.com/Anshit-Gupta/Golang-Roadmap/stargazers)
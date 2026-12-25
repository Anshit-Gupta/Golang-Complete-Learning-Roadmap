# 03. Testing and tooling

[Home](../README.md) | [Previous](../02-types-and-errors/README.md) | [Next](../04-concurrency/README.md)

**Goal:** change code without fear.

## Syllabus
- [ ] Modules and packages
- [ ] `go fmt`, `go vet`
- [ ] `testing`, table-driven tests, subtests
- [ ] Coverage, benchmarks, fuzzing
- [ ] Project layout
- [ ] Linting

## Resources
- **Main:** [Learn Go with Tests](https://quii.gitbook.io/learn-go-with-tests/)
- [Tutorial: Create a module](https://go.dev/doc/tutorial/create-module)
- [How to write Go code](https://go.dev/doc/code)
- [Organizing a Go module](https://go.dev/doc/modules/layout)
- [Tutorial: Fuzzing](https://go.dev/doc/tutorial/fuzz)
- [golangci-lint](https://golangci-lint.run/)

## Build
Add tests to your [to-do CLI](../projects/README.md#1-to-do-cli) and [expense tracker](../projects/README.md#2-expense-tracker).

## Check yourself
`go vet ./...` and `go test -cover ./...` run clean, and the important paths are covered.

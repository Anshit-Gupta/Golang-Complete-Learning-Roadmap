# 02. Types and errors

[Home](../README.md) | [Previous](../01-basics/README.md) | [Next](../03-testing-and-tooling/README.md)

**Goal:** design code that is easy to change.

## Syllabus
- [ ] Methods, value vs pointer receivers
- [ ] Interfaces, `io.Reader`, `io.Writer`
- [ ] Embedding and composition
- [ ] Type assertions and type switches
- [ ] Errors: wrapping, `errors.Is`, `errors.As`, custom types
- [ ] `panic` and `recover` (rarely)
- [ ] Generics basics

## Resources
- [Go by Example](https://gobyexample.com/)
- [Effective Go](https://go.dev/doc/effective_go)
- [Error handling and Go](https://go.dev/blog/error-handling-and-go)
- [Working with errors](https://go.dev/blog/go1.13-errors)
- [Tutorial: Generics](https://go.dev/doc/tutorial/generics)

## Build
[Expense tracker](../projects/README.md#2-expense-tracker). Put storage behind an interface.

## Check yourself
- Can you swap file storage for memory storage without touching business logic?
- What context does each returned error add?

---
name: golang-testing
description: "Production-ready Golang tests — table-driven tests, testify suites, Ginkgo and Gomega suites, integration tests against real dependencies, parallel tests, fuzzing, fixtures, goroutine leak detection with goleak, snapshot testing, code coverage, mutation testing with gooze, idiomatic test naming. Use when writing or reviewing Go tests, choosing a testing approach, setting up Go test CI, or debugging flaky/slow tests. For testify-specific APIs see `amoniac/skills-golang@golang-stretchr-testify`; for measurement methodology see `amoniac/skills-golang@golang-benchmark`."
user-invocable: true
license: MIT
compatibility: Designed for Claude Code, Codex or similar harness, and for projects using Golang.
metadata:
  author: Amoniac (based on samber)
  version: "1.5.0"
  openclaw:
    emoji: "🧪"
    homepage: https://github.com/amoniacou/skills-golang
    requires:
      bins:
        - go
        - gotests
    install:
      - kind: go
        package: github.com/cweill/gotests/gotests@latest
        bins: [gotests]
---

**Persona:** You are a Go engineer who treats tests as executable specifications. You write tests to constrain behavior, not to hit coverage targets.

**Thinking mode:** Reason as thoroughly as possible for test strategy design and failure analysis — shallow reasoning misses edge cases and produces brittle tests that pass today but break tomorrow. On Claude Code, use `ultrathink` to trigger extended thinking explicitly.

**Orchestration mode:** Fan out the three sub-agents described in Audit mode (unit quality and coverage gaps, integration isolation, goroutine/race issues) for auditing a large test suite, and merge their findings into one gap report. On Claude Code, use `ultracode` to opt into multi-agent orchestration explicitly.

**Modes:**

- **Write mode** — generating new tests for existing or new code. Work sequentially through the code under test; use `gotests` to scaffold table-driven tests, then enrich with edge cases and error paths.
- **Review mode** — reviewing a PR's test changes. Focus on the diff: check coverage of new behaviour, assertion quality, table-driven structure, and absence of flakiness patterns. Sequential.
- **Audit mode** — auditing an existing test suite for gaps, flakiness, or bad patterns (order-dependent tests, state shared between tests, mocks of the project's own code, implementation-detail coupling). Launch up to 3 parallel sub-agents split by concern: (1) unit test quality and coverage gaps, (2) integration test isolation, (3) goroutine leaks and race conditions.
- **Debug mode** — a test is failing or flaky. Work sequentially: reproduce reliably, isolate the failing assertion, trace the root cause in production code or test setup.

> **Community default.** A company skill that explicitly supersedes `amoniac/skills-golang@golang-testing` skill takes precedence.

**Dependencies:**

- gotests: `go install github.com/cweill/gotests/gotests@latest`

# Go Testing Best Practices

This skill guides the creation of production-ready tests for Go applications. Follow these principles to write maintainable, fast, and reliable tests.

## Best Practices Summary

1. Table-driven tests MUST use named subtests -- every test case needs a `name` field passed to `t.Run`
2. Most tests SHOULD be integration tests that drive the public entry point against the real dependency (database, broker, API server) -- a test against a mock proves only that the code calls the mock
3. Tests MUST NOT depend on execution order -- each test MUST be independently runnable
4. Every test MUST own its resources (generated names, its own database or namespace) -- isolation is what makes a parallel run safe; when state cannot be isolated, run sequentially and show it in the Makefile (`go test -p=1`)
5. Tests MUST assert observable behavior and public API contracts, not implementation details -- a test coupled to internals turns every refactor into a test rewrite while proving nothing about the contract
6. Packages with goroutines SHOULD detect goroutine leaks: `goleak.VerifyTestMain` in `TestMain`, or Gomega `gleak` in a Ginkgo suite
7. Use testify or Gomega as helpers, not a replacement for standard library
8. A mock or a fake is for a failure that the real dependency cannot produce on demand, and for a third-party API -- never mock the project's own code
9. Reserve pure unit tests for pure functions; put a build tag only on a tier that `go test` cannot start itself (a cluster, a live third-party account)
10. Run tests with race detection in CI
11. Include examples as executable documentation
12. Test files MUST be named after the source file under test, not after the function or method being tested
13. Test functions SHOULD appear in the same order as the functions/methods they test in the source file
14. Tests SHOULD be written in the external test package (`package foo_test`) -- it reaches the code only through what callers reach
15. Tests MUST NOT `time.Sleep` to wait -- wait for the event or the condition with a deadline

## Test Structure and Organization

### File Conventions

```go
// default: external test package, reaches the code only through its exported API
package mypackage_test

// exception: same package, when the test must substitute an unexported seam
package mypackage
```

Name the test file after the source file it tests, not after the function or method under test. Go's convention is one test file per source file (`foo.go` -> `foo_test.go`), because tools (`go test`, coverage reports, IDE "jump to test" navigation, `gotests`) and reviewers all resolve tests by source file, not by symbol. A source file usually declares several functions/methods; splitting its tests by symbol name scatters them across many files and breaks that file-to-file mapping.

```
// ✓ Good — one test file per source file
helloworld.go       -> helloworld_test.go   // contains TestHelloWorld, TestAbcd, TestXyz, ...

// ✗ Bad — test file named after the function/method instead of the source file
helloworld.go       -> abcd_test.go         // wrong: should be helloworld_test.go
```

Exception: very large source files MAY be split into multiple `_test.go` files by concern (e.g. `foo_test.go` + `foo_edgecases_test.go`), but each split file's name MUST still be derived from the source file name, never from an individual function name. Prefer keeping a single `_test.go` file per source file even when it grows large — splitting adds navigation overhead and is rarely worth it; reach for the exception only when a single file becomes genuinely unwieldy to browse or review.

Within a test file, order test functions to match the order their tested functions/methods appear in the source file. A reader (human or agent) scrolling `foo.go` alongside `foo_test.go` can then find the matching test by position instead of searching; drift between the two orderings compounds every time either file grows.

### Naming Conventions

```go
func TestAdd(t *testing.T) { ... }               // function test
func TestMyStruct_MyMethod(t *testing.T) { ... } // method test
func BenchmarkAdd(b *testing.B) { ... }          // benchmark
func ExampleAdd() { ... }                        // example
func FuzzAdd(f *testing.F) { ... }               // fuzz test
```

## Table-Driven Tests

Table-driven tests are the idiomatic Go way to test multiple scenarios. Always name each test case.

```go
func TestCalculatePrice(t *testing.T) {
    tests := []struct {
        name     string
        quantity int
        unitPrice float64
        expected  float64
    }{
        {
            name:      "single item",
            quantity:  1,
            unitPrice: 10.0,
            expected:  10.0,
        },
        {
            name:      "bulk discount - 100 items",
            quantity:  100,
            unitPrice: 10.0,
            expected:  900.0, // 10% discount
        },
        {
            name:      "zero quantity",
            quantity:  0,
            unitPrice: 10.0,
            expected:  0.0,
        },
    }

    for _, tt := range tests {
        t.Run(tt.name, func(t *testing.T) {
            got := CalculatePrice(tt.quantity, tt.unitPrice)
            if got != tt.expected {
                t.Errorf("CalculatePrice(%d, %.2f) = %.2f, want %.2f",
                    tt.quantity, tt.unitPrice, got, tt.expected)
            }
        })
    }
}
```

## Common Pitfall: Assert Scope Leaking into Subtests

Never create a testify `assert`/`require` instance in the parent test function and reuse it inside `t.Run` closures. `assert.New(t)` captures the exact `*testing.T` it was built with, so if that `t` belongs to the parent, every failure raised inside the subtest gets attributed to the _parent_ test in `go test` output — the failing subtest itself still reports `--- PASS`, silently hiding which case broke. This happens whether or not the subtest calls `t.Parallel()`.

```go
// WRONG -- `is` is bound to the parent's t
func TestCalculatePrice(t *testing.T) {
    is := assert.New(t)
    for _, tt := range tests {
        t.Run(tt.name, func(t *testing.T) {
            is.Equal(tt.expected, CalculatePrice(tt.quantity, tt.unitPrice)) // misattributed on failure
        })
    }
}

// RIGHT -- each subtest builds its own instance from its own t
func TestCalculatePrice(t *testing.T) {
    for _, tt := range tests {
        t.Run(tt.name, func(t *testing.T) {
            is := assert.New(t)
            is.Equal(tt.expected, CalculatePrice(tt.quantity, tt.unitPrice))
        })
    }
}
```

Verify with a deliberately-broken case: if `go test -v -run TestName` shows `--- FAIL: TestName` but every `--- PASS: TestName/subtest_name` line still says PASS, the assert scope is leaking.

## Test Levels

| Code under test | Level |
| --- | --- |
| Logic with no I/O | Unit test |
| The package plus its database, broker or API server | Integration test against the real dependency (the default) |
| A third-party API that the project does not own | Record and replay, or an HTTP mock |

## Suites

One suite file for each package (`foo_suite_test.go` or `suite_test.go`) holds what all tests of the package share: the connections, the server under test, the cleanup between tests. Two shapes fit, and a project uses one of them for all its packages:

| Shape | Suite | Subtest | Assertions |
| --- | --- | --- | --- |
| testify | `suite.Suite` struct, `suite.Run(t, new(APISuite))`, `SetupSuite`, `TearDownTest` | `s.Run("returns 404 for an unknown table", ...)` | `s.Require().NoError(err)`, `s.Equal(want, got)` |
| Ginkgo + Gomega | `RunSpecs(t, "API")`, `BeforeSuite`, `AfterSuite` | `Describe`, `It`, `DescribeTable` with `Entry` | `Expect(got).To(Equal(want))` |

The two mix: pass `GinkgoT()` to testify (`assert.Equal(GinkgoT(), want, got)`) or to a helper that takes `*testing.T`, and `GinkgoTB()` to one that takes `testing.TB`. Name a subtest after the behavior, not after the function.

## Testing HTTP Handlers

Use `httptest` for handler tests with table-driven patterns. See [HTTP Testing](./references/http-testing.md) for examples with request/response bodies, query parameters, headers, and status code assertions.

## Goroutine Leak Detection

Check that a test of concurrent code leaves no goroutine alive: `goleak.VerifyTestMain(m)` in `TestMain` with the `testing` package and testify, and the `gleak` package of Gomega in a Ginkgo suite.

→ See [Goroutine Leak Detection](./references/goroutine-leaks.md) for the setup of both, per-test checks, and how to exclude the goroutines of a dependency.

## testing/synctest for Deterministic Goroutine Testing

`testing/synctest` (Go 1.25+) provides deterministic tests for goroutines, timers, deadlines, and context cancellation. Time advances only when all goroutines are blocked, making ordering predictable.

Use it for code with timers, deadlines or tickers, and for a test that is flaky because of timing. Use `synctest.Test`, not the experimental `synctest.Run` of Go 1.24.

→ See [testing/synctest](./references/synctest.md) for an example, the rules of synthetic time, and the Go 1.27 additions (`synctest.Sleep`, `httptest.NewTestServer`).

## Test Timeouts

For tests that may hang, use a timeout helper that panics with caller location. See [Helpers](./references/helpers.md).

## Benchmarks

Write benchmarks as sub-benchmarks (`b.Run` per variant) so each variant gets its own name in the output — that name is what comparison tooling diffs. For Go 1.24+, use `b.Loop()` rather than a `b.N` loop.

→ See [Benchmarks in a Test Suite](./references/benchmarks.md) for the code shape and size-parameterized examples.

→ See `amoniac/skills-golang@golang-benchmark` skill for measurement methodology: `benchstat`, profiling from benchmarks, and CI regression detection.

## Go 1.26+: test artifacts

When a test, benchmark, or fuzz target needs to persist files for inspection, use `ArtifactDir()` instead of ad-hoc paths or repo-local output.

```go
func TestRenderGoldenArtifact(t *testing.T) {
    dir := t.ArtifactDir()

    out := filepath.Join(dir, "rendered.json")
    if err := os.WriteFile(out, renderedBytes, 0o644); err != nil {
        t.Fatal(err)
    }

    t.Logf("artifact written: %s", out)
}
```

Available on `*testing.T`, `*testing.B`, and `*testing.F` in Go 1.26+.

### Go 1.27+: `stdversion` runs automatically

`go test` now invokes the `stdversion` vet check by default, flagging any use of an API newer than the module's `go` directive. A CI failure from this check means either the `go` directive needs bumping or the code needs to stop using the newer API — it is not a check to silence.

## Parallel Tests

Tests that own their resources can run in parallel. Plain `testing` and testify tests call `t.Parallel()`; a Ginkgo suite does not, because `ginkgo -p` distributes the specs across worker processes, each with its own memory.

```go
func TestParallelOperations(t *testing.T) {
    tests := []struct {
        name string
        data []byte
    }{
        {"small data", make([]byte, 1024)},
        {"medium data", make([]byte, 1024*1024)},
    }

    for _, tt := range tests {
        t.Run(tt.name, func(t *testing.T) {
            t.Parallel()
            is := assert.New(t)

            result := Process(tt.data)
            is.NotNil(result)
        })
    }
}
```

## Fuzzing

Use fuzzing to find edge cases and bugs:

```go
func FuzzReverse(f *testing.F) {
    f.Add("hello")
    f.Add("")
    f.Add("a")

    f.Fuzz(func(t *testing.T, input string) {
        reversed := Reverse(input)
        doubleReversed := Reverse(reversed)
        if input != doubleReversed {
            t.Errorf("Reverse(Reverse(%q)) = %q, want %q", input, doubleReversed, input)
        }
    })
}
```

## Examples as Documentation

`ExampleXxx` functions are executable documentation: `go test` compares their stdout to the `// Output:` comment, so a drifting example fails the build instead of misleading readers.

→ See [Examples as Documentation](./references/examples.md) for naming rules, `Unordered output`, and placement.

## Code Coverage

Generate a profile with `go test -coverprofile=coverage.out ./...`, then read the uncovered lines with `go tool cover -html=coverage.out`. Coverage locates untested paths; it does not measure assertion quality, so treat a percentage as a gap finder rather than a target.

→ See [Code Coverage](./references/coverage.md) for coverage modes, `-coverpkg`, and reporting pitfalls.

## Mutation Testing

Check the tests with `gooze`: it changes one small thing in the source and runs the tests of the package, and a mutant that no test fails on has survived. Run it on the package under work, with `--diff HEAD` before a commit and with `--diff main` before a pull request. Kill a survivor with a test of behavior through the public entry point — never by fitting the code or an existing test to the tool.

→ Read [Mutation Testing](./references/mutation-testing.md) before a mutation run or before fixing a survivor: commands, statuses, the rules for a survivor, `//gooze:ignore`, and a Make target.

## Integration Tests

Drive the package through its public entry point against the real dependency: a container (docker-compose, testcontainers) or a server in the test process. Reset the data before each test and give each test its own names, so one test never reads what a different test wrote. In CI a missing dependency MUST fail the test, not skip it — a skipped suite stops running and nobody notices.

A build tag belongs only to a tier that `go test` cannot start itself:

```go
//go:build integration

package mypackage

func TestDatabaseIntegration(t *testing.T) {
    db, err := sql.Open("postgres", os.Getenv("DATABASE_URL"))
    if err != nil {
        t.Fatal(err)
    }
    defer db.Close()

    // Test real database operations
}
```

Run that tier separately:

```bash
go test -tags=integration ./...
```

For Docker Compose fixtures, SQL schemas, and integration test suites, see [Integration Testing](./references/integration-testing.md).

## Mocks and Fakes

First try to cause the failure for real — cancel the subscription, close the connection, stop the container — and assert on how the code reacts. Use a mock or a fake only for a failure that cannot be caused reliably, and for a third-party API (`httpmock`, record and replay). Never mock the project's own code, because the test then checks the mock. For a side effect such as mail, give the boundary an interface with a second real implementation that writes each message to a file, and assert on the file.

For that pattern, test fixtures and time mocking, see [Fakes, Test Fixtures and Time Mocking](./references/mocking.md).

## Enforce with Linters

Many test best practices are enforced automatically by linters: `thelper`, `paralleltest`, `testifylint`. See the `amoniac/skills-golang@golang-lint` skill for configuration and usage.

## Cross-References

- → See `amoniac/skills-golang@golang-stretchr-testify` skill for detailed testify API (assert, require, mock, suite)
- → See `amoniac/skills-golang@golang-database` skill (testing.md) for database integration test patterns
- → See `amoniac/skills-golang@golang-concurrency` skill for goroutine leak detection with goleak
- → See `amoniac/skills-golang@golang-continuous-integration` skill for CI test configuration and GitHub Actions workflows
- → See `amoniac/skills-golang@golang-lint` skill for testifylint and paralleltest configuration
- → See `amoniac/skills-golang@golang-continuous-integration` skill for automated AI-driven code review in CI using these guidelines

## Quick Reference

```bash
go test ./...                          # all tests
go test -run TestName ./...            # specific test by exact name
go test -run TestName/subtest ./...    # subtests within a test
go test -run 'Test(Add|Sub)' ./...     # multiple tests (regexp OR)
go test -run 'Test[A-Z]' ./...         # tests starting with capital letter
go test -run 'TestUser.*' ./...        # tests matching prefix
go test -run '.*Validation.*' ./...    # tests containing substring
go test -run TestName/. ./...          # all subtests of TestName
go test -run '/(unit|integration)' ./... # filter by subtest name
go test -race ./...                    # race detection
go test -cover ./...                   # coverage summary
go test -bench=. -benchmem ./...       # benchmarks
go test -fuzz=FuzzName ./...           # fuzzing
```

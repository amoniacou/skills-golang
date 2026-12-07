# Golang skills — full catalog by category

37 skills. Skills marked ⭐️ are recommended for all Go projects. Skills marked ⚙️ can be superseded by a company-specific skill.

---

## Table of Contents

- [Code Quality](#code-quality)
  - [`amoniac/skills-golang@golang-code-style` ⭐️ ⚙️](#amoniacskills-golanggolang-code-style-%EF%B8%8F-%EF%B8%8F)
  - [`amoniac/skills-golang@golang-documentation` ⭐️ ⚙️](#amoniacskills-golanggolang-documentation-%EF%B8%8F-%EF%B8%8F)
  - [`amoniac/skills-golang@golang-error-handling` ⭐️ ⚙️](#amoniacskills-golanggolang-error-handling-%EF%B8%8F-%EF%B8%8F)
  - [`amoniac/skills-golang@golang-lint`](#amoniacskills-golanggolang-lint)
  - [`amoniac/skills-golang@golang-naming` ⭐️ ⚙️](#amoniacskills-golanggolang-naming-%EF%B8%8F-%EF%B8%8F)
  - [`amoniac/skills-golang@golang-safety` ⭐️](#amoniacskills-golanggolang-safety-%EF%B8%8F)
  - [`amoniac/skills-golang@golang-security` ⭐️ 🧠](#amoniacskills-golanggolang-security-%EF%B8%8F-)
  - [`amoniac/skills-golang@golang-structs-interfaces` ⚙️](#amoniacskills-golanggolang-structs-interfaces-%EF%B8%8F)
- [Architecture & Design](#architecture--design)
  - [`amoniac/skills-golang@golang-concurrency` ⚙️](#amoniacskills-golanggolang-concurrency-%EF%B8%8F)
  - [`amoniac/skills-golang@golang-context` ⚙️](#amoniacskills-golanggolang-context-%EF%B8%8F)
  - [`amoniac/skills-golang@golang-data-structures` ⭐️](#amoniacskills-golanggolang-data-structures-%EF%B8%8F)
  - [`amoniac/skills-golang@golang-database` ⭐️ ⚙️](#amoniacskills-golanggolang-database-%EF%B8%8F-%EF%B8%8F)
  - [`amoniac/skills-golang@golang-dependency-injection` ⚙️](#amoniacskills-golanggolang-dependency-injection-%EF%B8%8F)
  - [`amoniac/skills-golang@golang-design-patterns` ⭐️ ⚙️](#amoniacskills-golanggolang-design-patterns-%EF%B8%8F-%EF%B8%8F)
  - [`amoniac/skills-golang@golang-modernize` ⭐️](#amoniacskills-golanggolang-modernize-%EF%B8%8F)
- [QA & Performance](#qa--performance)
  - [`amoniac/skills-golang@golang-benchmark` 🧠](#amoniacskills-golanggolang-benchmark-)
  - [`amoniac/skills-golang@golang-observability` ⚙️](#amoniacskills-golanggolang-observability-%EF%B8%8F)
  - [`amoniac/skills-golang@golang-performance` 🧠](#amoniacskills-golanggolang-performance-)
  - [`amoniac/skills-golang@golang-testing` ⭐️ 🧠 ⚙️](#amoniacskills-golanggolang-testing-%EF%B8%8F--%EF%B8%8F)
  - [`amoniac/skills-golang@golang-troubleshooting` ⭐️ 🧠](#amoniacskills-golanggolang-troubleshooting-%EF%B8%8F-)
- [Project Setup](#project-setup)
  - [`amoniac/skills-golang@golang-cli`](#amoniacskills-golanggolang-cli)
  - [`amoniac/skills-golang@golang-continuous-integration`](#amoniacskills-golanggolang-continuous-integration)
  - [`amoniac/skills-golang@golang-dependency-management`](#amoniacskills-golanggolang-dependency-management)
  - [`amoniac/skills-golang@golang-pkg-go-dev`](#amoniacskills-golanggolang-pkg-go-dev)
  - [`amoniac/skills-golang@golang-popular-libraries`](#amoniacskills-golanggolang-popular-libraries)
  - [`amoniac/skills-golang@golang-project-layout`](#amoniacskills-golanggolang-project-layout)
  - [`amoniac/skills-golang@golang-stay-updated`](#amoniacskills-golanggolang-stay-updated)
- [APIs](#apis)
  - [`amoniac/skills-golang@golang-graphql`](#amoniacskills-golanggolang-graphql)
  - [`amoniac/skills-golang@golang-grpc`](#amoniacskills-golanggolang-grpc)
  - [`amoniac/skills-golang@golang-swagger`](#amoniacskills-golanggolang-swagger)
- [Dependency Injection](#dependency-injection)
  - [`amoniac/skills-golang@golang-dependency-injection` ⚙️](#amoniacskills-golanggolang-dependency-injection-%EF%B8%8F-1)
  - [`amoniac/skills-golang@golang-google-wire`](#amoniacskills-golanggolang-google-wire)
  - [`amoniac/skills-golang@golang-uber-dig`](#amoniacskills-golanggolang-uber-dig)
  - [`amoniac/skills-golang@golang-uber-fx`](#amoniacskills-golanggolang-uber-fx)
- [Frameworks](#frameworks)
  - [`amoniac/skills-golang@golang-spf13-cobra`](#amoniacskills-golanggolang-spf13-cobra)
  - [`amoniac/skills-golang@golang-spf13-viper`](#amoniacskills-golanggolang-spf13-viper)
- [Testing](#testing)
  - [`amoniac/skills-golang@golang-stretchr-testify`](#amoniacskills-golanggolang-stretchr-testify)
  - [`amoniac/skills-golang@golang-testing` ⭐️ 🧠 ⚙️](#amoniacskills-golanggolang-testing-%EF%B8%8F--%EF%B8%8F-1)

## Code Quality

### `amoniac/skills-golang@golang-code-style` ⭐️ ⚙️

Golang code formatting, conventions, and project-level style consistency — gofmt, goimports, line length, var declarations, blank lines, comment heuristics.

Use when: the user asks about formatting rules, style review, or project coding standards. Not for naming conventions (→ `golang-naming`), linter configuration (→ `golang-lint`), or doc comments (→ `golang-documentation`).

---

### `amoniac/skills-golang@golang-documentation` ⭐️ ⚙️

Golang documentation standards — package docs, godoc conventions, example functions, README structure, CHANGELOG, llms.txt, API reference generation.

Use when: writing or reviewing Go doc comments, README files, or API reference. Not for code comments that explain logic (→ `golang-code-style`).

---

### `amoniac/skills-golang@golang-error-handling` ⭐️ ⚙️

Golang error handling best practices — error creation, wrapping with fmt.Errorf and errors.Is/As, sentinel errors, custom error types, panic recovery.

Use when: writing or reviewing error propagation, wrapping, logging, or recovery patterns. For preventing panics → `golang-safety`.

---

### `amoniac/skills-golang@golang-lint`

Golang linting — golangci-lint configuration, presets, custom rules, CI integration, nolint suppressions, linter selection and output interpretation.

Use when: setting up or tuning golangci-lint, interpreting lint failures, or deciding which linters to enable. For style conventions not enforced by linters → `golang-code-style`.

---

### `amoniac/skills-golang@golang-naming` ⭐️ ⚙️

Golang naming conventions across all identifier types — packages, constructors, structs, interfaces, constants, errors, receivers, acronyms, test functions. Covers MixedCaps rules, Get-prefix, and utils/helpers anti-patterns.

Use when: naming a new type, function, package, or constant. Not for broader formatting (→ `golang-code-style`).

---

### `amoniac/skills-golang@golang-safety` ⭐️

Defensive Golang coding — prevents panics, silent data corruption, and runtime bugs. Nil safety, append aliasing, map concurrent access, float comparison, zero-value design, numeric overflow.

Use when: writing or reviewing code that could silently produce wrong results or panic. Not for external threats (→ `golang-security`) or error handling idioms (→ `golang-error-handling`).

---

### `amoniac/skills-golang@golang-security` ⭐️ 🧠

Golang security best practices — injection prevention (SQL, command, XSS), cryptography, filesystem/network safety, secrets management, cookie security, tool configuration. Audit and review modes.

Use when: auditing a codebase for vulnerabilities, writing security-sensitive code, or reviewing auth/crypto/secrets handling. Not for runtime correctness bugs (→ `golang-safety`).

---

### `amoniac/skills-golang@golang-structs-interfaces` ⚙️

Golang struct and interface design — composition, embedding, type assertions, interface segregation, struct tags (JSON/YAML/DB), pointer vs value receivers.

Use when: designing types, choosing between value vs pointer receivers, writing struct tags, or working with interface hierarchies. For architectural patterns that use interfaces → `golang-design-patterns`.

---

## Architecture & Design

### `amoniac/skills-golang@golang-concurrency` ⚙️

Golang concurrency patterns — goroutines, channels, sync primitives, context cancellation, worker pools, fan-out/fan-in, pipelines, errgroup.

Use when: writing concurrent code, coordinating goroutines, or reviewing for race conditions. For context propagation specifically → `golang-context`. When cancelling goroutines via context — load both.

---

### `amoniac/skills-golang@golang-context` ⚙️

Idiomatic context.Context usage — creation, cancellation, timeouts, values, propagation patterns, WithoutCancel, common anti-patterns.

Use when: propagating deadlines and cancellation signals, or passing request-scoped values. Not for code that merely accepts ctx as first parameter.

---

### `amoniac/skills-golang@golang-data-structures` ⭐️

Golang data structures internals and usage — slices (capacity growth, append aliasing), maps, channels, sync primitives, container/\*, generic collections, and when to use each.

Use when: choosing a data structure, understanding slice/map performance characteristics, or using container/list, container/heap, or ring.

---

### `amoniac/skills-golang@golang-database` ⭐️ ⚙️

Golang database access patterns — parameter binding, connection pooling, transactions, migrations, sqlboiler/sqlc code generation, query builders.

Use when: writing SQL queries, designing repository patterns, or configuring database connections. For security aspects of queries (injection) → also consult `golang-security`.

---

### `amoniac/skills-golang@golang-dependency-injection` ⚙️

Dependency injection patterns in Golang — constructor injection, interface-based DI, wire/dig/fx comparison, and when DI is worth the complexity.

Use when: deciding whether to use DI, designing constructor signatures, or comparing DI libraries. For a specific DI library → `golang-google-wire`, `golang-uber-dig`, or `golang-uber-fx`.

---

### `amoniac/skills-golang@golang-design-patterns` ⭐️ ⚙️

Idiomatic Golang design patterns — functional options, constructors, builder pattern, middleware chains, circuit breaker, and architecture guides.

Use when: choosing architectural patterns, designing APIs, or implementing resilience patterns. For type-level design (embedding, receivers) → `golang-structs-interfaces`.

---

### `amoniac/skills-golang@golang-modernize` ⭐️

Modernize Golang code using recent language features — range-over-int, min/max builtins, iterators, slices/maps/cmp/slog stdlib packages, testing patterns (t.Context, b.Loop, synctest), and tooling upgrades.

Use when: upgrading a codebase to a newer Go version or replacing pre-generics patterns. Not for lint rule enforcement (→ `golang-lint`).

---

## QA & Performance

### `amoniac/skills-golang@golang-benchmark` 🧠

Golang benchmarking, profiling, and performance measurement — pprof, trace, CPU/memory/block profiles, flame graphs, benchstat, CI regression detection, continuous profiling.

Use when: measuring performance, capturing profiles, comparing benchmark runs, or setting up CI regression detection. For applying optimization patterns → `golang-performance`. For debugging a crash → `golang-troubleshooting`.

---

### `amoniac/skills-golang@golang-observability` ⚙️

Golang production observability — structured logging (slog), Prometheus metrics, OpenTelemetry tracing, pprof profiling endpoints, alerting, Grafana dashboards.

Use when: instrumenting a service for production monitoring. Not for temporary deep-dive investigation (→ `golang-benchmark`, `golang-performance`).

---

### `amoniac/skills-golang@golang-performance` 🧠

Golang performance optimization — allocation reduction, CPU efficiency, memory layout, GC tuning, pooling, caching, hot-path optimization.

Use when: applying optimization patterns after profiling. Not for measurement methodology (→ `golang-benchmark`) or debugging workflow (→ `golang-troubleshooting`).

---

### `amoniac/skills-golang@golang-testing` ⭐️ 🧠 ⚙️

Production-ready Golang tests — table-driven tests, fuzzing, fixtures, goroutine leak detection (goleak), snapshot testing, code coverage, integration tests, parallel tests.

Use when: writing or reviewing tests. For testify-specific APIs → `golang-stretchr-testify`. For measurement methodology → `golang-benchmark`.

---

### `amoniac/skills-golang@golang-troubleshooting` ⭐️ 🧠

Systematic Golang debugging — common pitfalls, test-driven debugging, pprof capture, Delve debugger, race detection, GODEBUG tracing, production debugging.

Use when: debugging a panic, unexpected output, or hard-to-reproduce bug. Not for interpreting profiles (→ `golang-benchmark`) or applying optimization patterns (→ `golang-performance`).

---

## Project Setup

### `amoniac/skills-golang@golang-cli`

Golang CLI application development — project layout, exit codes, signal handling, I/O patterns, argument parsing, terminal UX.

Use when: building a CLI tool from scratch. For cobra-specific APIs → `golang-spf13-cobra`. For viper configuration → `golang-spf13-viper`.

---

### `amoniac/skills-golang@golang-continuous-integration`

CI/CD pipeline configuration for Golang projects using GitHub Actions — build, test, lint, and release workflows.

Use when: setting up or improving a CI pipeline for a Go project.

---

### `amoniac/skills-golang@golang-dependency-management`

Golang module dependency strategies — go.mod conventions, versioning, replace directives, tool dependencies, and multi-module workspaces.

Use when: managing go.mod, dealing with replace directives, or structuring a multi-module repo.

---

### `amoniac/skills-golang@golang-pkg-go-dev`

Golang package and module exploration via `godig`, a pkg.go.dev API client (CLI + MCP server) — docs, symbols, versions, importers, licenses, and known vulnerabilities.

Use when: looking up a module's available versions, CVEs, docs/symbols, or who imports it, or searching pkg.go.dev. For upgrading deps → `golang-dependency-management`; for choosing a library → `golang-popular-libraries`.

---

### `amoniac/skills-golang@golang-popular-libraries`

Curated recommendations for production-ready Golang libraries — when the stdlib is enough vs when to reach for a package.

Use when: choosing a library for a new concern (HTTP, logging, testing, etc.). For deep guidance on a specific library → use the library-specific skill.

---

### `amoniac/skills-golang@golang-project-layout`

Golang project structure and workspace setup — cmd/internal/pkg conventions, monorepo layout, CLI project structure, and when to keep things flat.

Use when: starting a new project or restructuring an existing one. For architectural patterns within the project → `golang-design-patterns`.

---

### `amoniac/skills-golang@golang-stay-updated`

Resources to stay current with Golang — official channels, community hubs, key people to follow, learning resources.

Use when: looking for ways to track Go releases, proposals, and community news.

---

## APIs

### `amoniac/skills-golang@golang-graphql`

GraphQL API development in Golang using gqlgen/graphql-go — schema definition, resolvers, subscriptions, dataloader, federation.

Use when: building a GraphQL API in Go.

---

### `amoniac/skills-golang@golang-grpc`

gRPC in Golang — protobuf organization, service definitions, streaming, interceptors, error codes, code generation workflow.

Use when: building or consuming a gRPC service. For OpenAPI/REST documentation → `golang-swagger`.

---

### `amoniac/skills-golang@golang-swagger`

OpenAPI/Swagger docs with swaggo/swag — annotation comments, code generation, framework integrations (gin, echo, fiber, chi), security definitions.

Use when: generating OpenAPI documentation from Go code annotations.

---

## Dependency Injection

### `amoniac/skills-golang@golang-dependency-injection` ⚙️

See "Architecture & Design" section above.

---

### `amoniac/skills-golang@golang-google-wire`

Compile-time dependency injection with google/wire — provider sets, injector generation, wire.Build, and structured DI patterns.

Use when: the codebase imports `github.com/google/wire` or the team has chosen compile-time DI. For runtime DI with reflection → `golang-uber-dig`.

---

### `amoniac/skills-golang@golang-uber-dig`

Reflection-based DI with uber-go/dig — Provide/Invoke, dig.In/dig.Out, named values, value groups, optional dependencies, Decorate.

Use when: the codebase imports `go.uber.org/dig`. For higher-level lifecycle and modules → `golang-uber-fx`.

---

### `amoniac/skills-golang@golang-uber-fx`

Application framework with uber-go/fx — fx.New, fx.Provide/Invoke, fx.Module, lifecycle hooks, fx.Annotate, fx.Decorate, signal-aware Run.

Use when: the codebase imports `go.uber.org/fx`. For raw DI without lifecycle → `golang-uber-dig`.

---

## Frameworks

### `amoniac/skills-golang@golang-spf13-cobra`

CLI command trees with spf13/cobra — command hierarchy, RunE hooks, flag management, shell completion, usage templates, testing with SetArgs.

Use when: the codebase imports `github.com/spf13/cobra`. For configuration layering → `golang-spf13-viper`. For general CLI architecture → `golang-cli`.

---

### `amoniac/skills-golang@golang-spf13-viper`

Layered configuration with spf13/viper — flag > env > file > KV > default precedence, BindPFlag, hot reload, test isolation, remote KV integration.

Use when: the codebase imports `github.com/spf13/viper`. For CLI command structure → `golang-spf13-cobra`. For general CLI architecture → `golang-cli`.

---

## Testing

### `amoniac/skills-golang@golang-stretchr-testify`

Testing with stretchr/testify — assert, require, mock, and suite packages. Assertions, mock expectations, argument matchers, suite lifecycle, custom matchers.

Use when: the codebase imports `github.com/stretchr/testify`. For test architecture and strategy → `golang-testing`.

---

### `amoniac/skills-golang@golang-testing` ⭐️ 🧠 ⚙️

See "QA & Performance" section above.

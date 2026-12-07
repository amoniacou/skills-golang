# Goroutine Leak Detection

A test of concurrent code checks that no goroutine stays alive after it. Use `goleak` with the standard `testing` package and with testify, and `gleak` in a Ginkgo suite.

## goleak

Use `go.uber.org/goleak` to check all tests of a package in `TestMain`:

```go
import (
    "testing"
    "go.uber.org/goleak"
)

func TestMain(m *testing.M) {
    goleak.VerifyTestMain(m)
}
```

To exclude specific goroutine stacks (for known leaks or library goroutines):

```go
func TestMain(m *testing.M) {
    goleak.VerifyTestMain(m,
        goleak.IgnoreCurrent(),
    )
}
```

Or per-test:

```go
func TestWorkerPool(t *testing.T) {
    defer goleak.VerifyNone(t)
    // ... test code ...
}
```

## gleak in a Ginkgo Suite

Use the `gleak` package of Gomega: take a snapshot before each spec and compare after it.

```go
import "github.com/onsi/gomega/gleak"

var _ = Describe("WorkerPool", func() {
    var before []gleak.Goroutine

    BeforeEach(func() {
        before = gleak.Goroutines()
    })

    AfterEach(func() {
        Eventually(gleak.Goroutines).ShouldNot(gleak.HaveLeaked(before))
    })
})
```

- Pass `gleak.Goroutines` to `Eventually` without the call, so that goroutines that are stopping get time to end.
- With `ginkgo -p`, call `gleak.IgnoreGinkgoParallelClient()` in `BeforeSuite`.
- Exclude the background goroutines of a dependency with `gleak.IgnoringTopFunction` or `gleak.IgnoringInBacktrace`.

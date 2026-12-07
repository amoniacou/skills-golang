# Fakes, Test Fixtures and Time Mocking

Use a mock only for a failure that the real dependency cannot produce on demand, and for a third-party API — test a database, a broker and the project's own code for real. For the testify/mock API, see the `amoniac/skills-golang@golang-stretchr-testify` skill.

## Table of Contents

- [A Second Implementation for a Side Effect](#a-second-implementation-for-a-side-effect)
- [Test Fixtures](#test-fixtures)
- [Time Mocking](#time-mocking)

## A Second Implementation for a Side Effect

A boundary that only produces a side effect — mail, SMS, a notification — gets an interface with two real implementations: the production one, and one that writes each message to a file. The test passes the file implementation and asserts on what it wrote, so it needs no expectation API and does not break when the call order changes. The file implementation is ordinary code, and local development can use it too.

```go
type Mailer interface {
    Send(ctx context.Context, msg Message) error
}

type FileMailer struct {
    Dir string
}

func (m FileMailer) Send(_ context.Context, msg Message) error {
    name := filepath.Join(m.Dir, msg.To+".eml")
    return os.WriteFile(name, []byte(msg.Subject+"\n\n"+msg.Body), 0o600)
}
```

```go
func TestRegister_SendsWelcomeMail(t *testing.T) {
    dir := t.TempDir()
    svc := NewUserService(FileMailer{Dir: dir})

    require.NoError(t, svc.Register(t.Context(), "jane@example.com"))

    mail, err := os.ReadFile(filepath.Join(dir, "jane@example.com.eml"))
    require.NoError(t, err)
    require.Contains(t, string(mail), "Welcome")
}
```

## Test Fixtures

Create reusable test data in a separate package or file:

```go
package fixtures

import "time"

var (
    DefaultUser = &User{
        ID:        "user-123",
        Name:      "Jane Doe",
        Email:     "jane@example.com",
        CreatedAt: time.Date(2024, 1, 1, 0, 0, 0, 0, time.UTC),
    }

    AdminUser = &User{
        ID:        "admin-1",
        Name:      "Admin User",
        Email:     "admin@example.com",
        Role:      "admin",
        CreatedAt: time.Date(2024, 1, 1, 0, 0, 0, 0, time.UTC),
    }
)

func NewUser(name, email string) *User {
    return &User{
        ID:        "user-" + uuid.New().String(),
        Name:      name,
        Email:     email,
        CreatedAt: time.Now(),
    }
}
```

## Time Mocking

Use `clockwork` to test time-dependent code without `time.Sleep()`:

```go
import (
    "testing"
    "time"
    "github.com/jonboulle/clockwork"
    "github.com/stretchr/testify/assert"
)

func TestScheduler_AddJob(t *testing.T) {
    is := assert.New(t)

    fakeClock := clockwork.NewFakeClock()
    scheduler := NewScheduler(fakeClock)

    job := &Job{ID: "1", RunAt: time.Now().Add(1 * time.Hour)}
    scheduler.AddJob(job)

    is.Equal(1, scheduler.PendingCount())

    // Advance fake time
    fakeClock.Advance(2 * time.Hour)

    is.Equal(0, scheduler.PendingCount())
}
```

Install clockwork:

```bash
go get github.com/jonboulle/clockwork
```

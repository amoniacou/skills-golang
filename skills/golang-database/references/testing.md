# Testing Database Code

## Table of Contents

- [Integration Tests](#integration-tests)
  - [Test database with testcontainers-go](#test-database-with-testcontainers-go)
- [Error Paths with sqlmock](#error-paths-with-sqlmock)
- [What to Test](#what-to-test)

## Integration Tests

Integration tests run against a real database, and plain `go test ./...` runs them: the suite starts the database with testcontainers-go, or reads `TEST_DATABASE_URL` of a database that docker-compose started. Do not hide them behind a build tag — a tag is for a tier that `go test` cannot start itself, and a test that needs a tag stops running without notice.

```go
package repository_test

import (
    "testing"
    "github.com/stretchr/testify/suite"
)

type UserRepoSuite struct {
    suite.Suite
    db *sqlx.DB
    tx *sqlx.Tx
}

func (s *UserRepoSuite) SetupSuite() {
    dsn := os.Getenv("TEST_DATABASE_URL") // e.g., postgres://test:test@localhost:5432/testdb?sslmode=disable
    db, err := sqlx.Connect("postgres", dsn)
    s.Require().NoError(err)
    s.db = db
    // Run migrations here if needed
}

func (s *UserRepoSuite) TearDownSuite() {
    s.db.Close()
}

func (s *UserRepoSuite) SetupTest() {
    tx, err := s.db.Beginx()
    s.Require().NoError(err)
    s.tx = tx
}

func (s *UserRepoSuite) TearDownTest() {
    s.tx.Rollback() // rolls back all changes — each test starts clean
}

func (s *UserRepoSuite) TestCreateAndGet() {
    repo := NewUserRepository(s.tx)
    user := &User{Name: "Alice", Email: "alice@example.com"}

    err := repo.Create(context.Background(), user)
    s.Require().NoError(err)
    s.NotZero(user.ID)

    got, err := repo.GetByID(context.Background(), user.ID)
    s.Require().NoError(err)
    s.Equal("Alice", got.Name)
}

func TestUserRepoSuite(t *testing.T) {
    suite.Run(t, new(UserRepoSuite))
}
```

Run them:

```bash
go test -v ./internal/repository/...
```

### Test database with testcontainers-go

For CI environments without a pre-existing database:

```go
func (s *UserRepoSuite) SetupSuite() {
    ctx := context.Background()
    container, err := postgres.Run(ctx, "postgres:16-alpine",
        postgres.WithDatabase("testdb"),
        postgres.WithUsername("test"),
        postgres.WithPassword("test"),
        testcontainers.WithWaitStrategy(
            wait.ForLog("database system is ready to accept connections").
                WithOccurrence(2).
                WithStartupTimeout(30*time.Second),
        ),
    )
    s.Require().NoError(err)
    s.container = container

    connStr, err := container.ConnectionString(ctx, "sslmode=disable")
    s.Require().NoError(err)
    s.db, err = sqlx.Connect("postgres", connStr)
    s.Require().NoError(err)
}
```

## Error Paths with sqlmock

Use [DATA-DOG/go-sqlmock](https://github.com/DATA-DOG/go-sqlmock) only for an error that a real database does not produce on demand: a lost connection, a deadlock, a timeout. It does not check that the SQL is correct for the schema, so "not found" and constraint violations belong to the integration tests.

```go
func TestGetByID_ConnectionLost(t *testing.T) {
    db, mock, err := sqlmock.New()
    require.NoError(t, err)
    defer db.Close()

    repo := NewUserRepository(sqlx.NewDb(db, "postgres"))

    mock.ExpectQuery("SELECT").WithArgs(1).WillReturnError(sql.ErrConnDone)

    _, err = repo.GetByID(context.Background(), 1)
    require.ErrorIs(t, err, sql.ErrConnDone)
    require.NoError(t, mock.ExpectationsWereMet())
}
```

## What to Test

| What | Mock | Real database |
| --- | :-: | :-: |
| Business logic | — | ✓ |
| SQL correctness | — | ✓ |
| Not found, constraint violations | — | ✓ |
| Errors that cannot be caused for real (lost connection, deadlock, timeout) | ✓ | — |
| Transaction boundaries | — | ✓ |
| NULL handling round-trips | — | ✓ |
| Query performance | — | ✓ (with EXPLAIN) |

- Use a mock or sqlmock only for an error path that the real database cannot produce reliably — never to replace the database in a test of business logic.
- Integration tests MUST run with plain `go test ./...`, with no build tag; in CI a missing database MUST fail the suite, not skip it.
- Integration tests SHOULD use testcontainers-go for reproducible database environments in CI.
- NEVER test against production databases.

→ See `amoniac/skills-golang@golang-testing` skill for general test patterns and CI configuration.

# Mutation Testing with gooze

A mutation tool changes one small thing in the source, such as `<` to `<=`, and runs the tests: a mutant that no test fails on has survived. Coverage shows which lines ran; a mutation run shows which lines the tests check.

This file is not exhaustive. Refer to the [gooze documentation](https://gooze.dev/docs) for current flags and behavior.

## Table of Contents

- [Commands](#commands)
- [When to run](#when-to-run)
- [Read the result](#read-the-result)
- [Rules for a survivor](#rules-for-a-survivor)
- [Ignore code](#ignore-code)
- [Run environment](#run-environment)
- [Make target](#make-target)

## Commands

Run a pinned version through `go run gooze.dev/pkg/gooze@v1.6.1`, so each developer and CI use the same mutagens — a new mutagen version tests each cached result again.

| Command | Result |
| --- | --- |
| `gooze run --estimate ./...` | Lists files and mutant counts, runs no test |
| `gooze run ./internal/store/...` | Mutates one package tree |
| `gooze run --diff HEAD ./...` | Mutates only the lines not committed yet, untracked `.go` files included |
| `gooze run --diff main ./...` | Mutates each line changed since the branch left `main`, committed or not |
| `gooze run --run '^Reconcile$' ./internal/store` | Mutates only the functions that match the regular expression |
| `gooze run -p 8 --mutation-timeout 180 ./...` | 8 workers (default `1`), 180 seconds for the tests of one mutant (default `120`) |
| `gooze run -x 'zz_generated\.' -x '_fake\.go$' ./...` | Skips files by regular expression |
| `gooze run -o logs/mutation --log-output logs/mutation.log ./...` | Writes the reports and the log outside `.gooze-reports` and `.gooze.log` |
| `gooze report view` | Score for each file, then each mutant that counts against the score |
| `gooze report view -o logs/mutation --by-line ./internal/store/...` | Survivors of one package tree, one entry for each line |

## When to run

| Moment | Scope |
| --- | --- |
| While writing the tests of a package | That package: `gooze run ./internal/store` |
| Before a commit | `--diff HEAD` |
| Before a pull request | `--diff main` |

Do not run the whole tree for each change — each mutant runs the full test suite of its package, so the run takes too long to be a habit.

## Read the result

| Status | Meaning | Action |
| --- | --- | --- |
| `killed` | A test failed with the mutant | None |
| `survived` | All tests passed with the mutant | Add a test that fails when the mutant is applied |
| `timeout` | The tests did not finish in `--mutation-timeout` | Counts against the score — a test that hangs instead of failing notices nothing |
| `not covered` | No test ran the line (needs `--coverage-profile`) | Write the missing test |
| `error` | The mutant did not compile | None; it is not counted as killed |

Only the tests of the package that owns the file run for a mutant, so a test in a different package kills nothing. Write the test in the same directory; an external test package (`package store_test`) still counts and reaches the package only through its exported API.

## Rules for a survivor

- **Kill it with a test of behavior through the public entry point** — a test that reads an unexported detail only to kill the mutant breaks at the next refactor and proves nothing to a caller.
- **Do not fit the code to the tool** — rewriting a line into a form that gooze does not mutate, or deleting the branch, raises the score and removes no risk.
- **Do not make an existing test weaker or broader to change the score** — a survivor is a fact about the tests, and the fix is one more check of behavior.
- **Report an equivalent mutant, do not chase it** — when the mutant cannot change behavior, no test can kill it, so tell the developer and mark the line (see below).
- **Fix a timeout in the test, not in the timeout value** — a test that polls until the answer changes turns a mutant into a timeout; wait for the event with a deadline instead.
- **Keep a survivor outside the change out of the change** — a changed `x_test.go` puts all of `x.go` in the scope of a `--diff` run, so report the old survivors to the developer instead of widening the diff.

## Ignore code

Ignore as little as possible, because the tests are never checked against an ignored line.

| Scope | How |
| --- | --- |
| Generated files, fakes, mocks | `-x REGEX`, or `paths.exclude` in `gooze.yaml` |
| A file | `//gooze:ignore` above the `package` clause |
| A function | `//gooze:ignore` on the function |
| A line | `//gooze:ignore` at the end of the line, or on the comment line directly above it |

Name the mutagen and give the reason in the same comment, so a reviewer can check the claim:

```go
if ready == nil || obj.ObservedGeneration() < obj.GetGeneration() { //gooze:ignore comparison an observed generation never exceeds the generation it observed
```

## Run environment

- **gooze never changes the source files** — the default `overlay` workspace builds each mutant through `go test -overlay`. Use `--workspace deep-copy` when the tests build or run the code in a separate process, read the `.go` files, or write files next to themselves, because those tests do not see an overlay and the mutant looks survived.
- **The tests must pass before the run** — when the tests of a package fail without a mutant, gooze skips its mutants and exits with code `7`.
- **Set `TMPDIR` to a directory of the run and delete it at the end** — not the shared `/tmp`, not a RAM-backed runtime directory that test binaries fill, and not a path inside a repository, where `git` in a test's temporary directory finds the repository above it.
- **Kill the processes that a mutant leaves** — a mutant that crashes or times out never reaches the teardown of its suite, so its API server, database or container outlives it. For envtest, add `pkill -KILL -f "$(MUTATION_RUN)/k8s_test_framewor[k]"` to the `trap` of the Make target below; the bracket stops the pattern from matching the shell that runs it.

## Make target

```make
GOOZE = go run gooze.dev/pkg/gooze@v1.6.1
MUTATION_RUN = $(HOME)/.cache/myapp-mutation
BASE ?= HEAD

mutation:
	@[ -n "$(PKG)$(CHANGED)" ] || { echo "PKG or CHANGED=1 is required"; exit 1; }
	rm -rf $(MUTATION_RUN)
	mkdir -m 700 -p $(MUTATION_RUN) logs/mutation
	trap 'rm -rf $(MUTATION_RUN)' EXIT; \
	TMPDIR=$(MUTATION_RUN) $(GOOZE) run $(if $(CHANGED),./... --diff $(BASE),$(PKG)) \
		-p $(shell nproc) --mutation-timeout 180 -x 'zz_generated\.' \
		-o logs/mutation --log-output logs/mutation.log; \
	status=$$?; \
	$(GOOZE) report view -o logs/mutation --by-line $(or $(PKG),.)/... > logs/mutation.txt; \
	exit $$status
```

| Call | Scope |
| --- | --- |
| `make mutation PKG=./internal/store` | One package |
| `make mutation CHANGED=1` | The lines not committed yet |
| `make mutation CHANGED=1 BASE=main` | Each line changed since the branch left `main` |

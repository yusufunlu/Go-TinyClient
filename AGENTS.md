# AGENTS.md: go-tinyclient

`tinyclient`: a small HTTP client library for Go (module `github.com/yusufunlu/tinyclient`). Written in 2021. Integration tests run against a containerized account-API fake via docker-compose.

Read the hub `../AGENTS.md` for shared rules. Yusuf is re-learning Go: explain idioms and design choices as you go.

## Features (from README)
Request bodies as string, `[]byte`, `io.Reader`/`io.ReadCloser`, map, slice, or struct · injectable logger (default error logger, opt-in info logger) · redirect support · client/system info in `User-Agent` · access to the underlying `*http.Request` for edge cases · SSL verification disabled by default (overridable).

## Layout
- `client.go`, `request.go`, `response.go`: the library (package `tinyclient`)
- `test/client_test.go`: unit tests (using `httptest`)
- `test/account-api_test.go`: integration tests against the account API
- `docker-compose.yml`: account API fake (third-party image) + Postgres 9.5 + Vault. Image name, DB name and DB user are required by that image, so don't rename them. `Dockerfile` and `docker-it.sh` run the tests in a container.
- `variables.env`: env for the compose stack

## Commands
```bash
go test ./...                         # unit tests (needs Go installed locally; not installed as of 2026-11)
docker compose up --build             # integration tests against the account API fake
```

## Notes for modernization (if Yusuf wants to revive it)
- `go.mod` targets **Go 1.13** with 2021-era deps (`satori/go.uuid`, `gopsutil` v3 `+incompatible`). Update to a current Go version, `google/uuid`, and `gopsutil/v3` modules.
- `io/ioutil` is deprecated: use `io` / `os`.
- **Insecure TLS by default** (`InsecureSkipVerify`) is a security smell. Prefer secure-by-default with an opt-out.
- Consider context-aware requests everywhere, typed errors, and `go vet` / `staticcheck` in CI.
- `coverage.out` and `test-results.PNG` are committed artifacts: consider git-ignoring generated files.

## Definition of done
`go build ./...` and `go test ./...` pass, the README matches behavior, and the hub `PROJECTS.md` row is updated.

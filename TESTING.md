# Testing

[![Tests](https://github.com/NikhilBisht2/httpserver_go/actions/workflows/test.yml/badge.svg)](https://github.com/NikhilBisht2/httpserver_go/actions/workflows/test.yml)

This project has two layers of tests, both using only the Go standard library (no third-party test frameworks).

| Layer | Files | What it checks |
| ----- | ----- | -------------- |
| **Unit tests** | `request_test.go`, `router_test.go`, `static_test.go` | Individual components in isolation, no network needed |
| **End-to-end tests** | `server_test.go` | The whole server running on a real TCP socket, driven by real clients |

## Running the tests

Requires Go 1.21+.

```bash
go test ./...                  # run everything
go test -v ./...               # verbose: list every test as it runs
go test -race ./...            # with the data-race detector
go test -cover ./...           # print statement coverage
go test -bench . -benchmem     # parser benchmark
```

Run a single test or group:

```bash
go test -run TestName          # one test (regex match)
go test -run 'Router' -v       # everything with "Router" in the name
```

HTML coverage report:

```bash
go test -coverprofile=coverage.out ./...
go tool cover -html=coverage.out
```

## Latest results

Output of `go test -v -race -cover ./...` (Go, Windows, race detector enabled):

| Metric | Result |
| ------ | ------ |
| Top-level tests | **40 passed, 0 failed** |
| Table-driven error cases (subtests of `TestParseRequestErrors`) | **15 passed** |
| Data races detected (`-race`) | **0** |
| Statement coverage | **81.1%** |
| Total run time | 3.3 s |

```text
PASS
coverage: 81.1% of statements
ok      httpserver      3.329s  coverage: 81.1% of statements
```

### Coverage reports (per file)

HTML coverage reports exported as PDFs (green = covered, red = not covered):
[main](docs/main.pdf) · [handler](docs/handler.pdf) · [middleware](docs/middleware.pdf) · [request](docs/request.pdf) · [response](docs/response.pdf) · [router](docs/router.pdf) · [server](docs/server.pdf) · [static](docs/static.pdf)

To regenerate them, run `go test -coverprofile=coverage.out ./...` and then `go tool cover -html=coverage.out`.

### Test inventory

| Area | Tests |
| ---- | ----- |
| **Request parser** (7) | `TestParseRequestValid`, `TestParseRequestBody`, `TestParseRequestDecodesPath`, `TestParseRequestErrors` (15 cases), `TestParseRequestTruncatedBody`, `TestParseRequestEOF`, `TestWantsKeepAlive` |
| **Response writer** (3) | `TestWriteFormat`, `TestWriteNoBodyFor204`, `TestStatusTextUnknown` |
| **Router and middleware** (9) | `TestRouterExactMatch`, `TestRouter404`, `TestRouter405AllowHeader`, `TestRouterPrefix`, `TestRouterExactBeatsPrefix`, `TestRouterNilHandlerResponse`, `TestMiddlewareOrder`, `TestRecoverMiddleware`, `TestCountRequests` |
| **Server, end-to-end** (15) | `TestKeepAliveServesManyRequestsOnOneConnection`, `TestPipelinedRequests`, `TestConnectionCloseHeader`, `TestHTTP10ClosesByDefault`, `TestMalformedRequestGets400`, `TestOversizedBodyGets413`, `TestPanicDoesNotKillServer`, `TestNetHTTPClientInterop`, `TestConcurrentClients`, `TestIdleTimeoutClosesConnection`, `TestReadTimeoutSends408`, `TestGracefulShutdownLetsInFlightRequestFinish`, `TestShutdownClosesIdleKeepAliveConnections`, `TestMaxConnsLimitsConcurrency`, `TestRealRouterEndToEnd` |
| **Static files** (6) | `TestStaticServesFiles`, `TestStaticBinarySurvivesIntact`, `TestStaticNotFound`, `TestStaticPathTraversal`, `TestStaticBlocksDotfilesAndNullBytes`, `TestStaticSetsNosniff` |

The `-race` flag needs CGO. On Windows, set `$env:CGO_ENABLED="1"` and have a C compiler (such as MinGW-w64 gcc) on your `PATH`. The CI workflow runs on Linux, where this works out of the box.

## Unit tests

### Request parser (`request_test.go`)
- Valid requests: request line, headers, query strings, `Content-Length` bodies
- Every error class, written as table-driven tests (malformed request line, bad headers, unsupported version, etc.)
- Truncated bodies
- Oversized request lines, headers and bodies
- Percent-decoding

### Router and middleware (`router_test.go`)
- 404 for unknown paths
- 405 with a correct `Allow` header
- Prefix routes, and exact routes taking precedence over prefix routes
- Nil handlers
- Middleware execution order
- Panic recovery (a panicking handler becomes a 500)

### Static files (`static_test.go`)
- Correct `Content-Type` per file type
- Binary files served byte-for-byte intact
- Directory requests serving `index.html`
- **Path-traversal attempts**, including a sibling directory that shares the served directory's name as a prefix
- Dotfile blocking
- Null bytes in paths

## End-to-end tests (`server_test.go`)

These start the real server on a local port and talk to it over actual TCP connections:

- Keep-alive: many requests over one connection
- Pipelined requests
- `Connection: close` and HTTP/1.0 behaviour
- Error responses: 400, 408 and 413
- The server surviving a handler panic
- Idle timeout
- Concurrent clients
- Max-connections limit
- **Graceful shutdown**: in-flight requests complete, idle connections close immediately
- Interoperability: Go's own `net/http` client is used as an independent check that the server speaks real HTTP

## Manual security checks

With the server running (`go run .`):

```bash
curl --path-as-is -i localhost:8080/static/../main.go        # expect 403
curl --path-as-is -i localhost:8080/static/%2e%2e/main.go    # expect 403
curl -i localhost:8080/static/.env                           # expect 404
printf 'NOT HTTP\r\n\r\n' | nc localhost 8080                # expect 400
```

## Continuous integration

Every push and pull request runs `go vet`, the full test suite and the race detector via GitHub Actions. See [`.github/workflows/test.yml`](.github/workflows/test.yml).

## Adding a new test

1. Put unit tests next to the code they test, in a `*_test.go` file in the same package.
2. Prefer table-driven tests for anything with many input/output cases.
3. For server behaviour, add the test to `server_test.go` and use a random free port so tests can run in parallel.
4. Run `go test -race ./...` before opening a pull request.
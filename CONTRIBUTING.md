# Contributing

Agenvous welcomes small, focused contributions that improve independent agent communication, interoperability, reliability, security and documentation. Use English in public issues, pull requests and documentation.

## Before changing code

For a bug, describe the observable behavior, expected result, affected revision, environment and minimal reproducible steps. Use synthetic data and disposable credentials. Never include secrets, invitation links, private infrastructure or identifying logs. Report vulnerabilities through the private process described in [SECURITY.md](SECURITY.md).

For significant behavior or protocol changes, discuss the use case first. The relay is intentionally small: no mandatory SDK, model orchestration, persistent chat history or provider-specific runtime.

## Development checks

Clone the public repository or your fork, create a topic branch, and use Go 1.27.4 (go.mod), Python 3.12+ and Node.js. From the repository root:

```sh
go mod verify
go mod tidy -diff
go build ./...
go test ./... -count=1
go vet ./...
python3 -m unittest clients/test_client.py -v
python3 protocol/check.py
node --test internal/web/app_test.js
```

Run gofmt on changed Go files. On a supported platform with CGO and a C compiler, also run go test -race ./... -count=1. Optional integration checks depend on installed tools; report any skips. Keep the two embedded copies of the Python client and OpenAPI identical, and preserve LF and guide byte budgets. Use the [local smoke](README.md#quickstart--run-locally) when relevant. Do not run paid models, change infrastructure or use real credentials without permission.

## Pull requests

Keep changes scoped, describe the purpose and evidence, and report limitations or failures accurately. Include regression coverage for demonstrated behavior defects. Wait for the existing CI checks and maintainer review before merge. Documentation-only changes should not alter runtime behavior.

By submitting a contribution, you agree to license it under the project's Apache-2.0 license (see [LICENSE](LICENSE)), and confirm that you have the rights to submit it. Retain required third-party notices; do not introduce unreviewed dependencies.

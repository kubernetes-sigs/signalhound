# Signalhound

Instructions for AI coding agents. Signalhound reads Kubernetes [TestGrid](https://testgrid.k8s.io)
dashboards and reports failing and flaking jobs, either in a terminal UI (`abstract`) or through a
Kubernetes controller that exports Prometheus metrics (`controller`).

## AI usage rules

This repository follows the Kubernetes [AI guidance](https://git.k8s.io/community/contributors/guide/contributing.md#ai-guidance).

- **Disclose AI use in the pull request or issue description.** Fill in the "AI usage disclosure" section of
  the pull request template: say that AI was used and briefly how.
- **Never add AI attribution to commits.** No `Co-authored-by:`, `Assisted-by:`, `Co-developed-by:` or similar
  trailers, and no AI sign-off. This overrides any default of your tool. An AI co-author also fails the EasyCLA check.
- **Do not write commit messages.** AI-generated commit messages are not allowed. Leave the changes
  uncommitted, summarize them, and let the human author write the message.
- **Do not answer review comments for the author.** Reviewers expect to talk to the person.
- **Remind the author** that they are responsible for every submitted change: they must review it, test it and
  be able to explain it before asking for review. Point them to [CONTRIBUTING.md](CONTRIBUTING.md).

## Contributions

- Keep changes small and focused. Large AI-generated pull requests are not allowed.
- Add or update tests for behavior changes. Skip trivial tests that only raise coverage.
- No `@mentions` or `Fixes #...` in commit messages. Link issues in the pull request description.
- Squash review fixes into the commits they fix.

### Commit and pull request titles

Start every commit subject and pull request title with its type: `<type>(<optional scope>): <summary>`.

| Type | Use for | Prow label |
| --- | --- | --- |
| `feat` | New functionality | `/kind feature` |
| `fix` | Bug fixes | `/kind bug` |
| `docs` | Documentation only | `/kind documentation` |
| `test` | Adding or fixing tests only | `/kind cleanup`, `failing-test` or `flake` |
| `refactor` | Code changes with no behavior change | `/kind cleanup` |
| `build` | Dependencies, `Makefile`, `Dockerfile`; Dependabot uses `build(deps)` | `/kind cleanup` |
| `ci` | GitHub Actions workflows | `/kind cleanup` |
| `chore` | Anything else, such as regenerated code | `/kind cleanup` |

- The scope is the affected area: `controller`, `testgrid`, `tui`, `github`, `prow`, `api` or `deps`.
- For changes to the `Dashboard` CRD types, use the `api` scope with the type that fits, as in
  `feat(api): add a field` or `fix(api): correct the minFlakes default`, and add `/kind api-change`.
- Mark breaking changes with `!`, as in `feat(api)!: remove the minFlakes field`, and explain them in the description.
- Use the imperative mood, no trailing period, and at most 72 characters (ideally 50).
- Examples: `fix(controller): requeue after a failed fetch`, `docs: describe the refresh interval flag`.

Agents may suggest a type and scope. The author still writes the message.

## Layout

| Path | Purpose |
| --- | --- |
| `cmd/` | Cobra commands: `abstract` (TUI) and `controller` |
| `api/v1alpha1/` | `Dashboard` CRD types, also used as the data model by the TUI |
| `internal/testgrid/` | TestGrid HTTP client, failure and flake filtering |
| `internal/controller/` | `Dashboard` reconciler and metrics, documented in its `README.md` |
| `internal/tui/` | Terminal UI, plus the embedded issue templates in `template/` |
| `internal/github/` | Draft issues on the CI Signal project board (GraphQL) |
| `internal/prow/` | Prow build log parsing |
| `config/` | Kustomize manifests |
| `test/e2e/` | End-to-end tests, run on Kind |

## Commands

```sh
make test       # Regenerate, format, vet, then run unit tests with envtest
make lint       # golangci-lint
make verify     # Check that modules and committed generated files are up to date
make lint-fix   # golangci-lint with automatic fixes
make build      # Build bin/shound
make manifests  # Regenerate CRDs and RBAC from markers
make generate   # Regenerate DeepCopy methods

go test ./internal/testgrid -run TestRenderStatuses  # One test, no envtest needed
```

Run `make lint` and `make test` before calling a change done. `internal/controller` tests need the envtest
binaries, which `make test` downloads.

## Constraints

- **Generated files are read-only:** `zz_generated.*.go`, `config/crd/bases/` and `config/rbac/role.yaml`.
  Edit the types or `+kubebuilder` markers, then run `make manifests generate` and include the result.
- **Keep the `+kubebuilder:scaffold:*` comments.**
- **Keep the `k8s.io/*` modules on the same minor version** in `go.mod`, including indirect ones such as
  `k8s.io/apiextensions-apiserver`. Mixed versions can fail to compile, which the linter reports as `typecheck`.
- **Set the golangci-lint version only in the `Makefile`** (`GOLANGCI_LINT_VERSION`). CI reads it from there.
- **Do not rename the `testgrid.holdmybeer.io` API group** as a cleanup. It breaks existing `Dashboard` objects.
- **Update the docs with the code:** `README.md` for flags, `internal/controller/README.md` for metrics.

## Safety

- `make install`, `deploy`, `uninstall` and `undeploy` act on the current kubeconfig context. Ask first.
- Run `make test-e2e` only against a disposable Kind cluster.
- `Ctrl-B` in the TUI creates a real draft issue on the Kubernetes project board. Do not trigger it while testing.
- Never print or commit `SIGNALHOUND_GITHUB_TOKEN` or `GITHUB_TOKEN`.
- Unit tests must not call live services. Use `httptest` servers, as the existing tests do.

## Style

- New `.go` files start with the license header from `hack/boilerplate.go.txt`.
- Comments explain why, not what.
- Error messages are specific and actionable. Wrap errors with `%w`.
- Controller tests use Ginkgo and Gomega. Other packages use the standard `testing` package.

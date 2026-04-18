# Development Dependencies

This document describes the local tools needed to develop, document, and test the `nuc-elk` Helm chart.

Repository entry points:

- `make lint`
- `make docs`
- `make test-unit`
- `make test-compat`
- `make test-smoke`
- `make test-e2e`

## Dependency Matrix

| Tool | Why it is needed | Required for |
|------|------------------|--------------|
| `git` | repository operations and reading tagged `values.yaml` in compatibility checks | development, `make test-compat` |
| `helm` | linting, templating, install/upgrade flows, `helm-unittest` plugin host | all workflows |
| `helm-unittest` | chart unit test plugin | `make test-unit` |
| `python3` | smoke-test runner | `make test-smoke`, `make test-smoke-fast` |
| `PyYAML` | smoke-test Python dependency | `make test-smoke`, `make test-smoke-fast` |
| `kubeconform` | schema validation in smoke tests | `example-kubeconform`, optional local validation |
| `pre-commit` | local git hook manager for auto-regenerating `README.md` on commit | documentation workflow |
| `helm-docs` | README values-table generator | `make docs`, pre-commit hook |
| `docker` | kind runtime and fallback runtime for `helm-docs` wrapper | `make test-e2e`, optional `make docs` |
| `kubectl` | cluster verification in e2e tests | `make test-e2e` |
| `kind` | disposable local Kubernetes cluster for e2e | `make test-e2e` |

## Quick Setup (Linux/macOS)

```bash
pip3 install -r tests/smokes/requirements.txt
helm plugin install https://github.com/helm-unittest/helm-unittest.git
pre-commit install
pre-commit install-hooks
```

Install `helm`, `kubectl`, `kind`, `docker`, and optionally `kubeconform` with your OS package manager or official installers.

## Verification Commands

```bash
helm version
kubectl version --client
kind version
python3 --version
helm plugin list
make lint
make test-smoke-fast
```

Run heavier checks when dependencies are available:

```bash
make test-unit
make test-compat
make test-smoke
make test-e2e
make docs
```

# Tests

This repository uses three complementary test layers:

- `tests/units/` for fast `helm-unittest` suites and backward-compatibility rendering
- `tests/smokes/` for render-path validation without a live cluster
- `tests/e2e/` for local-only installation checks against a disposable kind cluster with ECK CRDs installed

GitLab CI runs linting, unit tests, backward-compatibility checks, manifest rendering, and `kubeconform`.

E2E is intentionally local-only because it requires Docker, kind, and outbound access to Elastic ECK manifests.

## Unit Tests

Unit tests live under `tests/units/`.

Covered checks:

- empty render by default for all templates
- label and annotation merge behavior
- namespace rendering
- apiVersion overrides from both `apiVersions` and legacy `global.apiVersions.eck*`
- representative resources for all supported ECK kinds
- null override contract for map-based resources
- backward compatibility with previous chart tags

Run unit tests:

```bash
helm unittest -f 'tests/units/*_test.yaml' .
sh tests/units/backward_compatibility_test.sh
```

## Smoke Tests

Smoke tests live under `tests/smokes/` and cover:

1. `default-empty`
2. `schema-invalid-list-contract`
3. `rendering-contract`
4. `example-render`
5. `example-kubeconform`

Run smoke tests:

```bash
python3 tests/smokes/run/smoke.py
```

Fast subset:

```bash
make test-smoke-fast
```

## E2E Tests

End-to-end tests live under `tests/e2e/`.

The runner:

1. Creates a disposable kind cluster
2. Installs ECK CRDs and operator from official Elastic manifests
3. Installs this chart with Helm
4. Verifies selected custom resources are created
5. Removes the kind cluster on exit

Run e2e locally:

```bash
bash tests/e2e/test-e2e.sh
```

Useful environment overrides:

- `CLUSTER_NAME`
- `K8S_VERSION`
- `ECK_VERSION`
- `ECK_CRDS_URL`
- `ECK_OPERATOR_URL`

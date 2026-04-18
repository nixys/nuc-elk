# Agent Guide

This repository contains the standalone `nuc-elk` Helm chart.

The chart renders Elastic Cloud on Kubernetes custom resources and does not install ECK CRDs.

## Repository Shape

Current repository layout:

```text
.
├── Chart.yaml
├── values.yaml
├── templates/
│   ├── elasticsearch.yml
│   ├── kibana.yml
│   ├── apmserver.yml
│   ├── beat.yml
│   ├── agent.yml
│   ├── enterprisesearch.yml
│   ├── elasticmapsserver.yml
│   └── logstash.yml
├── tests/
│   ├── units/
│   ├── e2e/
│   └── smokes/
└── docs/
```

## Chart Contract

- default `values.yaml` renders no manifests
- supported resources are keyed by top-level map name
- resource entries use a unified map contract: `name`, `namespace`, `labels`, `annotations`, `apiVersion`, `spec`, `status`
- global metadata merge comes from `commonLabels`, `commonAnnotations`, and `generic.*`
- default API versions come from `apiVersions` with legacy fallback from `global.apiVersions.eck*`

## Test Expectations

The repository uses three test layers:

- `tests/units/` for `helm-unittest`
- `tests/smokes/` for render-path checks without a live cluster
- `tests/e2e/` for local-only install checks against a disposable kind cluster with ECK installed

## Documentation Rules

- Keep `docs/TESTS.MD` aligned with real test suite names and commands.
- Use relative Markdown links only.
- Update docs and tests together with template changes.
- Prefer current behavior over aspirational workflows.

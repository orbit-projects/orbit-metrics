# Orbit Metrics: development

This package declares support for `>=3.11,<3.15` in `pyproject.toml`. That declaration is distinct from evidence that hosted CI ran.

Use the checks for each language manifest present in this repository:

### Python package

```bash
python -m pip install -e '.[dev]' build
pytest
ruff check src tests
ruff format --check src tests
mypy
python -m pip install --upgrade 'setuptools>=84.1.0'
python -m pip_audit --skip-editable --progress-spinner off
```

Optional SDKs and live-service tests are described by the package README. Do not run an opt-in live test against a shared or production service unless its own documentation explicitly supports that use.

CI builds both distributions, installs each into a separate target directory, and imports
`orbit_metrics` from outside the checkout on CPython 3.11–3.14. This checks the built archives;
it does not validate a published package index or an exporter adapter's live backend.

## Contribution expectations

Add focused regression coverage for behavior changes. Update the README and relevant guide when a contract, configuration option, security property, lifecycle rule, or operational assumption changes. Report the exact versions and services exercised; local checks do not imply hosted CI or release validation.

## Release readiness

Before publication, align the alpha version in `pyproject.toml`, `CHANGELOG.md`, and release notes.
Inspect the wheel and source distribution for the exporter protocol, license, typing marker, and
dependency metadata. Verify clean installation on CPython 3.11–3.14 with no telemetry vendor,
network transport, or collector dependency.

Review the exporter contract against Core snapshots and each adapter. Confirm exporters accept a
tuple of detached immutable `MetricSnapshot` values, do not mutate them or retain mutable
application state, and return their documented encoded representation. Keep output and
cardinality bounds in each concrete exporter. Do not move collection, instrumentation, transport,
batching, scrape policy, retention, remote-write behavior, or automatic exporter setup into this
capability.

Document adapter contracts independently, especially route exposure and output encoding. A
Prometheus text exposition guarantee belongs to `orbit-metrics-prometheus`; OTLP conversion and
exporter lifecycle belong to `orbit-metrics-opentelemetry`. Review compatibility across consumers
when changing protocol signatures or snapshot ownership, and include migration notes before
publication.

Separate structural protocol tests and hosted CI from exporter/backend evidence. Any release claim
about encoding, cardinality, scrape behavior, batching, or network delivery must identify the
adapter, format/backend version, limits, and provider configuration exercised. An `isinstance`
protocol check does not establish encoding correctness or operational delivery; state provider gaps
in release notes.

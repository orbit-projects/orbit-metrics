# Changelog

Notable user-facing changes are recorded here.

## Unreleased

- Define a provider-independent exporter protocol over Core's detached immutable metric snapshots.
- Leave metric collection, serialization, cardinality and output bounds, transport, and exporter
  lifecycle to Core or the selected adapter. Prometheus exposition remains an optional separate
  integration.

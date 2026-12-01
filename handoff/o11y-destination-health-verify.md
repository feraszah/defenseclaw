# Handoff: verify destination health metrics (for Claude Code on Feras's PC)

This file is a work order, not an upstream change. Delete it before any PR.

## Why
We want to add Splunk Observability Cloud charts and a detector for destination
drops (`defenseclaw.queue.drops`). Two things cannot be settled by reading code,
so we need real output from a running gateway.

## Questions to answer
1. What are the exact metric name and attribute (dimension) names on the wire
   for `defenseclaw.queue.drops`? Expected: attributes for the queue
   (`destination.<name>.<signal>`) and the reason (`dropped` or `rejected`),
   but the OTLP key names are unconfirmed. Do not guess. Capture them.
2. When a `splunk_hec` destination fails (bad token, dead endpoint), does the
   gateway emit any `defenseclaw.audit.sink.*` metrics (failures,
   circuit.state, batches.dropped)? The O11y detectors "Audit sink circuit
   open" and "Audit sink drop ratio" depend on them. If they stay silent for a
   v8 HEC destination, those detectors are dead, same class of bug as #779.
3. Which `defenseclaw.queue.*` and `defenseclaw.telemetry.exporter.*` metrics
   show up at all, and with which attributes.

## Setup (adapt commands to the installed CLI, run `--help` where unsure)
1. Sync and check out this branch of the `feraszah/defenseclaw` fork. Build or
   install the gateway from it so the version matches upstream main (1.0.11+).
2. Start an OpenTelemetry Collector in Docker with an OTLP receiver on 4317
   and the `debug` exporter at `verbosity: detailed` for metrics. Log to a file.
3. Add an OTLP destination that points at it:
   `defenseclaw setup observability add otlp --name probe --endpoint 127.0.0.1:4317 --protocol grpc --plaintext --allow-private-networks --non-interactive`
4. Add a `splunk_hec` destination that will fail. Easiest: the local Splunk
   bridge (`defenseclaw setup splunk --logs`) with a deliberately wrong token,
   or a dead endpoint on a closed local port. Authentication failures open the
   circuit immediately.
5. To force drops quickly, set a tiny queue on that HEC destination in
   `~/.defenseclaw/config.yaml` (`batch.max_queue_size: 1`), then reload or
   restart the gateway.
6. Generate traffic (a few agent turns or hook events) and wait at least two
   15-second health polls, then a couple of minutes for circuit transitions.

## Capture
From the collector debug log, extract every metric whose name starts with:
- `defenseclaw.queue.`
- `defenseclaw.telemetry.exporter.`
- `defenseclaw.audit.sink.`

For each, record: metric name, type, unit, and the full attribute key/value
set of at least one data point. Also record `defenseclaw doctor` output and
`defenseclaw observability destination test <name>` output for the failing HEC
destination.

## Report back
Write `handoff/RESULTS.md` on this branch with:
- the three answers above, each with the raw snippet that proves it
- the gateway version and commit you tested
- anything that surprised you or did not match the docs

Commit and push the branch to `origin`. Redact tokens and secrets first. Do not
paste real HEC tokens or hostnames into the file.

# Results: destination health metrics verification

Run on 2026-12-04 against a locally built gateway, with a failing Splunk HEC
destination and an OTLP collector in Docker. Redacted: `host.name`, the device key
fingerprint, instance IDs, local paths (`<worktree>`) and the HEC token, which was
a placeholder anyway.

## What was tested

| Item | Value |
| --- | --- |
| Branch / commit | `claude/o11y-destination-health-verify` @ `fd8c41bd0` (upstream main `91f987f81` + this handoff file) |
| Gateway | `defenseclaw version 1.0.11-dev (commit=fd8c41bd0, built=2026-12-04T16:02:17Z)` |
| CLI | Python CLI from the same commit (`uv sync --frozen`), reports `1.0.0` |
| Collector | `otel/opentelemetry-collector-contrib:latest` = otelcol-contrib 0.166.0, OTLP gRPC on `127.0.0.1:4317`, `debug` exporter at `verbosity: detailed` |
| Go | go1.26.4 linux/amd64 (WSL2) |

The version needs explaining. The Makefile and `pyproject.toml` on main still say
`VERSION := 1.0.0`, while `CHANGELOG.md` heads with `[Unreleased] — 1.0.11`. I
built the gateway by hand with `-X main.version=1.0.11-dev -X main.commit=fd8c41bd0`
so the build is identifiable. Because of that, `doctor` reports a CLI/gateway
version mismatch (see Surprises). It is not a real problem.

### Setup as run

Everything ran in isolation: `DEFENSECLAW_HOME=<worktree>/.verify/home` and
`HOME=<worktree>/.verify/fakehome`, so the real `~/.defenseclaw` and agent configs
were never touched.

```
defenseclaw init --non-interactive --yes --connector none --skip-install
defenseclaw setup observability add otlp --name probe --endpoint 127.0.0.1:4317 \
    --protocol grpc --plaintext --allow-private-networks --non-interactive
defenseclaw setup observability add splunk-hec --name hecfail --host 127.0.0.1 --port 18088 \
    --token <REDACTED-placeholder> --no-verify-tls --allow-private-networks --non-interactive
```

Port 18088 was confirmed closed, so this is the **dead endpoint** variant: every
send fails with `connection_failed`. The bad-token variant was not run because no
local Splunk was available.

The work order's `batch.max_queue_size: 1` on its own is rejected by
validation, which requires `max_export_batch_size <= max_queue_size` and minimum
byte limits (`internal/observability/destinations/factory.go` `validPushBatch`,
`validQueue`). This is the block that validates (`defenseclaw-gateway config validate`
→ `valid (config_version 9)`):

```yaml
      batch:
        max_queue_size: 1
        max_queue_bytes: 8388608
        max_export_batch_size: 1
        max_export_batch_bytes: 4263936   # minBatchBytes
        scheduled_delay_ms: 1000
```

After a gateway restart, I generated traffic with CLI calls (`status`,
`guardrail status`, `doctor`, `observability destination test`) every 30 s for
about 3 minutes. That covered more than 12 health polls and 4 metric exports
(60 s interval).

---

## Q1: `defenseclaw.queue.drops` on the wire

**Answer:** metric `defenseclaw.queue.drops`, a Sum (monotonic, **Delta**
temporality), unit `{drop}`, with two attributes:

- `defenseclaw.metric.queue` = `destination.<name>.<signal>`, e.g. `destination.hecfail.logs`
- `defenseclaw.metric.reason` = `dropped` (`rejected` never occurred in this run)

The keys are namespaced `defenseclaw.metric.*`. They are not bare `queue` / `reason`.

```
Metric #14
Descriptor:
     -> Name: defenseclaw.queue.drops
     -> Description: 
     -> Unit: {drop}
     -> DataType: Sum
     -> IsMonotonic: true
     -> AggregationTemporality: Delta
NumberDataPoints #0
Data point attributes:
     -> defenseclaw.metric.queue: Str(destination.hecfail.logs)
     -> defenseclaw.metric.reason: Str(dropped)
StartTimestamp: 2026-12-04 16:11:51.165718547 +0000 UTC
Timestamp: 2026-12-04 16:12:50.958338312 +0000 UTC
Value: 4
```

Resource attributes on the same export:

```
     -> defenseclaw.device.public_key_fingerprint: Str(<REDACTED>)
     -> defenseclaw.instance.id: Str(<REDACTED>)
     -> deployment.environment.name: Str(linux)
     -> host.arch: Str(amd64)
     -> host.name: Str(<REDACTED-HOST>)
     -> os.type: Str(linux)
     -> service.instance.id: Str(<REDACTED>)
     -> service.name: Str(defenseclaw)
     -> service.namespace: Str(defenseclaw)
     -> service.version: Str(1.0.11-dev)
```

For detectors, keep in mind:

- The temporality is Delta, and the series is only exported for intervals with
  new drops. It appeared in 2 of the 4+ exports, while `doctor` kept showing a
  non-zero cumulative `dropped` count. Detectors should treat "no data" as zero
  and sum over a window, not alert on a last value.
- Drops were also counted while the `hecfail` circuit stayed closed (see Q2), so
  a drop-rate detector would fire here where a circuit-state detector would not.

## Q2: does a failing `splunk_hec` destination emit `defenseclaw.audit.sink.*`?

**Answer: no.** No metric with the `defenseclaw.audit.sink.` prefix reached the
collector at any point in the run.

```
$ grep -c "Name: defenseclaw.audit.sink" collector-debug.log
0
```

The failing destination was active and failing during that time. Doctor showed:

```
[WARN] Destination: hecfail  -  kind=splunk_hec; signals=logs; policy=capability_default; buckets=14;
  redaction=unredacted (none); limits=queue=1 items/8.0 MiB; batch=1 items/4.1 MiB; delay=1000ms;
  target=https://127.0.0.1:18088/services/collector/event; health=degraded/retryable_delivery;
  queue=1/1 items, 1.3 KiB/8.0 MiB, 4 dropped, 0 rejected;
  last=error 2026-12-04T16:15:37.649811162Z (connection_failed); circuit=closed, 0 consecutive failures
```

This is not only a matter of failure type. The six instruments are created but
never recorded anywhere in non-test code at this commit:

```
$ grep -rn "sinkSendFailures\|sinkCircuitState\|sinkBatchesDropped\|sinkBatchesDelivered\|sinkQueueDepth\|sinkDeliveryLatency" \
    --include='*.go' internal cmd | grep -v _test.go
internal/telemetry/metrics.go:106:	sinkSendFailures metric.Int64Counter
internal/telemetry/metrics.go:133:	sinkBatchesDelivered metric.Int64Counter
internal/telemetry/metrics.go:134:	sinkBatchesDropped   metric.Int64Counter
internal/telemetry/metrics.go:135:	sinkQueueDepth       metric.Int64UpDownCounter
internal/telemetry/metrics.go:136:	sinkDeliveryLatency  metric.Float64Histogram
internal/telemetry/metrics.go:137:	sinkCircuitState     metric.Int64UpDownCounter
internal/telemetry/metrics.go:555:	ms.sinkSendFailures, err = m.Int64Counter("defenseclaw.audit.sink.failures",
internal/telemetry/metrics.go:616:	ms.sinkBatchesDelivered, err = m.Int64Counter("defenseclaw.audit.sink.batches.delivered",
internal/telemetry/metrics.go:622:	ms.sinkBatchesDropped, err = m.Int64Counter("defenseclaw.audit.sink.batches.dropped",
internal/telemetry/metrics.go:628:	ms.sinkQueueDepth, err = m.Int64UpDownCounter("defenseclaw.audit.sink.queue.depth",
internal/telemetry/metrics.go:634:	ms.sinkDeliveryLatency, err = m.Float64Histogram("defenseclaw.audit.sink.delivery.latency",
internal/telemetry/metrics.go:640:	ms.sinkCircuitState, err = m.Int64UpDownCounter("defenseclaw.audit.sink.circuit.state",
```

Only the declarations and `m.Int64Counter(...)` creations exist. There are no
`.Add`/`.Record` calls. A bad token would therefore be silent too. I did not run
that case, but there is no code path that could record these metrics.

**Consequence:** the O11y detectors "Audit sink circuit open" and "Audit sink drop
ratio" are dead for v8 destinations. This is the same class of bug as #779. The live
replacements are `defenseclaw.queue.drops` (Q1) and
`defenseclaw.telemetry.exporter.errors` (Q3).

## Q3: which `defenseclaw.queue.*` and `defenseclaw.telemetry.exporter.*` show up

Every distinct attribute set seen across all exports:

| Metric | Type | Unit | Attribute sets seen |
| --- | --- | --- | --- |
| `defenseclaw.queue.depth` | Gauge | `{item}` | `defenseclaw.metric.queue` = `audit.call_write` · `audit.observation_write` |
| `defenseclaw.queue.drops` | Sum, monotonic, Delta | `{drop}` | `defenseclaw.metric.queue` = `destination.hecfail.logs`, `defenseclaw.metric.reason` = `dropped` |
| `defenseclaw.queue.oldest_age` | Gauge | `ms` | `defenseclaw.metric.queue` = `audit.call_write` · `audit.observation_write` |
| `defenseclaw.telemetry.exporter.errors` | Sum, monotonic, Delta | `{error}` | `defenseclaw.metric.exporter` = `hecfail`, `defenseclaw.metric.reason` = `queue_full` · `retryable_delivery`, `defenseclaw.telemetry.signal` = `logs` |
| `defenseclaw.telemetry.exporter.last_export_ts` | Gauge | `s` | `defenseclaw.metric.exporter` = `probe`, `defenseclaw.telemetry.signal` = `logs` · `metrics` |

Things that never appeared: `queue.depth` and `queue.oldest_age` for
`destination.*` queues (only the two audit write queues were reported, even though
doctor showed `hecfail` at `queue=1/1`), and `telemetry.exporter.last_export_ts`
for `hecfail` (expected, since it never exported successfully).

Raw blocks:

```
Metric #16
Descriptor:
     -> Name: defenseclaw.telemetry.exporter.errors
     -> Description: 
     -> Unit: {error}
     -> DataType: Sum
     -> IsMonotonic: true
     -> AggregationTemporality: Delta
NumberDataPoints #0
Data point attributes:
     -> defenseclaw.metric.exporter: Str(hecfail)
     -> defenseclaw.metric.reason: Str(retryable_delivery)
     -> defenseclaw.telemetry.signal: Str(logs)
StartTimestamp: 2026-12-04 16:14:50.834650716 +0000 UTC
Timestamp: 2026-12-04 16:15:50.763977277 +0000 UTC
Value: 2
```

```
     -> Name: defenseclaw.telemetry.exporter.errors
     -> Description: 
     -> Unit: {error}
     -> DataType: Sum
     -> IsMonotonic: true
     -> AggregationTemporality: Delta
NumberDataPoints #0
Data point attributes:
     -> defenseclaw.metric.exporter: Str(hecfail)
     -> defenseclaw.metric.reason: Str(queue_full)
     -> defenseclaw.telemetry.signal: Str(logs)
StartTimestamp: 2026-12-04 16:11:42.641592083 +0000 UTC
Timestamp: 2026-12-04 16:11:46.642773021 +0000 UTC
Value: 2
```

```
Metric #11
Descriptor:
     -> Name: defenseclaw.queue.depth
     -> Description: 
     -> Unit: {item}
     -> DataType: Gauge
NumberDataPoints #0
Data point attributes:
     -> defenseclaw.metric.queue: Str(audit.observation_write)
StartTimestamp: 2026-12-04 16:14:50.834628724 +0000 UTC
Timestamp: 2026-12-04 16:15:50.763951922 +0000 UTC
Value: 0
NumberDataPoints #1
Data point attributes:
     -> defenseclaw.metric.queue: Str(audit.call_write)
StartTimestamp: 2026-12-04 16:14:50.834628724 +0000 UTC
Timestamp: 2026-12-04 16:15:50.763951922 +0000 UTC
Value: 0
```

```
Metric #12
Descriptor:
     -> Name: defenseclaw.queue.oldest_age
     -> Description: 
     -> Unit: ms
     -> DataType: Gauge
NumberDataPoints #0
Data point attributes:
     -> defenseclaw.metric.queue: Str(audit.observation_write)
StartTimestamp: 2026-12-04 16:14:50.834631732 +0000 UTC
Timestamp: 2026-12-04 16:15:50.763954824 +0000 UTC
Value: 0
NumberDataPoints #1
Data point attributes:
     -> defenseclaw.metric.queue: Str(audit.call_write)
StartTimestamp: 2026-12-04 16:14:50.834631732 +0000 UTC
Timestamp: 2026-12-04 16:15:50.763954824 +0000 UTC
Value: 0
```

```
Metric #15
Descriptor:
     -> Name: defenseclaw.telemetry.exporter.last_export_ts
     -> Description: 
     -> Unit: s
     -> DataType: Gauge
NumberDataPoints #0
Data point attributes:
     -> defenseclaw.metric.exporter: Str(probe)
     -> defenseclaw.telemetry.signal: Str(logs)
StartTimestamp: 2026-12-04 16:14:50.834648541 +0000 UTC
Timestamp: 2026-12-04 16:15:50.763975005 +0000 UTC
Value: 1796400748.415164
NumberDataPoints #1
Data point attributes:
     -> defenseclaw.metric.exporter: Str(probe)
     -> defenseclaw.telemetry.signal: Str(metrics)
StartTimestamp: 2026-12-04 16:14:50.834648541 +0000 UTC
Timestamp: 2026-12-04 16:15:50.763975005 +0000 UTC
Value: 1796400890.835747
```

---

## Requested command output

`defenseclaw observability destination test hecfail --write-probe`:

```
Error: destination test failed (connection_failed): the destination connection failed
network path: this test connects directly from this shell, without a proxy; the gateway delivers through the proxy it was started with (HTTPS_PROXY/NO_PROXY or the enterprise proxy). If doctor shows delivery_failed while this test passes, restart the gateway from a shell with the right proxy settings ('defenseclaw-gateway restart') and check gateway.log
exit=1
```

`defenseclaw doctor` (relevant sections). Summary: `Health: 35 passed, 1 failed, 3 warnings, 16 skipped`, exit 1.
The one failure is the version stamp mismatch. The three warnings are the skill-scanner
LLM judge being off, telemetry, and `hecfail`.

```
  [PASS] Component compatibility: cli  -  CLI version is the component compatibility reference; installed=1.0.0
  [FAIL] Component compatibility: gateway  -  gateway version does not match the CLI release; installed=1.0.11; expected=1.0.0
      -> Next step: defenseclaw upgrade --version 1.0.0
  ...
  [WARN]   \- telemetry  -  running, optional destination failing: hecfail:degraded:connection_failed; the gateway retries it and the gateway log names the path
  ...
  -- Observability --
  [PASS] Destination: local-sqlite  -  kind=sqlite; signals=logs; ... health=healthy; queue=0 dropped, 0 rejected; last=unavailable; circuit=closed, 0 consecutive failures
  [PASS] Destination: probe  -  kind=otlp; signals=logs,traces,metrics; policy=capability_default; buckets=14; redaction=unredacted (none); limits=queue=2048 items/64.0 MiB; batch=512 items/8.0 MiB; delay=5000ms; target=127.0.0.1:4317; health=healthy; queue=0/4096 items, 0 B/128.0 MiB, 0 dropped, 0 rejected; last=ok 2026-12-04T16:11:56.018670466Z; circuit=closed, 0 consecutive failures
  [WARN] Destination: hecfail  -  kind=splunk_hec; signals=logs; policy=capability_default; buckets=14; redaction=unredacted (none); limits=queue=1 items/8.0 MiB; batch=1 items/4.1 MiB; delay=1000ms; target=https://127.0.0.1:18088/services/collector/event; health=degraded/retryable_delivery; queue=1/1 items, 1.3 KiB/8.0 MiB, 3 dropped, 0 rejected; last=error 2026-12-04T16:12:12.767243573Z (connection_failed); circuit=closed, 0 consecutive failures
```

## Surprises / doc mismatches

1. **The circuit never opened for a dead endpoint.** Over more than 4 minutes of
   continuous `connection_failed`, doctor showed `circuit=closed, 0 consecutive
   failures`, even though `last=error`, the drop count was climbing and
   `exporter.errors{reason=retryable_delivery}` was being emitted. Connection
   failures apparently don't count toward the circuit. Only authentication
   failures do, according to the work order, and that case was not tested. Either
   way, a "circuit open" detector would miss a destination that is unreachable.
2. **`max_queue_size: 1` alone does not validate.** You also need
   `max_export_batch_size <= max_queue_size` and the minimum byte limits (block
   above). The work order and any docs that suggest the one-liner should be
   updated.
3. **The config reports `config_version 9`.** The work order talks about v8 throughout.
4. **There is no `destination.*` entry on `queue.depth` / `queue.oldest_age`.**
   Destination backlog is only visible through `queue.drops` and doctor, not as a gauge.
5. **The version constants on main are stale.** The Makefile and `pyproject.toml`
   say `1.0.0`, the changelog says 1.0.11. Because I stamped the gateway as
   1.0.11-dev, doctor reports a gateway/CLI mismatch. A plain `make gateway` would
   build `1.0.0`.
6. **The `exporter.errors` reason `queue_full` came alongside `queue.drops{reason=dropped}`.**
   The two metrics use different words for the same event.

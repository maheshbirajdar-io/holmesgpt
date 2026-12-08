# Inference metrics stub

`metrics_stub.py` serves Prometheus metrics described by a JSON profile. Evals use it to stand in for GPU software, such as a vLLM server or the NVIDIA DCGM exporter, on KIND clusters with no GPU.

It uses the Python standard library only, so it runs on a plain `python:3.12-slim` image.

## How it behaves

- **Gauges** return a fixed value, with optional random `jitter`, `min`, `max` and `decimals`.
- **Counters** grow at a steady `rate` per second from `start`. PromQL `rate()` returns about that rate.
- **Histograms** grow at `rate` observations per second, spread over the buckets by `distribution`. `histogram_quantile()` returns values that match the distribution.
- **Logs:** the script prints nothing of its own. The profile sets the startup lines and a repeated stats line, so `kubectl logs` looks like the real server.
- **No access log**, and unknown paths return 404 like a real server.

## Profile fields

| Field | Purpose |
|---|---|
| `port` | Listen port. The `PORT` env var overrides it. |
| `labels` | Labels added to every series. |
| `metrics[]` | `name`, `type` (`gauge`, `counter` or `histogram`), `help`, and either value fields directly or a `series` list, each with its own `labels`. |
| `alias` | Names a series for log templates. A gauge alias gives its value. A counter alias gives its rate. |
| `endpoints` | Extra paths, such as `/health` or `/v1/models`. A JSON body is sent as JSON. |
| `log.startup`, `log.template`, `log.interval_seconds`, `log.time_format` | Log lines. Templates use Python format syntax with `{ts}` and aliases, for example `{kv:.1%}`. |
| `node_overrides` | Per node name: metric name to fields that replace the defaults, for example a different `value` or extra `labels`. Selected by the `NODE_NAME` env var. |
| `timeline` | Named phases in order, each with a `duration` in seconds, counted from when the stub starts. The last phase runs forever. On the last phase, `duration` only sets how long its ramp takes. |
| `phases` (on a series) | Fields per phase name, for example `{"spike": {"value": 3, "to": 95}}`. A phase the series does not name uses the series' own fields. |
| `to` (gauge, in a phase) | Moves the gauge in a straight line from `value` to `to` across the phase. |

Any string can use `${VAR}` for an env var. `${GPU_UUID:n}` gives a stable GPU UUID for GPU index `n` on the current node.

Counters and histograms add each phase's rate and distribution on top of the earlier phases. They never go down, so PromQL `rate()` and `histogram_quantile()` show the current phase.

The script stops with a clear error if a histogram's buckets are out of order or differ between phases, its distribution has the wrong length or does not add up to 1, or a series names a phase that is not in the timeline.

## Check a profile without waiting

`--render --at SECONDS` prints the metrics as they will look that many seconds after start:

```bash
python3 metrics_stub.py examples/vllm-queue-drained.json --render --at 420 | grep waiting
python3 metrics_stub.py examples/vllm-queue-drained.json --render --at 420 | promtool check metrics
```

`promtool` warns about `:` in vLLM names and camelCase DCGM labels. The real exporters use these names, so ignore those warnings.

## Examples

- `examples/vllm-queue-growing.json`: an ongoing incident. 3 minutes normal, then the queue builds and time to first token climbs. From minute 6 the server is at its limit (256 running), and the queue keeps growing to about 190 by minute 10. Time to first token p95 rises from 0.5 s to about 37 s.
- `examples/vllm-queue-drained.json`: a spike that has ended. 2.5 minutes normal, a 2.5-minute spike to about 95 waiting, a 1-minute drain, then normal. KV cache use stays high (about 95%) after the drain, so it does not tell the two runs apart.
- `examples/vllm-saturated.json`: a steady state, no timeline. 256 running, about 137 waiting, KV cache about 99% full, time to first token mostly 7.5 to 20 seconds, ongoing preemptions.
- `examples/dcgm-xid.json`: a DCGM exporter on each node. The node named in `node_overrides` reports Xid 79 with zero utilisation, memory and power.

DCGM label keys (`gpu`, `UUID`, `pci_bus_id`, `device`, `modelName`, `Hostname`) match a real exporter on EKS. Some exporter builds use a counter list without `DCGM_FI_DEV_XID_ERRORS`. On those clusters, Xid errors show only in node kernel logs.

Metric names follow the vLLM and DCGM exporter docs. Check them against the version named in your eval, because vLLM renames metrics between releases.

## Use in an eval

Keep the script and profile in a Secret, as the eval guide requires for scripts. Give every object a name that a real deployment would use, so Holmes cannot spot the test from `kubectl` output.

```bash
# Put the real node name into the profile before it goes into the Secret.
NODE=$(kubectl get nodes -o jsonpath='{.items[1].metadata.name}')
sed "s/__FAULTY_NODE__/$NODE/" ../../shared/inference-metrics/examples/dcgm-xid.json > /tmp/profile-$$.json
kubectl create secret generic dcgm-exporter-config -n app-NNN \
  --from-file=server.py=../../shared/inference-metrics/metrics_stub.py \
  --from-file=profile.json=/tmp/profile-$$.json
```

```yaml
# Container spec (Deployment for vLLM, DaemonSet for DCGM)
containers:
- name: vllm
  image: python:3.12-slim
  command: ["python3", "-I", "/etc/app/server.py", "/etc/app/profile.json"]
  env:
  - name: NODE_NAME
    valueFrom: {fieldRef: {fieldPath: spec.nodeName}}
  ports:
  - {name: http, containerPort: 8000}
  readinessProbe:
    httpGet: {path: /health, port: http}
  volumeMounts:
  - {name: app, mountPath: /etc/app, readOnly: true}
volumes:
- name: app
  secret: {secretName: chat-assistant-runtime}
```

Point the eval's `prometheus-config` ConfigMap at the Service with a static scrape target, then use `../../shared/prometheus.yaml` as other Prometheus evals do.

## Limits

- Prometheus holds data only from when the stub started. The timeline examples need about 10 minutes of setup before Holmes runs, so the whole timeline is in the query window.
- Wait for at least two scrapes before running Holmes, so `rate()` has data. Check from `before_test` with `kubectl exec` and a PromQL query, and `exit 1` if no data arrives.
- The timeline starts when the pod starts. A pod restart replays it from the beginning.

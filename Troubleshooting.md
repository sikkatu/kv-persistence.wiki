> **English** | [Русский](Troubleshooting.ru) | [中文](Troubleshooting.zh)

# Troubleshooting

First, look at three things:

```bash
bash scripts/budget-report.sh status        # usage, namespaces, disk free
tail -n 100 "$KVP_CACHE_ROOT/lmcache-server.log"   # cache service
docker logs --tail 100 mimo-pro-tp4-hotsplit  # engine (the actual name is in live/engine_container)
```

(`KVP_CACHE_ROOT` comes from `configs/generic/cache.env.local`.)

## Preflight reports identity problems

* `KVP_MODEL_REVISION must be a full 40-hex SHA` — paste the commit SHA, not a branch
  name (see [Quick Start](Quick-Start) step 3).
* `KVP_CHAT_TEMPLATE_DIGEST must be 64 hex` — run preflight once with
  `KVP_MODEL_DIR="$HOME/models/MiMo-V2.6-Pro-MOPD"` set; copy the printed value.

## lmcache CLI missing or ABI mismatch

`ERROR: lmcache CLI missing` — install per Quick Start step 4. If `import lmcache`
fails inside your environment with undefined-symbol errors, that pip wheel is built
for a different PyTorch/CUDA stack. Fallback: run the server from the production
image itself:

```bash
docker run --rm --entrypoint lmcache "$IMAGE" server --help
```

If that works, adapt `scripts/start-cache.sh`'s `lmcache server` line to run inside
`docker run` with the same arguments (ports/paths stay identical).

## The cache service starts but vLLM cannot connect

1. Start order: `start-cache.sh` BEFORE the engine (or just use `bash scripts/start-all.sh`, which orders them)
   (the launch refuses otherwise).
2. Inspect the service log's error line; both processes use the same host network —
   do not move the request port without updating both sides.
3. With the recipe integration (`KV_PERSIST=1`): the launcher prints
   `KV_PERSIST=1: attaching LMCache connector …` — if absent, the knob did not reach
   the launcher (check `tp4.env` and whether variables were exported).

## "the SERVER must answer mp_ping" (cache service READY refused)
This refusal means the cache CONTAINER is alive but the server inside is not
answering RPC (the readiness gate waits up to `KVP_CACHE_READY_TIMEOUT`,
default 180s -- raised because L1 64 GB + CUDA init are slow).
Where to look:
* `docker logs lmcache-kvp-server` -- the container's own output;
* `tail -60 /var/lib/kv-persistence/l2/lmcache-server.log` -- the server log
  (the launch also prints the fresh tail on refusal);
* if the log mentions a startup error (adapter load / port bind), fix that
  first -- the gate already refuses on those lines;
* a "the cache container ... is not running" or "was NOT created within Ns"
  message instead means the CONTAINER never started -- see the docker error
  in the log tail (`could not select device driver` = missing NVIDIA
  container runtime / driver).

## No cache hits after a restart (no TTFT drop)

Check in order:

1. `cached_tokens` in the response is > 0.
2. `grep -c Retrieved "$KVP_CACHE_ROOT/lmcache-server.log"` grows during the request;
   entries after restarts are the disk-recovery proof.
3. `used_bytes` did NOT grow to re-create the same data
   (`budget-report.sh status` before/after).
4. Identity unchanged — rerun `scripts/preflight.sh`; a changed revision/dtype/template
   silently moves to a NEW namespace (by design).
5. `KVP_PERSIST_ENABLED` is `true` (`start-cache.sh` warns otherwise).

## Disk full / rejected stores
`free_bytes: 0` in the report, or the adapter logs rejections at the hard cap —
raise `KVP_CACHE_BUDGET_GB` or purge old namespaces explicitly. The hard cap is
`max_capacity_gb` in the L2 adapter: once usage reaches it, new stores are
rejected (serving continues without new cache writes). Eviction at the soft
threshold (90 %) usually reclaims space first, but it is NOT a guarantee against
filling the DISK itself — the real bound is the free space on the volume that
holds `KVP_CACHE_ROOT` (on the reference host that volume also holds Docker, the
model and the OS). Keep a free-space margin, and lower the budget if the disk
runs low. Never delete individual files inside the cache root while the service
runs.

## Eviction seems too eager (or not eager enough)

Raise `KVP_EVICT_TRIGGER_WATERMARK` (start later) or tune `KVP_EVICT_RATIO`
(reclaim more per cycle). Verify with a tiny isolated budget before expecting
effects at 1.5 TB scale. `evictions`/`reclaimed_bytes` in the status report show
the actual regime.

## Little reuse of a returned cache (everything looks cold)

Measure what part of the prompt is actually stable:

```bash
python3 "$REPO/implementation/prompt_probe.py" --tokenizer "$MODEL_DIR" \
  --request-file a.json --request-file b.json
```

with two real request bodies exported from the client. A small
`stable_prefix_tokens` means dynamic values (timestamps, tool-call ids) break the
prefix — fix serialization at the source or accept the limit. Truncating history
to make caching work is forbidden.

## Corrupted file recovery
Corruption is tolerated: a lookup that misses recomputes. To clean deliberately:
stop the cache service, `bash scripts/budget-report.sh purge --all --yes`, start
again. Never happens automatically. Frames written with the lossless codec also
carry a CRC32: a corrupt or truncated frame is detected at read time and
reported as a cache miss — never returned as wrong KV.

## Lossless codec problems
* `CodecError: zstandard/lz4 python bindings not installed` — the SELECTED
  codec needs its Python package (`zstd` → `zstandard`, `lz4` → `lz4`). Install
  it in the lmcache venv, or fall back to `LMCACHE_L2_SERDE=none` (byte-exact
  raw, no extra dependency at all). The check runs before the server starts and
  never requires an unused codec: a `none` cache needs no compression package.
* `LMCACHE_L2_SERDE=... is LOSSY and is not supported` — expected: this project
  is lossless-only. Use `none`, `zstd` or `lz4`.
* Switched the codec and cache hits disappeared — expected and safe: the codec
  is part of the cache-identity namespace, so old chunks become a cache miss.
  Re-store them (or switch back) — never a wrong read.
* Compressed chunks not smaller on disk — the codec only shrinks what actually
  compresses; incompressible blocks are stored raw and padded to the 4 KiB page
  size. On tiny chunks the per-chunk header (28 B) can dominate.

## Disk usage higher than expected, no cache files to explain it
After a hard kill (SIGKILL, OOM, power loss) the adapter can leave crash
leftovers: `<final>.bin.tmp.<uuid>` files it never got to atomically rename.
Upstream sweeps them only on a CLEAN shutdown, so they linger and consume disk
while staying invisible to the cache index (they are never returned as KV).
Check with `bash scripts/budget-report.sh status` (fields `tmp_files` and
`tmp_files_bytes`) and remove them with `bash scripts/budget-report.sh purge
--tmp --yes` (keeps every real cache file) or `purge --all --yes`.
Both commands protect in-flight writes with an **active-write registry**
(`kvpersist.tmp_guard`): every store registers a marker before its tmp file is
created and clears it after the atomic rename. Liveness works in BOTH launch
modes (review round 18):
* **host mode** — the marker records `(pid, process start-time)` and the writer
  is alive while that exact process exists (`/proc/<pid>` + start-time guard
  against PID reuse);
* **docker mode** (`KVP_LAUNCH_MODE=docker`, no `--pid=host`) — the marker
  records the writer's PID-NAMESPACE id; when the marker belongs to a foreign
  namespace the host CLI cannot check its PID, so liveness falls back to the
  marker's own HEARTBEAT (a running store refreshes it every 30 s): a marker
  touched within 2 minutes is alive, older = crash leftover.
If liveness cannot be determined at all (no /proc, unreadable marker) the
marker is kept: safer to retain one tmp file too long than to delete a live
store. Markers whose writer provably exited are swept after an hour. As a
second net for writers that do not use the registry (e.g. a bare
`lmcache server`), `*.tmp.*` files modified within the last 15 minutes are
skipped — that window is a HEURISTIC, not an absolute lock.

## Grafana shows no data
The monitoring stack is passive until the cache service pushes telemetry. Start
the cache with `USE_OBSERVABILITY=1` (or `KVP_OTLP_ENDPOINT=http://localhost:4320`)
and check `KVP_CACHE_ROOT/lmcache-server.log` for the `[kvp]` banner. In docker
mode `start-cache.sh` rewrites `localhost` to `host.docker.internal`
automatically. All stack ports are bound to 127.0.0.1 only (loopback contract).

## The vLLM inference dashboard is empty
The dashboard **kv-persistence - Inference (vLLM + GPU)** (Grafana folder
`kv-persistence`, uid `kvp-inference`) reads the recording rules `kvp:vllm_*`,
which read the engine's `/metrics` through the relay. If the panels are blank:

1. `bash observability/extras/check.sh --live` -- start with the FAIL/WARN
   lines: it tells you whether Prometheus knows the `vllm` target at all,
   whether the relay answers, and whether the recording rules got evaluated.
2. Is the engine really up on the expected port? (`printf 'PORT=%s\n'
   "${PORT:-30007}"`; the relay forwards to exactly that port.)
3. Did the extras layer deploy at all? Look for `[extras]` lines in the
   `start-all.sh` output. `KVP_OBS_EXTRAS=0` disables it; a foreign compose
   stack (label mismatch) makes it refuse to run -- that refusal is logged.
4. **Host firewall** (observed on 2026-11-15): the target `vllm` reports
   `down` with `context deadline exceeded` while the host itself gets 200
   from the relay in 0.03s -- ufw drops traffic from the compose subnet.
   Check from INSIDE: `docker exec obs_prometheus wget -T 4 -O /dev/null
   http://<gw>:<relay-port>/metrics`. Fix with
   `sudo ufw allow from <compose subnet> to 172.17.0.1 port 30008 proto tcp`
   (the subnet is stable since round 90: `KVP_OBS_SUBNET`, default
   172.30.200.0/24; `check.sh --live` and `start-observability.sh` print
   the exact rule).

After the FIRST extras-enabled start, reload Prometheus manually if the
panels are still blank: `docker kill -s HUP obs_prometheus` (or
`docker restart obs_prometheus`). Both `extras-up.sh` and `start-all.sh`
already do this automatically -- a manual reload is only a fallback.

## The GPU panels are empty
The GPU row needs a GPU exporter: `dcgm-exporter` (default) or
`nvidia-smi-exporter` (`KVP_OBS_GPU_EXPORTER=smi`). Both are profile-gated
(compose profiles `gpu` / `gpu-smi`), so:

* `KVP_OBS_GPU=off` (or `auto` finding no NVIDIA runtime) means the row is
  expected to be empty -- `start-observability.sh` prints exactly which
  branch it took ("GPU exporter skipped: ...").
* ZERO or wrong numeric values (rather than emptiness) usually mean the
  selected exporter does not expose the field on this GPU/driver. Run
  `bash extras/check.sh --live`: the "metric drift" section compares live
  series names against `extras/expected-metrics.txt` and reports what
  disappeared or appeared after an upgrade.
* The "SM active / DRAM active / PCIe" sub-row only lights up with
  `KVP_OBS_GPU_PROF=1` (starts the `dcgm-exporter-prof` service with `cap_add: [SYS_ADMIN]` -- see the
  Caps-and-profiling section of `extras/README.md`).

## Something vanished after a Grafana/vLLM upgrade
The dashboard reads ONLY `kvp:*` recording rules, never raw `vllm:*` /
`DCGM_*` names. When an upgrade renames a metric, fix ONE line in
`observability/extras/rules.d/vllm.yml` or `gpu.yml` (use the `or`-fallback
syntax already present in `gpu.yml` for dual names). Validate with
`bash observability/extras/check.sh --static` (it checks every `kvp:*` used
by the dashboard exists as a rule). If the whole dashboard is gone from
Grafana after an upgrade, verify the provisioning entry survives in the
`kvp-extras` provider block of
`observability/grafana/provisioning/dashboards/dashboards.yml` -- the
`folder: kv-persistence` key places it in the right Grafana folder.

## Cache Miss Matrix (why did the cache "stop working"?)

Changing ANY identity field rotates the cache namespace: the old cache entries
are not deleted, they become unreachable — which looks like "the cache is broken"
but is the isolation design working correctly. Every row below invalidates ALL
previously cached KV for that deployment:

| You changed... | Effect on namespace | Reusable old cache? |
|---|---|---|
| model weights (content swap, even same file names) | SHA-256 of shard bytes rotates | NO |
| model revision (HF SHA) | rotates | NO |
| tokenizer (tokenizer.json / tokenizer_config.json) | rotates | NO |
| chat_template / chat_template.jinja content | digest rotates | NO |
| `--kv-cache-dtype` (bfloat16 -> float16 etc) | rotates | NO |
| `--max-model-len` | rotates | NO |
| `--tensor-parallel-size` | rotates | NO |
| KV block size / head config in model config.json | rotates | NO |
| vLLM build / LMCache connector version (KVP_CONNECTOR_VERSION) | rotates | NO |
| `--enforce-eager` / other engine flags that change KV computation order | may change block layout → rotates | NO |
| Docker image digest (different vLLM build) | rotates | NO |

Practical advice: pin `KVP_MODEL_REVISION` via `setup-identity.sh` output and
copy `identity.env.local` alongside each deployment; expect a namespace change
whenever you change engine args and treat "cache is cold after my tweak" as the
correct, expected outcome — not a bug.
| engine log shows `lmcache_mp_adapter_race: dropped finished_sending/finished_recving ...` | the race guard fired: a retrieve/store failed (or the client aborted mid-retrieve) and the late KV-transfer report for that request was suppressed to keep the scheduler alive (upstream LMCache #4185, temp patch until PR #4136) | check `lmcache-server.log` for `Cannot store keys` / `Some keys not found during retrieve!` in that window; crash evidence if the engine died anyway lands in `live/crash-*` (collect-crash-evidence.sh) |

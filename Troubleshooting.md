> **English** | [Русский](Troubleshooting.ru) | [中文](Troubleshooting.zh)

# Troubleshooting

First, look at three things:

```bash
bash scripts/budget-report.sh status        # usage, namespaces, disk free
tail -n 100 "$KVP_CACHE_ROOT/lmcache-server.log"   # cache service
docker logs --tail 100 mimo-pro-tp4-kvp     # engine (kv-persistence launcher)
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

1. Start order: `start-cache.sh` BEFORE the vLLM launcher
   (`run-vllm-with-persist.sh` refuses otherwise).
2. Inspect the service log's error line; both processes use the same host network —
   do not move the request port without updating both sides.
3. With the recipe integration (`KV_PERSIST=1`): the launcher prints
   `KV_PERSIST=1: attaching LMCache connector …` — if absent, the knob did not reach
   the launcher (check `tp4.env` and whether variables were exported).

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

`free_bytes: 0` in the report, or the adapter logs rejections at the hard cap — raise
`KVP_CACHE_BUDGET_GB` (respects the the real bound is free space on the shared VM disk (same volume holds Docker, the model and the OS)) or purge old namespaces explicitly.
Never delete individual files inside the cache root while the service runs.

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
again. Never happens automatically.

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
| `--kv-cache-dtype` (bf16 -> fp16 etc) | rotates | NO |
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

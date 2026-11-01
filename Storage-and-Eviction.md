> **English** | [Русский](Storage-and-Eviction.ru) | [中文](Storage-and-Eviction.zh)

# Storage & Eviction

## Budget model

The 1.5 TB default is deliberately generous: more prefill history stays on NVMe,
so reopening a conversation saves recomputation time and energy on first load.

## How long can a conversation be?

Do not confuse two limits:

* **Per-conversation token limit (~1M)** — bounded by the model's context window
  (`max_position_embeddings` in the model's `config.json`), NOT by this cache.
* **How much history the cache retains on disk** — bounded only by
  `KVP_CACHE_BUDGET_GB`. There is no token limit here: beyond 1M tokens, only the
  per-context reuse boundary matters (see Architecture on prefix reuse), not
  kv-persistence itself.

| Guard | Default | Enforced by |
|---|---|---|
| Hard cap | `KVP_CACHE_BUDGET_GB=1500` GB (1.5 TB) | `max_capacity_gb` of the L2 adapter — stores above it are REJECTED |
| Physical ceiling | whatever the shared VM disk (same volume holds Docker, the model and the OS) device holds (preflight-verified) | `KVP_CACHE_DEVICE` free-space check |
| Soft threshold | 0.9 of budget | `trigger_watermark` — automatic eviction starts here |
| Reclaim target | ~0.81 of budget after one cycle (0.9 x 0.9 of used) | `eviction_ratio` 0.1 of used capacity |
| Per-namespace quota | optional, `quotas.json` | `kvp-admin quota` policy layer |

The budget covers ONLY persistent KV-cache data. Model weights, the OS and other
files are never accounted here and are never touched by any kv-persistence script.

## Capacity accounting
* One file per KV chunk object under `KVP_CACHE_ROOT` (temp file + atomic rename).
* No separate on-disk index — the deterministic file namespace IS the index; it is
  rebuilt lazily at startup. Index/metadata overhead is included in `used_bytes`.
* Concurrency-safe admission: the ledger refuses writes once the hard cap would be
  exceeded, even under parallel requests.
* Crash leftovers: after a hard kill (SIGKILL, OOM, power loss) the adapter can
  leave `<final>.bin.tmp.<uuid>` files it never got to rename. They are NOT part
  of the cache index (never returned as KV) but they DO consume disk, so
  `status` reports them separately (`tmp_files`, `tmp_files_bytes`). Remove them
  with `purge --tmp --yes` (keeps every real cache file) or `purge --all --yes`;
  both skip files modified within the last 15 minutes in case an active write is
  still in progress.

Report at any time:

```bash
bash scripts/budget-report.sh status
```
Fields: `used_bytes`, `free_bytes`, `usage_fraction`, `soft_pressure`,
`per_namespace_bytes`, `evictions`, `reclaimed_bytes`, `rejected_writes`,
`tmp_files`, `tmp_files_bytes`.

## Automatic eviction (mandatory, always on)

* A background thread watches `get_usage()`. Above `trigger_watermark` the policy
  evicts until usage drops by `eviction_ratio`.
* In-service policy is **LRU** over stored chunk keys (adapter-native).
* Fine-grained ranking (`implementation/kvpersist/retention.py`) orders entries by
  measured value where per-entry statistics exist: recency (24 h decay),
  reuse count, prefix length (benefit of a hit) and storage cost. Long frequently
  reused prefixes survive; stale/rare/huge-useless entries go first. The policy and
  its guarantees are covered by unit tests.
* Storage-pressure warnings: `soft_pressure: true` in the status report; the
  launcher also warns at startup when filesystem free space is below the budget.

### Manual cleanup — explicit only

```bash
bash scripts/budget-report.sh purge --namespace kvp-<hash> --yes
bash scripts/budget-report.sh purge --all --yes
```

Requires `--yes`. Deletion is confined to `kvp-*` directories inside
`KVP_CACHE_ROOT` — anything else is refused with exit code 2. Startup NEVER wipes
the cache automatically.

## Deduplication & shared blocks

LMCache stores chunks under content-derived keys: identical chunk content ⇒
identical key ⇒ one stored object, not two. Two conversations with the same stable
prefix share their objects physically:

* Same identity namespace ⇒ shared keys; different namespaces never collide.
* Evicting one entry removes only its keys; shared objects remain while any other
  key maps to them. If a shared object is eventually evicted (LRU considers the key
  unused), concurrent correctness is preserved: a query that misses simply
  recomputes — a liveness trade-off, never a correctness one.
* Storage saved by dedup is measurable from `used_bytes` before/after
  (`tests/integration/test_dedup.py`).

## Namespaces and cleanup policy

Each compatibility identity maps to one `kvp-<hash>` directory. A revision change
creates a NEW namespace; old ones are NEVER auto-deleted (documented policy:
cleanup is an explicit admin decision):

```bash
bash scripts/budget-report.sh status      # list namespace names
bash scripts/budget-report.sh purge --namespace kvp-<hash> --yes
```

## Changing the limit

1. Edit `KVP_CACHE_BUDGET_GB` in `configs/generic/cache.env.local`.
2. `bash scripts/stop-cache.sh && bash scripts/start-cache.sh` (data kept).
3. Verify with `bash scripts/budget-report.sh status`.
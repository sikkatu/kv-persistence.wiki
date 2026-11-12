> **English** | [Русский](Recipes-Integration.ru) | [中文](Recipes-Integration.zh)
# Recipes Integration

The `sikkatu/recipes` production launchers carry an **opt-in** switch that attaches
the persistent cache without changing the recipe's plain behaviour.

## How it works

The launchers (`scripts/run-tp4-uva.sh`, `scripts/run-tp4-hotsplit.sh` of
`recipes/rtx-pro-6000/mimo-v2.6-pro-hotsplit`) contain a KV-PERSIST block:

```bash
KV_PERSIST="${KV_PERSIST:-0}"
if [ "$KV_PERSIST" = "1" ]; then
  ... derives the cache-identity namespace ...
  MODEL_ARGS=(--model "/models/$KV_PERSIST_NAMESPACE")
  MODEL_ARGS+=(--kv-transfer-config "$KV_TRANSFER_CONFIG")
  MODEL_ARGS+=(--enable-prompt-tokens-details)
  MODEL_ARGS+=(--block-size "${BLOCK_SIZE:-16}")
fi
```

* **OFF by default** — with `KV_PERSIST` unset or `0` the recipe behaves
  byte-identically to before: no connector, no namespace remount, no new
  arguments. The plain run needs no `MODEL_DIR` and no kv-persistence install.
* **ON** (`KV_PERSIST=1`) the block does **four** things (review fix, round 19):
  1. **Cache-identity namespace** — `MODEL_DIR` is mounted at
     `/models/<namespace>` (NOT `/model`). LMCache keys every L2 object by
     `model_config.model` (the `--model` value), so a fixed `/model` path made
     EVERY deployment share one namespace: different revisions, KV dtypes or
     geometries could read each other's KV blocks. With the namespace path,
     each identity gets its own namespace and an incompatible deployment gets a
     SAFE cache miss — **provided the namespace is derived from the engine's
     ACTUAL arguments** (review fix: real `KV_CACHE_DTYPE`, `MAX_MODEL_LEN`,
     block size and TP size are passed to the CLI as `KVP_*` overrides, and
     `auto` is resolved to the model's effective dtype first). The namespace is
     derived from `python3 -m kvpersist.cli model-name` (the verified identity
     hash) when a kv-persistence checkout is found (`KVP_REPO_ROOT` or
     `~/kv-persistence`), else from a deterministic hash of the
     KV-compatibility fields (config.json, weight indexes + shard sizes,
     tokenizer files, chat template, kv dtype, max-model-len, block size,
     TP size). `MODEL_DIR` is therefore **required** for `KV_PERSIST=1`.
     If you set `KV_PERSIST_NAMESPACE` manually, YOU own the isolation
     guarantee.
  2. `--kv-transfer-config` — the LMCache connector (same JSON as
     kv-persistence's own launcher).
  3. `--enable-prompt-tokens-details` — without it `usage.prompt_tokens_details`
     is never reported, `cached_tokens` (the only machine-readable reuse
     counter) is unavailable, and kv-persistence's acceptance run
     (`scripts/test-recovery.sh`) can never PASS.
  4. `--block-size` pinned (16 by default) — the kv-persistence identity gate
     (`verify-engine-identity.sh`) needs a verifiable engine argument.

Knobs are documented in `tp4.env.example` / `.ru` / `.zh` (identical names,
values and order in all three languages): `KV_PERSIST`, `KV_PERSIST_HOST`,
`KV_PERSIST_PORT`, `KV_PERSIST_NAMESPACE`, `BLOCK_SIZE`.

## Enable it — full flow

1. Install and start the cache service per [Quick Start](Quick-Start) steps 1–6.
2. In the recipe's `tp4.env` add:
   ```bash
   KV_PERSIST=1
   ```
3. Launch the recipe exactly as usual:
   ```bash
   bash scripts/run-tp4-uva.sh
   ```

The launcher prints two confirmation lines when the block is active:
`KV_PERSIST=1: attaching LMCache connector …` and
`KV_PERSIST=1: cache-identity namespace -> /models/<hash> …`.

## Verify the engine identity before reuse

The recipe's block cannot run kv-persistence's `verify-engine-identity.sh`
automatically (the recipe has no kv-persistence checkout path wired in), so run
it manually BEFORE trusting any cache reuse:

```bash
bash ~/kv-persistence/scripts/verify-engine-identity.sh <container-name>
```

Exit 0 = identity verified (cache reuse allowed within that scope). Exit 4 =
MISMATCH (do NOT reuse the cache — reconcile
`configs/mimo-v2.6-pro/identity.env.local` with the engine args and re-run).
Exit 5 = INCONCLUSIVE (fix the value sources first). The gate compares the
container's startup args and the served model's `config.json`; with
`KV_PERSIST=1` the launcher pins `--block-size` and the namespace mount, so all
fields are checkable. The gate only *reads* engine config — it does not alter
production behaviour.

## Port names on both sides

Three different variables name the same endpoint (review note):

| Side | Host | Port |
|---|---|---|
| cache service (kv-persistence `configs/generic/lmcache-server.env`) | `LMCACHE_HOST` | `LMCACHE_PORT` |
| cache service (kv-persistence `configs/generic/cache.env` docs alias) | `KVP_LMCACHE_HOST` | `KVP_LMCACHE_PORT` |
| recipe launcher (`tp4.env`) | `KV_PERSIST_HOST` | `KV_PERSIST_PORT` |

The recipe side is what vLLM connects WITH; the cache side is what the service
listens ON. If you change the port on the cache side (`LMCACHE_PORT`), you MUST
set the same value in `KV_PERSIST_PORT` on the recipe side — otherwise vLLM
cannot reach the cache and the connector silently retries a dead endpoint. Same
for the host. Defaults match (`127.0.0.1:5555`).

## The engine path (start-all.sh) — what the recipe's `KV_PERSIST=1` guarantees

The legacy kv launcher (`run-vllm-with-persist.sh`) was DELETED in round 80b —
there is ONE engine path now (`scripts/start-all.sh` -> the recipe launcher
`run-tp4-hotsplit.sh`). Its `KV_PERSIST=1` branch carries everything that
determines cache compatibility:

| Parameter | recipe `KV_PERSIST=1` (via start-all.sh) | plain recipe run |
|---|---|---|
| `--model` | `/models/<namespace>` | `/model` or `MODEL_ID` |
| `--kv-transfer-config` | yes (LMCacheMPConnector) | no |
| `--enable-prompt-tokens-details` | yes | no |
| `--block-size` | 16 (pinned via `KV_PERSIST_BLOCK_SIZE`) | not passed (engine default) |
| `MAX_NUM_SEQS` | 10 | 10 (env; default 10 since round 87 2026-11-12 -- only N<=2 measured, N=3..10 profiled by `concurrency-sweep.sh`, see the recipe's 'Concurrency' section) |
| `KV_CACHE_DTYPE` | `auto` (resolves to model dtype) | `auto` (env) |
| `MAX_MODEL_LEN` | 1048576 | 1048576 (env) |
| identity gate | automatic (refuses on mismatch) | none |
The engine path runs the identity gate automatically and REFUSES to attach the
cache on mismatch. **A value difference in any identity field (dtype string
included) is a SAFE cache miss** — the namespace hash changes and cached blocks
stop being shared. It never reads wrong KV; it just stops reusing.

**Note on `KV_PERSIST_NAMESPACE` override**: if you set `KV_PERSIST_NAMESPACE`
explicitly (skipping the derived namespace), YOU own the isolation guarantee —
the launcher cannot verify that the namespace matches the engine's actual
configuration. Use the override only when you understand the identity fields.

## Disable / rollback

Remove the `KV_PERSIST=1` line (or set `0`) and relaunch. That is the whole
rollback: the recipe is untouched by design, and cached data on NVMe is simply
ignored while disabled.

## Ordering rule

The cache service must be running BEFORE the launcher attaches. Start order:
`start-cache.sh` first, recipe launcher second. If the service is down when vLLM
starts, remove `KV_PERSIST=1` and use the plain recipe (or start the cache and
relaunch) — never leave vLLM retrying a dead connector in production.

## Which launcher to choose

| Launcher | When |
|---|---|
| `run-tp4-uva.sh` | UVA baseline (verified working recipe path) |
| `run-tp4-hotsplit.sh` | hot/cold expert split (dynamic/static modes) |
| `scripts/start-all.sh` (the ONE launch path) | when you want the identity gate enforced automatically and the full kv-persistence tooling (preflight, benchmark, test-recovery) |

All three accept the same KV-PERSIST knobs (the engine launcher reads them
from kv-persistence's own config instead). Use whichever you run today.

## One command, one engine path (start-all.sh)
`kv-persistence/scripts/start-all.sh` runs the WHOLE stack (observability +
cache + engine) in one command. The engine is this recipe's `run-tp4-hotsplit.sh` with `KV_PERSIST=1` (the only engine path since round 80):

* `KVP_ENGINE=recipe` (DEFAULT since round 80 -- hardware validation
  PASSED 2026-11-10: same-UID engine, both recovery scenarios PASS with
  disk-backed KV proven) -- this recipe's `run-tp4-hotsplit.sh` with
  `KV_PERSIST=1`;
* the legacy kv launcher (`run-vllm-with-persist.sh`) was DELETED in round 80b;
  `KVP_ENGINE=kv` fails with an honest error. Every shared check lives in `env.sh`.

What the stack shares (tested): ONE API key (`~/.config/kvp/api_key`,
auto-generated on a loopback bind; never in argv), ONE
hot-expert budget default (30 GiB), ONE container-name record
(`live/engine_container`, written at each launch -- `stop-engine.sh` /
`kvp down|logs|status` stop exactly what was started). The `KV_CACHE_DTYPE` value comes from `tp4.env` (the recipe default is
`auto` -- it resolves to the model dtype, bfloat16 for MiMo, BEFORE hashing
the namespace) or from an explicit export; the bfloat16 value in
start-all.sh is only the fallback when nothing is set. The resolved value is
what the cache namespace hashes -- switching values is a safe cache miss,
never a wrong read (the substitution is verified behaviourally in
`tests/test_engine_delegation.py`). The default has been `recipe` since
round 80 (hardware validation PASSED 2026-11-10).
The engine path runs the pre-flights (round 77) before the model load: the
lmcache RPC probe (`kvpersist.mp_ping`) and the CUDA IPC boundary test
(`scripts/ipc-test.sh`) -- before round 77 they were wired only into the legacy
kv launcher, so the delegated path loaded 130 shards (~15 min) and died at
`register_kv_cache` (`CUDA_ERROR_MAP_FAILED`) with no check before it. A
failed pre-flight refuses the launch ("nothing was started") and names the
fix (run the cache server in the container via `KVP_LAUNCH_MODE=docker`, or
as the engine's UID via `KVP_SAME_UID=1`). Honest scope: a pre-flight
catches a dead channel at start, not a server that dies mid-load. Skip
explicitly with `KVP_SKIP_IPC_TEST=1` (not recommended).

Round 78 review fixes: `CONTAINER=` from the environment WINS on the recipe
path (priority `CONTAINER` > `KVP_ENGINE_CONTAINER` > default) and is what
`stop-engine.sh` / `kvp down` stops; an explicit `API_KEY` replaces the
canonical key file (`~/.config/kvp/api_key`) with a loud WARNING -- no
split-brain where the running server and the tooling see different keys.

Round 79 review fix (the recurring `register_kv_caches` 300 s timeout,
root-caused on hardware): the delegated recipe path ran the engine as ROOT
while the cache server runs as your user -- the exact uid mismatch behind
`CUDA_ERROR_MAP_FAILED` ("Failed to open/create interprocess memory file /
remote IPC semaphore pool" = EACCES on root-owned `cuda.shm.*` in /dev/shm).
The recipe launcher now runs the engine as `$(id -u):$(id -g)` by DEFAULT
(`KVP_SAME_UID=1`, same contract since round 45h/48; opt
out with `KVP_SAME_UID=0` for the root fallback) with HOME/HF/XDG/TRITON
caches on `/tmp`. The recipe API-wait and `test-recovery.sh` now fail-fast on
a fresh `Error handling operation` in the cache-server log (root cause
printed, no silent 300 s wait); `test-recovery.sh` prints `docker logs` when
the container dies and runs the CUDA IPC pre-flight BEFORE `docker start` in
scenario B.

The cache namespace is normally derived from the identity config (the
model-separation guard). The `KVP_MODEL_NAME` override exists only for
parity testing and requires EXPLICIT consent
(`KVP_ALLOW_NAMESPACE_OVERRIDE=1`); a loud WARNING is printed both when it
is used and when an un-consented value is IGNORED. A random export of
`KVP_MODEL_NAME` alone changes nothing -- this is deliberate.

For a VM where /sys reports `numa_node=-1` (Proxmox etc. -- the PCI NUMA
topology is not passed through), the NUMA binding needs an explicit
GPU→node map: `HOTSPLIT_NUMA_MAP="0:0,1:0,2:1,3:1"` -- `gpu:node` pairs
joined by commas (round 74: the validator accepts exactly this format, the
one `patches/numa_bind.py` parses and `tp4.env.example` documents). Confirm
the topology first with `numactl --hardware`.

## How the launcher block is tested

Contract tests (string checks) plus BEHAVIOURAL tests in
`sikkatu/recipes/tests/test_kv_persist_behaviour.py`: both launchers are
actually EXECUTED against stub `docker`/`nvidia-smi`/`curl`/`python3` binaries,
and the stub `python3` records the `KVP_*` overrides it received from the
block. Covered: the namespace follows the engine's real arguments (`fp8` vs
`bfloat16` yield different namespaces), `auto` resolves to the model's
effective dtype, a CLI failure aborts the launch with the real error (no
silent fallback), `KV_PERSIST_NAMESPACE` override is honoured, the plain
(`KV_PERSIST=0`) run derives nothing, `KV_PERSIST_BLOCK_SIZE` reaches both the
CLI and `--block-size`, and the model-name prefix is stable across launchers
(`mimo-pro/<hash>` on both paths). kv-persistence additionally has
`tests/unit/test_launcher_namespace_coherence.py`, which executes the real
default-expression line of the engine launcher — a regression to
`basename $MODEL_DIR` fails the test.

## What is NOT in the recipe

The cache server itself, capacity policy, identity pins and administrative tools
live in [kv-persistence](https://github.com/sikkatu/kv-persistence); its wiki is
the reference for setup, persistence verification and rollback. Note that
recovery acceptance (`scripts/test-recovery.sh`) still requires a GPU-host run —
see kv-persistence `docs/final-report.md` for the honest status. The recipe's
contract tests verify the launcher carries the machinery; they do not prove
real NVMe recovery by themselves.
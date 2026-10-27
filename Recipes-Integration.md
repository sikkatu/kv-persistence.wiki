> **English** | [Русский](Recipes-Integration.ru) | [中文](Recipes-Integration.zh)

# Recipes Integration

The `sikkatu/recipes` production launchers carry an **opt-in** switch that attaches
the persistent cache without changing anything else in the recipe.

## How it works

The launchers (`scripts/run-tp4-uva.sh`, `scripts/run-tp4-hotsplit.sh` of
`recipes/rtx-pro-6000/mimo-v2.6-pro-hotsplit`) contain a small block:

```bash
KV_PERSIST="${KV_PERSIST:-0}"
if [ "$KV_PERSIST" = "1" ]; then
  ... builds --kv-transfer-config ...
  MODEL_ARGS+=(--kv-transfer-config "$KV_TRANSFER_CONFIG")
fi
```

* **OFF by default** — with `KV_PERSIST` unset or `0` the recipe behaves
  byte-identically to before: no connector, no new arguments.
* **ON** (`KV_PERSIST=1`) — the launcher appends ONLY `--kv-transfer-config`
  pointing vLLM at the cache service (`LMCacheMPConnector` via
  `kv_connector_module_path`). The image, patches and every other argument are
  identical to the plain recipe run.
* `KV_PERSIST_HOST` / `KV_PERSIST_PORT` (default `127.0.0.1:5555`) are validated
  before being pasted into the JSON config.

Knobs are documented in `tp4.env.example` / `.ru` / `.zh` (identical names, values
and order in all three languages).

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

The launcher prints `KV_PERSIST=1: attaching LMCache connector …` when the block is
active — that line is your confirmation the cache is attached.

## Verify the engine geometry before reuse

The recipe's own launcher (`run-tp4-uva.sh` or `run-tp4-hotsplit.sh`) runs vLLM
without kv-persistence's `verify-engine-identity.sh` gate by default (that change
could subtly alter the production recipe's behaviour). Once you have vLLM up with
`KV_PERSIST=1`, run the identity check as a pre-flight step before trusting any
cache reuse: `bash ~/kv-persistence/scripts/verify-engine-identity.sh <container-name>`.
If it reports MISMATCH, reconcile `configs/mimo-v2.6-pro/identity.env.local` with
the engine's args before proceeding. This gate only *reads* engine config, it does
not alter production behaviour.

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

Both accept the same three knobs. Use whichever you run today.

## What is NOT in the recipe

The cache server itself, capacity policy, identity pins and administrative tools
live in [kv-persistence](https://github.com/sikkatu/kv-persistence); its wiki is the
source of truth for configuration and verification.
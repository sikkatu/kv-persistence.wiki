> **English** | [Русский](Quick-Start.ru) | [中文](Quick-Start.zh)

# Quick Start

One linear path: install → configure → launch → verify. Every command works as-is;
there are no placeholders to fill in by hand except the one switch that selects
the cache directory (step 2 shows the default and how to change it).

All commands run on the host with the GPUs (and the NVMe that will hold the cache),
as the user that runs Docker. Not inside Docker, not on another machine.
`REPO` below means the clone directory — the commands name it explicitly so
nothing has to be added.

## 0. Preconditions

* Debian host with the 4× RTX PRO 6000, Docker, the pinned vLLM image and the
  local model directory of MiMo-V2.6-Pro.
* Local NVMe with at least the cache budget free (default 750 GB; 1 TB ceiling).
* The production recipe of `sikkatu/recipes` available on disk (the launcher
  reads its own `tp4.env`; nothing in the recipe is modified).

## 1. Get the repository

```bash
git clone https://github.com/sikkatu/kv-persistence ~/kv-persistence
cd ~/kv-persistence
REPO=~/kv-persistence
```

## 2. Configure the cache

```bash
cp "$REPO/configs/generic/cache.env" "$REPO/configs/generic/cache.env.local"
```

`KVP_CACHE_ROOT` in the copy (default `/var/lib/kv-persistence/l2`) is the NVMe
path for the cache. Keep it unless your NVMe lives elsewhere; then edit that one
line to the NVMe path. `KVP_CACHE_BUDGET_GB` (default 750) is the hard budget.

## 3. Pin the model identity

**One command fills and verifies ALL mandatory identity fields**
(`KVP_MODEL_REVISION`, `KVP_TOKENIZER_REVISION`, `KVP_CHAT_TEMPLATE_DIGEST`):

```bash
bash "$REPO/scripts/setup-identity.sh" "$HOME/models/MiMo-V2.6-Pro-MOPD"
```

Deterministic fingerprints are derived from the files actually on disk (weight
index, tokenizer files, chat template via the single documented algorithm) and
written straight into `configs/mimo-v2.6-pro/identity.env`; the script ends by
verifying the written configuration (the cache namespace must compute). No
manual paste step. If it exits non-zero, the identity is not ready — read its
message.

Already tracking the upstream commit SHA? Set it first and only the remaining
fields are derived:

```bash
export KVP_MODEL_REVISION="$(curl -fsSL https://huggingface.co/api/models/XiaomiMiMo/MiMo-V2.6-Pro-MOPD | python3 -c 'import json,sys; print(json.load(sys.stdin)["sha"])')"
bash "$REPO/scripts/setup-identity.sh" "$HOME/models/MiMo-V2.6-Pro-MOPD"
```

## 4. Install the LMCache CLI

```bash
python3 -m venv ~/.venvs/lmcache
~/.venvs/lmcache/bin/pip install --upgrade pip
~/.venvs/lmcache/bin/pip install -r "$REPO/requirements-lmcache.txt"
export PATH="$HOME/.venvs/lmcache/bin:$PATH"
```

Persist `PATH` only if you want the `lmcache` command in new terminals; the
kv-persistence scripts call `lmcache` resolved through `PATH`. If the pip wheel
mismatches the production image's ABI (import errors), see
[Troubleshooting](Troubleshooting) — the fallback runs `lmcache server` from the
pinned image itself.

## 5. Preflight

```bash
bash "$REPO/scripts/preflight.sh"
```

`preflight PASSED` means go on. Any `[!!]` tells you exactly what to fix. Run it
once with the model directory to get the chat-template digest automatically:

```bash
KVP_MODEL_DIR="$HOME/models/MiMo-V2.6-Pro-MOPD" bash "$REPO/scripts/preflight.sh"
```

Copy the printed `KVP_CHAT_TEMPLATE_DIGEST=…` line into `identity.env` as-is.

## 6. Start the persistent cache service

```bash
bash "$REPO/scripts/start-cache.sh"
```

The service runs in the background; log and pid live under `KVP_CACHE_ROOT`.
Previously cached data is preserved — startup never wipes the cache.

## 7. Launch vLLM with the cache

```bash
export IMAGE="$(grep -m1 -E '^\s*#?\s*IMAGE=' "$HOME/recipes/recipes/rtx-pro-6000/mimo-v2.6-pro-hotsplit/tp4.env.example" | sed 's/^[^=]*=//; s/#.*//; s/^[[:space:]]*//; s/[[:space:]]*$//; s/"//g')"
export MODEL_DIR="$HOME/models/MiMo-V2.6-Pro-MOPD"
bash "$REPO/scripts/run-vllm-with-persist.sh"
```

The launcher mirrors the production recipe's arguments one-to-one and adds the
KV connector. Recipes patches are checksum-verified and mounted read-only.

## 8. Verify

```bash
bash "$REPO/scripts/test-recovery.sh"
```

Warm → restart vLLM → re-send, then warm → restart both services → re-send. The
run prints per-phase `cached_tokens` and retrieval evidence into
`benchmarks/results/`. Disk-backed recovery is proven by
`cached_tokens > 0` plus `Retrieved` lines in the cache log after each restart —
speed alone is not accepted as proof.

## Next

* [Configuration](Configuration) — tuning knobs
* [Recipes Integration](Recipes-Integration) — ON/OFF via `KV_PERSIST=1` in the recipe
* [Troubleshooting](Troubleshooting) — when something looks off
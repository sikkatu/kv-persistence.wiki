> **English** | [Русский](Quick-Start.ru) | [中文](Quick-Start.zh)

# Quick Start

One linear path: install → configure → launch → verify. Every command works as-is;
`setup-identity.sh` (step 3) fills and verifies all identity values automatically,
so there is no manual revision field to paste. The one setting worth knowing
about is `KVP_CACHE_DEVICE` (set it in step 2) so the cache provably sits on the
intended NVMe device -- without it the device is auto-detected and works, but a
run may end INCONCLUSIVE rather than PASS if the detection is ambiguous. Set it
in `cache.env.local` when you want a guaranteed PASS; nothing blocks a first run.

All commands run on the host with the GPUs (and the NVMe that will hold the cache),
as the user that runs Docker. Not inside Docker, not on another machine.
`REPO` below means the clone directory — the commands name it explicitly so
nothing has to be added.

## 0. Preconditions

* Debian host with the 4× RTX PRO 6000, Docker, the pinned vLLM image and the
  local model directory of MiMo-V2.6-Pro.
* Local NVMe with at least the cache budget free (default 1.5 TB); the real
  bound is free space on the cache disk on the shared VM volume.
* The production recipe of `sikkatu/recipes` available on disk (the launcher
  uses from it only `tp4.env.example` (the `IMAGE` digest) and `patches/` +
  `MANIFEST.sha256` (mounted read-only); the recipe itself is never modified).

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
line to the NVMe path. `KVP_CACHE_BUDGET_GB` (default 1500) is the hard budget.
Optionally set `KVP_CACHE_DEVICE` here too: it names the physical NVMe device
the step-8 verification checks against, so PASS is achievable even when the
device auto-detection would be ambiguous.

## 3. Pin the model identity

**One command fills and verifies ALL mandatory identity fields**
(`KVP_MODEL_REVISION`, `KVP_TOKENIZER_REVISION`, `KVP_CHAT_TEMPLATE_DIGEST`):

```bash
bash "$REPO/scripts/setup-identity.sh" "$HOME/models/<your-model-dir>"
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
bash "$REPO/scripts/setup-identity.sh" "$HOME/models/<your-model-dir>"
```

## 4. Install the LMCache CLI

```bash
python3 -m venv ~/.venvs/lmcache
~/.venvs/lmcache/bin/pip install --upgrade pip
~/.venvs/lmcache/bin/pip install -r "$REPO/requirements-lmcache.txt"
```

**Python 3.12 or newer** creates this venv -- the VERIFIED host runs **3.13.15**
  (the production image itself ships 3.12; `requirements-lmcache.txt` targets both).
  On Debian/Ubuntu (tested on Debian 12) the system Python is 3.11: install a newer
  interpreter (bookworm-backports or pyenv) and use e.g.
  `python3.13 -m venv ~/.venvs/lmcache` (or `python3.12`). `python3-venv` must be
  installed separately on Debian.

No manual `export PATH=...` needed (round 49): the kv-persistence scripts
resolve `~/.venvs/lmcache/bin` themselves and prepend it to PATH. Nothing has
to be repeated in new terminals -- IMAGE and MODEL_DIR resolve themselves
(round 48). If the pip wheel mismatches the production image's ABI (import
errors), see [Troubleshooting](Troubleshooting) -- the fallback runs
`lmcache server` from the pinned image itself.
## 5. Preflight

```bash
bash "$REPO/scripts/preflight.sh"
```

`preflight PASSED` means go on. Any `[!!]` tells you exactly what to fix. Run it
once with the model directory to get the chat-template digest automatically:

```bash
KVP_MODEL_DIR="$HOME/models/<your-model-dir>" bash "$REPO/scripts/preflight.sh"
```

No manual copying is needed here: `setup-identity.sh` (step 3) already wrote
the digest; the command above simply confirms it matches the model dir.

## 6. Start the background services (monitoring + cache)

```bash
bash "$REPO/scripts/start-observability.sh"   # Grafana -> http://localhost:3000 (anonymous Admin)
bash "$REPO/scripts/start-cache.sh"           # the persistent cache service
```

Or simply run `start-all.sh` once in step 7 -- it starts these two if they are
not running yet (and skips them when they are).

Alongside the LMCache dashboards, the same start also brings up the
inference dashboard **kv-persistence \u00b7 Inference (vLLM + GPU)** -- see
Grafana \u2192 Dashboards \u2192 folder `kv-persistence`. GPU panels need an
NVIDIA GPU exporter (auto-on when detected -- see `KVP_OBS_GPU`).

The monitoring stack comes FIRST: the cache auto-detects the OTel collector
and starts pushing metrics -- no `USE_OBSERVABILITY` flag needed. All stack
ports are bound to `127.0.0.1` only.

The cache service runs detached (`setsid nohup`), so it survives SSH
disconnects and closing this terminal; log and pid live under `KVP_CACHE_ROOT`.
Previously cached data is preserved — startup never wipes the cache.

### Lossless compression (default since round 48)

Chunks are stored with lossless zstd by default (roughly 1.1-1.4x smaller on
real KV payloads). To use another codec:

```bash
LMCACHE_L2_SERDE=lz4 bash "$REPO/scripts/start-cache.sh"   # lz4
LMCACHE_L2_SERDE=none bash "$REPO/scripts/start-cache.sh"  # byte-exact raw
```

`zstd` needs only the `zstandard` package, `lz4` only `lz4` — a check before
start requires exactly the selected codec. Every frame carries a CRC32:
corruption is detected and reported as a cache miss, never returned as wrong
KV. The codec is part of the cache-identity namespace: switching codecs makes
stored chunks a safe MISS.

## 7. Launch vLLM with the cache

Preconditions for this step:

1. **The production recipe must be on disk** at the default location the
   launcher expects (or point `RECIPE_DIR` at it):
   ```bash
   git clone https://github.com/sikkatu/recipes.git ~/sikkatu-recipes
   ```
   The launcher reads `tp4.env.example` only to reuse the recipe's pinned
   `IMAGE` digest and its checksum-verified `patches/` (mounted read-only); the
   recipe itself is never modified.
2. **`API_KEY` (required only for non-loopback).** On the default loopback bind
   (`BIND=127.0.0.1`) the launcher generates the key on first start and
   saves it to the canonical `$HOME/.config/kvp/api_key` (mode 600;
   `live/api_key` is a mirror for older tooling) -- nothing to do by hand. For a
   **non-loopback** bind an explicit key is mandatory:
   ```bash
   export API_KEY="$(openssl rand -hex 24)"    # write it down
   ```
3. `MODEL_DIR` -- usually nothing to do. Without it the launcher resolves the
   model automatically: the identity pin (`KVP_MODEL_DIR=` in
   `identity.env.local`, if you write one by hand -- `setup-identity.sh` does
   not add it) or the single model directory under `~/models`. `live/model_dir`
   remembers the LAST model directory used at launch and is tried first on
   the next run. Set `MODEL_DIR` explicitly when the model sits elsewhere or
   several model directories exist under `~/models`; it must then match the
   directory the step-3 identity was derived from. NOTE: `setup-identity.sh`
   (step 3) verifies the identity -- it does NOT create or move any model.

```bash
cd "$REPO"
bash "$REPO/scripts/start-all.sh"
```
That is the whole command (round 48) -- no exports, no flags. The launcher
resolves everything by itself:
* **IMAGE** -- from the recipe's `tp4.env.example` digest (then remembered in
  `live/image`);
* **MODEL_DIR** -- from `live/model_dir` (the LAST model directory used at
  launch -- written on every run that resolves a model, so an experimental
  export of MODEL_DIR becomes the remembered choice for the next run), then
  the identity pin (`KVP_MODEL_DIR=` in `identity.env.local`, by hand), or
  the single model directory under `~/models`;
* **same-UID** is the DEFAULT -- the engine container runs as your `uid:gid`,
  no root anywhere (opt out with `KVP_SAME_UID=0` for the root fallback);
* the codec defaults to **lossless zstd** -- `USE_LOSSLESS_SERDE` is no longer
  needed (opt out with `USE_LOSSLESS_SERDE=0` for byte-exact raw).
`KVP_SAME_UID=1` (the default) runs the engine container as YOUR uid:gid --
no root anywhere; the cache service runs as the same user. If step 6 was
started with `sudo`, launch with `sudo` too and drop `KVP_SAME_UID`
(root mode). BOTH processes must see the same UID for the CUDA IPC boundary.
If you used `USE_LOSSLESS_SERDE=1` in step 6, pass the SAME switch here (it is
part of the cache identity); since round 46 the launcher records the effective
codec in `$KVP_CACHE_ROOT/engine-identity.env`, so `verify-engine-identity.sh`
and `test-recovery.sh` (step 8) work in a fresh terminal without repeating it.

The engine IS the production recipe (`run-tp4-hotsplit.sh` with `KV_PERSIST=1`):
the KV connector, the cache-identity namespace mount, `--enable-prompt-tokens-details`
and the pinned `--block-size` all come from its `KV_PERSIST=1` branch (see
[Recipes Integration](Recipes-Integration)). Recipe patches are checksum-verified
and mounted read-only.

## 8. Verify

```bash
bash "$REPO/scripts/verify-engine-identity.sh"   # mandatory gate: engine-config == identity pins
bash "$REPO/scripts/test-recovery.sh"            # acceptance: PASS / INCONCLUSIVE / FAIL (exit 0/5/1)
```

`test-recovery.sh` invokes `verify-engine-identity.sh` BEFORE touching the cache: if any
identity pin disagrees with the running engine, cache reuse is refused (exit 4). If a value
cannot be verified (e.g. `KVP_MODEL_DIR` unset), the run is **INCONCLUSIVE** (exit 5) —
never a silent PASS. The physical-NVMe check uses `KVP_CACHE_DEVICE`; set it in
`cache.env.local` so PASS is achievable.

Warm → restart vLLM → re-send, then warm → restart both services → re-send. The
run prints per-phase `cached_tokens` and retrieval evidence into `benchmarks/results/`.
Disk-backed recovery is proven by `cached_tokens > 0` plus L2/disk read events in the cache log
after each restart, corroborated by physical NVMe read counters — speed alone is never
accepted as proof.

## Next

* [Configuration](Configuration) — tuning knobs
* [Recipes Integration](Recipes-Integration) — ON/OFF via `KV_PERSIST=1` in the recipe
* [Troubleshooting](Troubleshooting) — when something looks off
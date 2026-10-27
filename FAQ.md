> **English** | [Русский](FAQ.ru) | [中文](FAQ.zh)

# FAQ

**Does this replace vLLM's prefix cache?**
No — it adds a durable layer underneath. In-memory prefix caching stays enabled;
the persistent tier rehydrates it after restarts.

**Will two different conversations both benefit?**
Yes, when they share a stable tokenized prefix (common system message + tool
definitions): identical chunks are stored once and reused by both. Dynamic values
(timestamps, request ids) break prefixes — see [Troubleshooting](Troubleshooting).

**Do different models share KV blocks?**
No, never: namespaces include model id, revision, tokenizer, dtype and layout.
"Model-agnostic" means the machinery works for many deployments — their KV data is
not interchangeable.

**Does the cache survive a host reboot?**
The data files on NVMe survive. After a reboot start the cache service first
(`start-cache.sh`), then vLLM — index rebuild is lazy and automatic.

**Do I have to change my chat client?**
No. The integration is entirely vLLM-side; your chat client talks to the same
`/v1/chat/completions` endpoint as before.

**What happens when the disk fills up?**
Stores above the hard budget are rejected; serving continues correctly without new
cache writes. Eviction at the soft threshold (90 %) normally prevents reaching this
state.

**Is my prompt text on disk now?**
Not as text — but KV data is derived from prompts and is treated with the same
sensitivity (chmod 700, loopback-only management, docs in [Security](Security)).

**Which parts are tested where?**
52 unit tests (identity, budget, retention, config-locales, fingerprint-content) run anywhere; integration tests need
the `lmcache` CLI; acceptance/recovery tests require the GPU host
(`KVP_HARDWARE=1`). Status labels are honest — see the repository's
`docs/final-report.md`.

**Why did the cache "hit" but TTFT barely improved?**
Cache hits remove prefill compute, not decode time or PCIe transfer of cold experts
(hotsplit/MoE offload dominates tail latency here). Expect TTFT improvements to
scale with prompt length; short prompts show little absolute gain.

**Can I run this next to the hotsplit recipe?**
Yes — that is precisely the design: `KV_PERSIST=1` in the recipe launcher attaches
the connector; the recipe's hot/cold expert split is untouched.
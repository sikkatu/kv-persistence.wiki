> [English](Troubleshooting) | [Русский](Troubleshooting.ru) | **中文**

# 故障排查

先检查三样东西：

```bash
bash scripts/budget-report.sh status        # 占用、命名空间、磁盘空闲
tail -n 100 "$KVP_CACHE_ROOT/lmcache-server.log"   # 缓存服务
docker logs --tail 100 mimo-pro-tp4-kvp     # 引擎（kv-persistence 启动器）
```

（`KVP_CACHE_ROOT` 定义在 `configs/generic/cache.env.local`。）

## 预检报告身份问题

* `KVP_MODEL_REVISION must be a full 40-hex SHA` —— 粘贴提交 SHA，而不是分支名
  （见[快速开始](Quick-Start.zh)步骤 3）。
* `KVP_CHAT_TEMPLATE_DIGEST must be 64 hex` —— 带 `KVP_MODEL_DIR="$HOME/models/MiMo-V2.6-Pro-MOPD"` 再运行
  一次预检；复制打印出的值。

## lmcache CLI 缺失或 ABI 不匹配

`ERROR: lmcache CLI missing` —— 按快速开始步骤 4 安装。如果环境内
`import lmcache` 因未定义符号报错，说明 pip wheel 与当前 PyTorch/CUDA 栈不匹配。
备用方案：直接从生产镜像运行服务：

```bash
docker run --rm --entrypoint lmcache "$IMAGE" server --help
```

若此命令可行，把 `scripts/start-cache.sh` 中的 `lmcache server` 一行改为在
`docker run` 内执行，参数完全相同（端口/路径不变）。

## 缓存服务已启动，但 vLLM 连不上

1. 启动顺序：`start-cache.sh` 必须在 vLLM 启动器之前
   （`run-vllm-with-persist.sh` 否则会拒绝启动）。
2. 查看服务日志的错误行；两个进程使用同一主机网络 ——
   不要在不改两边的情况下更换请求端口。
3. 用配方集成（`KV_PERSIST=1`）时：启动器应打印
   `KV_PERSIST=1: attaching LMCache connector …` —— 若缺失，旋钮没传到启动器
   （检查 `tp4.env` 以及变量是否已导出）。

## 重启后没有缓存命中（TTFT 没下降）

按顺序检查：

1. 响应中 `cached_tokens` > 0。
2. `grep -c Retrieved "$KVP_CACHE_ROOT/lmcache-server.log"` 在请求期间增长；
   重启后的条目就是磁盘恢复的证据。
3. `used_bytes` 没有因重建同样数据而增长（前后对比 `budget-report.sh status`）。
4. 身份未变 —— 重新运行 `scripts/preflight.sh`；版本/dtype/模板变化会悄悄进入
   新命名空间（按设计如此）。
5. `KVP_PERSIST_ENABLED` 为 `true`（否则 `start-cache.sh` 会警告）。

## 磁盘满 / 写入被拒

报告中 `free_bytes: 0`，或适配器在硬上限处记录拒绝 ——提高
`KVP_CACHE_BUDGET_GB`（顺应固定设备的可用空间），或显式清理旧命名空间。
服务运行期间切勿手动删除缓存根目录里的个别文件。

## 淘汰太激进（或太迟钝）

提高 `KVP_EVICT_TRIGGER_WATERMARK`（更晚开始）或调整 `KVP_EVICT_RATIO`
（每周期回收更多）。先用很小的隔离预算验证，再指望 1.5 TB 规模的效果。
实际模式见状态报告中的 `evictions`/`reclaimed_bytes` 计数。

## 缓存复用很少（看起来都是冷的）

测量提示词中真正稳定的那部分：

```bash
python3 "$REPO/implementation/prompt_probe.py" --tokenizer "$MODEL_DIR" \
  --request-file a.json --request-file b.json
```

用从客户端导出的两个真实请求体。若 `stable_prefix_tokens` 很小，说明动态值
（时间戳、工具调用 id）破坏了前缀 —— 从源头修复序列化，或接受这一限制。
为了缓存而截断历史是被禁止的。

## 损坏文件的恢复

损坏是可容忍的：未命中即重新计算。要手动清理：停止缓存服务，
执行 `bash scripts/budget-report.sh purge --all --yes`，再启动。
绝不会自动发生。